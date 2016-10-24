## Fetching data in your connector

### How to find the best place to find data

There are a few places to look for the data, and you should choose the first one offering the data you want, based on the following order.

First, the service you want to get data from might offer an API. This is typically the case for [Github](https://developer.github.com/v3/) (and most of tech companies), but sometimes it may be quite hidden or obscure, such as for [Trainline](https://github.com/cozy-labs/konnectors/blob/master/server/konnectors/captain_train.js). If you can find and use an API, this is the best option as it is definitely the most reliable way of fetching data.

If this is not the case, you should consider [scraping the website](#scrap-a-webpage). If you are going this way, you should compare all the available versions of the website (typically both the desktop and mobile versions of the website). In particular, there may be captchas on the desktop version, which will not be on the mobile version. As scraping past captchas is hard, you should consider using the mobile version in such a case.

Another lead, although requiring much more technical knowledge, is to have a look at the mobile app for this service, if any app is available. This app may be quite easy to analyze and it may help you discover an hidden API or another fetching logic which will be easier and more reliable than the scraping way.


### Scrap a webpage

First, the website you are scraping is likely to have a login form, that should be filled in before accessing the data. Your connector should then mimmick this, and "fill in" the login form as if it were you. The easiest way to do it is to go with your browser to the login form (note the URL as you will have to use it in your connector) and log in while watching the `POST` requests sent using your browser network inspector (`Ctrl + Shift + Q` to open it in Firefox for instance). This is the request you will have to mimmick.

Typically, if you try to login on [the Free Mobile website](https://mobile.free.fr/moncompte/), you will see something like this:

![FreeMobile POST request](https://lut.im/vNnkEfgaGS/zoazDPV5jpI6hsLk.png)


Which means you will have to send the `token`, `login_abo` and `password_abo` fields. Note that in this particular case, the fields sent in the `POST` request to perform login do **not** exactly match the user credentials (they are derived from user credentials actually), and your connector should reimplement this derivation logic, as the [FreeMobile connectors does](https://github.com/cozy-labs/konnectors/blob/master/server/konnectors/freemobile.coffee#L118-L220).

Once you know which request you should perform, you can use the `request` JS library to actually log in your connector. Do not forget to activate the cookie jar, which is an option that makes `request` store cookies (and then, session information) across successive calls in your connector. For a very basic website whose login procedure simply requires to sent username and password through a POST request, this would look like:

```javascript
const loginLayer = function (requiredFields, billInfos, data, next) {
    var options = {
        method: 'POST',
        jar: true,
        url: 'https://awesomeapp.example.com/login',
        form: { 
            username: requiredFields.username,
            password: requiredFields.password,
        }
    };

    request(options, function (err, res, body) {
        // Now we are logged in
        // Get useful information from body of logged in page if needed, or proceed to next layer
    });
};
```

Once you are logged in you can fetch the page on the behalf of the user and parse it to grab his data. You will use `request` to fetch the page and `cheerio` to get the content of the part that you are interested in.

Once again, the easiest way to go is to use your browser and a normal web session first, to identify the relevant elements and the way to fetch the data. Typically, with your browser HTML inspector (`Ctrl + Shift + C` in Firefox), you can put your mouse over the interesting elemnt and see which selectors (such as ids and classes) can help you uniquely identify this item.

Here is a simple example for an imaginary service offering bills:
```javascript
const fetchLayer = function (requiredFields, billInfos, data, next) {
    var billsToSave = [];
    var url = 'https://awesomeapp.example.com/bills';
    
    // Get the page of the bills
    request.get(url, function (err, res, body) {
        var $ = cheerio.load(body);
        
        // For each bill line in the page
        $('.bill-line').each(function () {
            // Get the amount as a float
            var amount = $('.amount').html();
            amount = parseFloat(amount.replace(' Euros', ''));

            // Get the date
            var month = $(this).find('.date');
            var date = moment(month.html(), 'YYYYMM');

            // Get any other data you might be interested in
            // ...

            billsToSave.push({
                date: date,
                amount: amount,
                vendor: 'AwesomeApp'
            });
        });
    });
};
```

Once you are done with the parsing, you can save the data to database.


### Request an API

If the target vendor did his job well, it provides an API. This makes it really easier to fetch the user data. Now you need to refer to the vendor API documentation to see what you could do. Most of API are JSON-based, and if this is the case we recommend the use of `request-json` which simplify a lot the `request` logic when working with JSON APIs.

Many APIs simply requires a basic authentification. Here is a typical example to connect on Github that will show you how authenticate and query a page with the Github API.

```javascript
# Create a requestJson client
var client = requestJson.createClient('https://api.github.com');

# Set authentication
var username = requiredFields.login;
var pass = requiredFields.password;
client.setBasicAuth(username, pass);

# Fetch the page and get parsed data from JSON response
var path = 'users';
client.get(path, function (err, res, users) {
   console.log(users);
});
```


## Managing errors in your connector

> ⚠️ This section is still being written