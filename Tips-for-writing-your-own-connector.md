## Fetching data in your connector

### How to find the best place to find data

There are a few places to look for the data, and you should choose the first one offering the data you want, based on the following order.

First, the service you want to get data from might offer an API. This is typically the case for [Github](https://developer.github.com/v3/) (and most of tech companies), but sometimes it may be quite hidden or obscure, such as for [Trainline](https://github.com/cozy-labs/konnectors/blob/master/server/konnectors/captain_train.js). If you can find and use an API, this is the best option as it is definitely the most reliable way of fetching data.

If this is not the case, you should consider [scraping the website](#scrap-a-webpage). If you are going this way, you should compare all the available versions of the website (typically both the desktop and mobile versions of the website). In particular, there may be captchas on the desktop version, which will not be on the mobile version. As scraping past captchas is hard, you should consider using the mobile version in such a case.

Another lead, although requiring much more technical knowledge, is to have a look at the mobile app for this service, if any app is available. This app may be quite easy to analyze and it may help you discover an hidden API or another fetching logic which will be easier and more reliable than the scraping way.


### Scrap a webpage

> ⚠️ This section is still being written
> 
> * Firefox networking tool

Now that you understand better how the konnector architecture works, we'll explain better the basics of web scraping. Scraping a webpage simply means your connector will download the actual HTML content of the regular website, and you will be able to query HTML tags from it, with a jQuery-like syntax, using [cheerio](https://github.com/cheeriojs/cheerio). Basic knowledge of HTTP and HTML will help you a lot if you are to go this way.

First, the website you are scraping is likely to have a login form, that should be filled in before accessing the data. Your connector should then mimmick this, and "fill in" the login form as if it were you. The easiest way to do it is to go with your browser to the login form (note the URL as you will have to use it in your connector).



The first step is to login like if you were the user. For that you must go to the target login page and activate your browser network watcher (ctrl+shift+Q in Firefox). Then simply login into your target website. You will see in the network watcher query list a POST query that performs the login action. So to allow your konnector to fetch user information you will have to mimic this request. The analyze of the network watcher will give you the target url for login and the required fields required. 
Ex: For the Free website the login url is `https://subscribe.free.fr/login/login.pl` and the required fields are `pass` and `login`.

With that information, you can now use the `request` library to send a POST request to the login page. Don't forget to activate the cookie jar. It's an option that makes `request` store session information.

```javascript
var options = {
  method: 'POST',
  jar: true,
  url: 'https://subscribe.free.fr/login/login.pl',
  form: { 
    pass: requiredFields.password,
    login: requiredFields.login
  }
};

request(options, function (err, res, body) {
  // Now we are logged in.
});
```

Once you are logged in you can fetch the page on the behalf of the user and parse it to grab his data. You will use `request` to fetch the page and `cheerio` to get the content of the part that interests you. Once again you will have to connect with your browser first. With the Inspector (ctrl+shift+C), you will see which part of the id and classes of the html tag of which the content should be extracted.

```javascript
var billsToSave = [];
var url = 'https://adsl.free.fr/liste-factures.pl';
request.get(url, function (err, res, body) {

  var $ = cheerio.load(body);
  $('.pane li.bill-line').each(function () {
    var amount = $('.amount').html();
    amount = parseFloat(amount.replace(' Euros', ''));

    var month = $(this).find('.date');
    var date = moment(month.html(), 'YYYYMM');

    billsToSave.push({
      date: date,
      amount: amount,
      vendor: 'Free'
    });
  });
});
```

Once you're done with the parsing, you can save the bill data to database.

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