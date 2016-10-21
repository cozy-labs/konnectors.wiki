## Introduction

First, let's explain what a Konnector is. It's a piece of software to fetch some data from a vendor website or API. It's useful when you want to retrieve information like your sleep activity, your phone bills or your last tweets.

Fetched data are stored in your Cozy with the aim to be reused by other applications. Data are stored as records in the database. Data provided as PDF files (like bills) can be downloaded too. They will appear in your Files application like any file.

Adding a connector doesn't require to understand the full Cozy app architecture. You only need to be familiar with the asynchronous programming of Node.js.

All the logic will be contained in one file. To add your connector, you have to add this file to the [Konnectors folder](https://github.com/cozy-labs/konnectors/tree/master/server/konnectors) which is `server/konnectors`.

In this guide, we will walk you through the steps to get your first connector to fetch Bills from a fictitious website "MyAwesomeWebsite".

## Filename nomenclature

First, you will need to add a `myawesomewebsite.js/coffee` file to the [Konnectors folder](https://github.com/cozy-labs/konnectors/tree/master/server/konnectors).

The name of the file shall follow this convention: 
* if the connector is written in coffeescript, the name of the file should equal the slug included in the [connector description](#konnector-definition)
* if the connector is written in javascript, the name of the file should equal the name included in the [connector description](#konnector-definition) where: 
  * capital letters are replaced by lower case ones
  * spaces are replaced by '_'
* the name shall never contain a '.'

Your file should follow a specific structure to work properly. A typical connector file is divided in 3 parts:

1. dependency declaration
2. connector description 
3. fetching logic. 

Let us detail more in depth what should be put in each part.

## Dependencies

Like in any Node.js module you have to declare your external dependencies at the beginning. For that, simply use the require function. 

Typically, for our example connector, we will use:

```javascript
const baseKonnector = require('../lib/base_konnector');
const async = require('async');
const moment = require('moment');
const request = require('request');
const cheerio = require('cheerio');
```

`baseKonnector` is the base declaration of a konnector, which you should extend. It is mandatory if you want to write a javascript konnector. The other dependencies listed above are the most commonly used. You sould crosscheck with your needs and import only libraries you need. Here is why these libs might be interesting for your connector:

* [async](https://github.com/caolan/async) to run some operations asynchronously.
* [moment](http://momentjs.com/) will ease date management a lot.
* [request](https://www.npmjs.com/package/request) is great to fetch webpages you will need to scrap.
* [cheerio](https://www.npmjs.com/package/cheerio) will allow you to select elements from a downloaded html page (scrap the webpage) like if you were using jQuery.

*Note*: There is also a [request-json](https://www.npmjs.com/package/request-json) library available which can be used as a drop-in replacement for `request` to ease a lot the communication with a JSON API.

## Konnector definition

> ⚠️ This section is still being written
> 
> * how to add an icon? Should be fixed after https://github.com/cozy-labs/konnectors/issues/400.

The application needs a definition for your Konnector, composed of:

<dl>
    <dt>name<dt>
    <dd>the displayed name of the Konnector</dd>

    <dt>vendorLink</dt>
    <dd>the website of the vendor related to the konnector. A link to the website is displayed to the user so that he can check he is providing the good credentials. This link is just displayed for info and not used at all for any fetching operation</dd>

    <dt>models</dt>
    <dd>In `javascript`: array of models used by the konnector. In `coffeescript` a Map of models. In any case, we just link previously declared models to the konnector. For more information about models, head over to <a href="https://dev.cozy.io/#main-document-types">the Cozy developper doc</a>. A list of available models in Konnectors is available <a href="https://github.com/cozy-labs/konnectors/tree/master/server/models">here</a>.

For each model you need, don't forget to require them, example:
<pre class="highlight highlight-source-js">
<code>
const Bill = require('../models/bill');
</code>
</pre>
</dd>

    <dt>fields</dt>
    <dd>map of fields offered to the user for configuration of this connector (see below for a detailed list of available fields types)</dd>

    <dt>fetchOperations</dt>
    <dd>array of operations to perform in order to fetch data on the target website. The operations are listed in the order they should be applied</dd>

   <dt>slug</slug>
   <dd>The declaration of the slug is only necessary for coffescript connectors. For the javascript one, this field is calculated by the `baseKonnector` library. If declared, it must equal the file name of the connector</dd>

   <dt>customView</dt>
   <dd>_⚠️ This section is still being written_</dd>
</dl>

In our example connector, the base description would be:

```javascript
module.exports = baseKonnector.createNew({
  // Basic information on the connector
  name: 'My Awesome Website',
  vendorLink: 'https://www.example.com/',

  models: [
    Bill  // Our connector will only fetch Bills
  ],

  // Required fields for our connector
  fields: {
    login: 'text',
    password: 'password',
    folderPath: 'folder'
  } 

  fetchOperations: [
    // We will complete this part at the end of the next section
  ]
});
```

#### List of available field types

Here is a list of all the available fields type for your connector:
<dl>
    <dt>text</dt>
    <dd>simple plain text field</dd>

    <dt>password</dt>
    <dd>hidden text field</dd>

    <dt>folder</dt>
    <dd>selection box to chose a folder from the file application (required to save downloaded files)</dd>
</dl>


### Fetching logic and _layers_

Konnectors uses an architecture based on _layers_ to perform the fetching operations. _Layers_ work the same way as [Express middlewares](http://expressjs.com/guide/using-middleware.html) and they will perform all the fetching, parsing and storing operations.

The parameters and storing data structures are passed from one _layer_ to the next one. Each _layer_ will push new data in these data structures, so the execution order matters. Each _layer_ is a function with a special signature:
```javascript
const myLayer = function (requiredFields, billInfos, data, next) {
  // We will discuss the arguments and what to put here in a few paragraphs
}
```

 _Layers_ are useful as they can be shared between connectors and avoid a lot of code duplication (it may be unclear at the moment, but will most likely make sense after you read [this section](#common-layers)). Typically, in this simple example
```javascript
  fetchOperations: [
    logIn,
    parsePage,
    saveData
  ]
```
our connector will create a fetcher object that will run the three operation layers (`logIn`, `parsePage` and `saveData`) in this given order. They are the only thing specific to your connector that you should write and everything else is shared with other connectors. These three functions will perform the necessary steps to retrieve data and save them into the Cozy:
* `logIn` will log us on the website the connector is using.
* `parsePage` will scrap the page, to extract bills.
* `saveData` will save the found bills into our Cozy.

Each operational layer is a function that should have a predefined signature, with the following arguments:
<dl>
<dt>requiredFields</dt>
<dd>Values given by the user for each field listed in the description</dd>	    
<dt>entries</dt>
<dd>Object to store information related to entries to store into the cozy. This object is passed through all operation layers.</dd>		    
<dt>data</dt>
<dd>Object to store raw information retrieved from the target website. This object is passed through all operation layers.</dd>
<dt>next</dt>
<dd>The function to call when it's time to call the next layer. The operation ends when this function is called.</dd>
</dl>


Here is a typical implementation of the operational layers for our example connector:
```javascript
/**
  * Login layer
  * 
  * This layer will perform the log in and save the session cookie in the request library, to stay logged in in further requests.
  */
function logIn (requiredFields, entries, data, next) {
  // Define request call options
  const options = {
    method: 'POST',
    jar: true,  // Jar is true to store the session cookies in request library
    url: 'https://example.com/login/',  // The login page
    form: {  // The POST data to send to perform login
      login: requiredFields.login,
      password: requiredFields.password,
    }
  };
  
  // Run the query
  request(options, function (err, res, body) {
    // Request stores session cookie in RAM. So now, we can request 
    // the website like we are logged in.
    // Typically, we should check that login was successful here,
    // but for this simple example, we will skip it and assume
    // everything went well
    next();  // Call next layer
  });
}

/**
  * Page parsing layer
  * 
  * This layer will parse the bill page and store the result in the entries field.
  */
function parsePage (requiredFields, entries, data, next) {
  const url = 'https://example.com/bills/';  // The page which lists the bills
  
  entries.fetched = [];  // This will store the fetched bills
  
  // Do the query
  request.get(url, function (err, res, body) {
    // Now, let us parse the results
    // For more information on this, see the next page of this guide
    let $ = cheerio.load(body);
    $('.pane li').each(function () {
      let amount = parseFloat($(this).find('.amount'));
      var date = moment($(this).find('.date'), 'YYYYMM');

      // Push fetched entry
      entries.fetched.push({
        date: date,
        amount: amount,
        vendor: 'MyAwesomeWebsite',
      });
      
      next();  // Call next layer
    });
  });
}

/**
  * Save data to the Cozy layer
  */
function saveData (requiredFields, entries, data, next) {
  // Handle all the fetched entries asynchronously
  async.eachSeries(entries.fetched, function (bill, callback) {
     // Create a bill for every fetched entry
     Bill.create(bill, callback);
  }, next);
}
```

For more information on the scraping of a webpage, how to query a JSON API, etc, please have a look at the [[Tips for writing your own connector]] wiki page.

#### Common layers

Many operations are common to most of the connectors. That's why we created common layers that can be reused in several connectors.

Common layers can be required from the [`lib`](https://github.com/cozy-labs/konnectors/tree/master/server/lib) directory. They act a little bit differently than other layers. When you require them you import a function that will generate the layer that will be used. 

```javascript
const filterExisting = require('../lib/filter_existing');
const saveDataAndFile = require('../lib/save_data_and_file');
const linkBankOperation = require('../lib/link_bank_operation');

// ...

const myKonnector = baseKonnector.createNew({
  // ...
  fetchOperation: [
    logIn,
    parsePage,
    // Read ahead for a description of these common layers
    // TODO filterExisting(log, PhoneBill),
    // TODO saveDataAndFile(log, PhoneBill, 'bouygues', ['facture']),
    // TODO linkBankOperation({
      log: log,
      model: Bill,
      identifier: 'bouyg',
      minDateDelta: 4,
      maxDateDelta: 20,
      amountDelta: 0.1
    })
  ]
});

module.exports = myKonnector;
```

Here is a complete list of available common layers.

##### **filterExisting**

##### Action

It requires that the `entries` object has a `fetched` attribute which is an array of fetched data to save. It will build a `filtered` field which will be an array of data that will contain only data that are not currently stored in the database. It checks for data existence through the data attribute.

###### Parameters

* `log`: a `printit` logger. See the [printit documentation](https://github.com/cozy/printit#it-began-with-a-consolelog) for details
* `model`: a model object to check for.

*Example*

```javascript
filterExisting(log, Bill)  // Filter entries to keep only Bill objects
```

##### **saveDataAndFile**

###### Action

This layer will persist data as a Cozy document for each entries listed in the `filtered` field of the entries object. If a `pdfurl` field is set on the entry object. The file is downloaded and stored in the File application.

*Note*: `pdfUrl` can point to any file, not necessarily a PDF file. The name comes from legacy code and has not been updated.

###### Parameters

* `log`: a `printit` logger. See the [printit documentation](https://github.com/cozy/printit#it-began-with-a-consolelog) for details
* `model`: a model object used to save data.
* `suffix`: added to filename. This allows you to omit the "vendor" property on your bill object.
* `tags`: array of tags to apply to created files

####### Example

```javascript
// Save Github bills with a github suffix and a bill tag
saveDataAndFile(log, Bill, 'github', ['bill']))
```

##### linkBankOperation

###### Action

> ⚠️ This section is still being written

This layer is **specific** to **bill** data. It takes entries stored in the `fetched` field of the `entries` object. Then for each entry it will look for an operation that could match this entry. Once found, it attaches a binary to the bank operation. It's the same binary that is attached to the corresponding file object. 

The criteria to find a matching operation are:

* Operation label should contain one of the identifiers given in parameter.
* The date should be between (bill date - dateDelta) and (bill date + dateDelta). Where dateDelta is given as a parameter and is in days.
* The amount should be between (bill amount - amountDelta) and (bill amount + amountDelta). Where amountDelta is given as a parameter.

###### Parameters

* `log`: a `printit` logger. See the [printit documentation](https://github.com/cozy/printit#it-began-with-a-consolelog) for details
* `model`: a model object to check for.
* `identifier`: a string or an array of strings to look for in the operation label (case insensitive: the layer will automatically set it to lowercase).
* `dateDelta`: the number of days allowed between the bank operation date and the bill date  (15 by default). 
* `amountDelta`: the difference between the bank operation amount and the bill amount (useful when the currency is not the same) (0 by default).
* `isRefund`: boolean telling if the operation is a refund or not. By default, it is `false`. Allows to match only operations with positive amount if set to `true`.

###### Usage

```javascript
linkBankOperation({
    log: log,
    model: Bill,
    identifier: 'github',
    dateDelta: 4,
    amountDelta: 5
})
```

## Translations

To translate the description (or any other field) of your connector, you will need to add a locale key in each of the files in `client/app/locales`.

The key is `konnector description slug` where [*slug* is your connector's slug](#filename-nomenclature).

Example:

```
'konnector description myawesomewebsite': 'Download all your bills from MyAwesomeWebsite Free. This konnector requires the Files application to store the bill PDF files.'
```


Please go on with the advanced [tips for writing your own connector](Tips for writing your own connector).
