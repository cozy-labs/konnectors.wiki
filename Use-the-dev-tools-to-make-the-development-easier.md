> ⚠️ This section is still being written

To run the dev tool just launch the `dev_tools` `npm` script (note the mandatory `--` before passing extra arguments):

```
$ npm run dev_tools -- [...]
```

Examples on this page will use the "freemobile" connector. Of course, you should replace it with your own connector :)

## Before using the dev tools

* Ensure a data-system is running on your system
  * Either by running `cozy-data-system-dev` in another terminal, and leave it running
  * Or by running `cozy-dev` (`cozy-dev vm:start` in the same folder you run `cozy-dev vm:init` which is a folder with a file `VagrantFile`)
* Install the dependencies of the application by typing `npm install` in the application folder
* Build the server-side application `npm run build:server`. This is **important** and should be repeated **after any changes** to your konnectors as the dev tools will use the built version of the konnectors.
* Initialize your setup by running `npm run dev_tools -- --init`

You are now ready to use the dev tools. You should repeat these steps each time you want to use the dev tools.

## Usage

```
$ npm run dev_tools -- -h

  Usage: dev_tools [options]

  Options:

    -h, --help                  output usage information
    -a, --status [connector]    Show connectors data
    -i, --import <connector>    Run import for given konnector.
    -k, --change <connector>    Change field values for given konnector.
    -f, --fields <fieldValues>  New value to set as fields.
    -n, --init                  Init connectors metadata.
    -s, --show <docType>        Show documents for given model.
    -d, --delete <docType>      Delete documents for given model.
    -c, --columns <columns>     Set column names for data table.
    -w, --widths <widths>       Set widths for data table columns.
    -l, --list                  List the slugs of all available konnectors
    -p, --purge [connector]     Purge connectors from database.
```


## Init

You should run the `init` command whenever you update the models, create new requests or relaunch a non-persistent `cozy-data-system-dev`. It will update the database to match the current Konnectors status.

```
$ npm run dev_tools -- --init
```

_Note_: You may get a bunch of 

> warn - Cozy DB | Warning : cast ignored property 'name' on 'ClassFromGetModel'

when running the `init` command. This simply means the model in database has some fields which are not replicated in the model defined in Konnectors, and you can simply ignore it as long as you did not touch anything model related.


_Note_: It is safe to `init` multiple times. The following `init` calls will only add new connectors, and won't do anything to previously existing ones. That means that if you update an existing connector definition, running `init` again won't update it, and you should clear the database first.

## Status

Then, you can get the status of your Konnectors install.

```
$ npm run dev_tools -- --status

Moment Timezone 0.5.3 was already loaded with data from 2016c
[2016-10-25 15:31:16:634] warn - Fields variable undefined, use current one instead.
{ slug: 'ameli',
  accounts: [],
  fields: 
   { login: 'text',
     password: 'password',
     bank_identifier: 'string',
     folderPath: 'folder' },
  lastSuccess: undefined,
  lastImport: undefined,
  isImporting: false,
  importInterval: 'none',
  importErrorMessage: null }
*******************************************************************************
[...]
```

Or get the status from a single connector:

```
$ npm run dev_tools -- --status freemobile
Moment Timezone 0.5.3 was already loaded with data from 2016c
[2016-10-25 15:32:09:586] warn - Fields variable undefined, use current one instead.
{ slug: 'freemobile',
  accounts: [],
  fields: { login: 'text', password: 'password', folderPath: 'folder' },
  lastSuccess: undefined,
  lastImport: undefined,
  isImporting: false,
  importInterval: 'none',
  importErrorMessage: null }
*******************************************************************************
```

This will list all available fields for this connector, and dump status (last success etc).


## Init fields

Once you checked your connector is working and fields are correctly listed, you can set some values for these fields (fields description should be a valid JSON object):

```
$ npm run dev_tools -- --change freemobile --fields '{ "login": "12345678", "password": "foobar", "folderPath": "."}'

info - Konnector dev tool | Changing fields for freemobile with { "login": "12345678", "password": "foobar", "folderPath": "."}.
Moment Timezone 0.5.3 was already loaded with data from 2016c
info - Konnector dev tool | Fields were successfully changed for freemobile
Note: only fields described in the connector file are stored.
```

and check that they are indeed taken into account and saved in database:

```
$ npm run dev_tools -- --status freemobile
Moment Timezone 0.5.3 was already loaded with data from 2016c
[2016-10-25 15:33:21:700] warn - Fields variable undefined, use current one instead.
{ slug: 'freemobile',
  accounts: [ { login: '12345678', folderPath: '' } ],
  fields: { login: 'text', password: 'password', folderPath: 'folder' },
  lastSuccess: undefined,
  lastImport: undefined,
  isImporting: false,
  importInterval: 'none',
  importErrorMessage: null }
*******************************************************************************
```


## Import

And finally, you can trigger an import for this connector:

```
$ npm run dev_tools -- --import freemobile
[...]

$ npm run dev_tools -- --status freemobile
Moment Timezone 0.5.3 was already loaded with data from 2016c
[2016-10-25 15:37:58:438] warn - Fields variable undefined, use current one instead.
{ slug: 'freemobile',
  accounts: [ { login: '12345678', folderPath: '' } ],
  fields: { login: 'text', password: 'password', folderPath: 'folder' },
  lastSuccess: 2016-10-25T19:37:13.416Z,
  lastImport: 2016-10-25T19:37:13.416Z,
  isImporting: false,
  importInterval: 'none',
  importErrorMessage: null }
*******************************************************************************
```

(`status` command is here to ensure that the `import` operation did work)


## Explore fetched data

Then, you can explore the fetched data using the `show` argument.

```
$ npm run dev_tools -- --show bill --columns vendor,date,amount --widths 20,20,10

**TODO: example output**
```


## Delete

You can delete some data from the cozy database using the `delete` command with a model name.

```
$ npm run dev_tools -- --delete bill
```
will delete any `Bill` in your cozy database.

Note that a call to `--delete` will only delete items of the specified model. That is `--delete bill` will only delete bill and will leave any eventual `file` model associated to bills. You should then remove them as well, using `--delete file` if you want to remove anything.


## Reset

If you want to deinit some (or all) of the connectors, you can use the `purge` command.

```
$ npm run dev_tools -- --purge uber

Moment Timezone 0.5.3 was already loaded with data from 2016c
info - Konnector dev tool | Done deleting.
```

or simply do `npm run dev_tools -- --purge` to deinit all the connectors.


## List

List the slug of all available connectors.

```
$ npm run dev_tools -- --list
Moment Timezone 0.5.3 was already loaded with data from 2016c
┌────────────────────┐
│ slug               │
├────────────────────┤
│ ameli              │
├────────────────────┤
│ aprr               │
├────────────────────┤
│ birthdays          │
├────────────────────┤
│ bouyguesbox        │
├────────────────────┤
│ bouyguestelecom    │
├────────────────────┤
│ captain_train      │
├────────────────────┤
│ digitalocean       │
├────────────────────┤
│ directenergie      │
├────────────────────┤
│ doctolib           │
├────────────────────┤
│ electrabel         │
├────────────────────┤
│ facebook_events    │
├────────────────────┤
│ free               │
├────────────────────┤
│ freemobile         │
├────────────────────┤
│ github             │
├────────────────────┤
│ githubcommits      │
├────────────────────┤
│ googlecontacts     │
├────────────────────┤
│ isen               │
├────────────────────┤
│ jawbone            │
├────────────────────┤
│ kimsufi_ca         │
├────────────────────┤
│ kimsufi_eu         │
├────────────────────┤
│ linkedin           │
├────────────────────┤
│ materiel_net       │
├────────────────────┤
│ meetup             │
├────────────────────┤
│ nest               │
├────────────────────┤
│ numericable        │
├────────────────────┤
│ online_net         │
├────────────────────┤
│ orange             │
├────────────────────┤
│ ovh_ca             │
├────────────────────┤
│ ovh_eu             │
├────────────────────┤
│ podcast            │
├────────────────────┤
│ rescuetime         │
├────────────────────┤
│ runabove           │
├────────────────────┤
│ sfr_box            │
├────────────────────┤
│ sfr_mobile         │
├────────────────────┤
│ sosh               │
├────────────────────┤
│ soyoustart_ca      │
├────────────────────┤
│ soyoustart_eu      │
├────────────────────┤
│ twitter            │
├────────────────────┤
│ uber               │
├────────────────────┤
│ ical_feed          │
├────────────────────┤
│ vente_privee       │
├────────────────────┤
│ virgin_mobile      │
├────────────────────┤
│ virgin_mobile      │
├────────────────────┤
│ voyages_sncf       │
├────────────────────┤
│ voyages_sncf       │
├────────────────────┤
│ withings           │
└────────────────────┘
46 rows
*******************************************************************************
```

## Testing your connector within Konnectors UI

Now that you have successfully tested your connector from the command-line dev tools, you might want to test it from a dev konnectors app itself. If you have a running `data-system` running as stated above, just run `npm run start` from the root folder and head to `http://localhost:9358` to browse your dev instance of konnectors.