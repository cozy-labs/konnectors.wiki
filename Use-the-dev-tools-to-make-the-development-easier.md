> ⚠️ This section is still being written

To run the dev tool just launch the `dev_tools.coffee` script with the Coffeescript runtime:

```
$ coffee dev_tools.coffee [...]
```

_Note_: you can also use the locally installed CoffeeScript runtime (you need to run `npm install` first) : 
```
$ ./node_modules/.bin/coffee dev_tools.coffee [...]
```

Examples on this page will use the "freemobile" connector. Of course, you should replace it with your own connector :)

## Before using the dev tools

* Ensure a data-system is running on your system
  * Either by running `cozy-data-system-dev` in another terminal, and leave it running
  * Or by running `cozy-dev` (`cozy-dev vm:start` in the same folder you run `cozy-dev vm:init` which is a folder with a file `VagrantFile`)
* Install the dependencies of the application by typing `npm install` in the application folder
* Initialize your setup by running `coffee dev_tools.coffee --init`

You are now ready to use the dev tools. You should repeat these steps each time you want to use the dev tools.

## Usage

```
$ coffee dev_tools.coffee -h

  Usage: dev_tools.coffee [options]

  Options:

    -h, --help                  output usage information
    -a, --status [connector]    Show given connector data
    -i, --import <connector>    Run import for given konnector.
    -k, --change <connector>    Change field values for given konnector.
    -f, --fields <fieldValues>  New value to set as fields.
    -n, --init                  Init connectors metadata.
    -s, --show <docType>        Show documents for given model.
    -d, --delete <docType>      Delete documents for given model.
    -c, --columns <columns>     Set column names for data table.
    -w, --widths <widths>       Set widths for data table columns.
    -l, --list                  List the slugs of all available konnectors
```


## Init

You should run the `init` command whenever you update the models, create new requests or relaunch a non-persistent `cozy-data-system-dev`. It will update the database to match the current Konnectors status.

```
$ coffee dev_tools.coffee --init
```

_Note_: You may get a bunch of 

> warn - Cozy DB | Warning : cast ignored property 'name' on 'ClassFromGetModel'

when running the `init` command. This simply means the model in database has some fields which are not replicated in the model defined in Konnectors, and you can simply ignore it as long as you did not touch anything model related.


_Note_: It is safe to `init` multiple times. The following `init` calls will only add new connectors, and won't do anything to previously existing ones. That means that if you update an existing connector definition, running `init` again won't update it, and you should clear the database first.

## Status

Then, you can get the status of your Konnectors install.

```
$ coffee dev_tools --status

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
$ coffee dev_tools.coffee --status freemobile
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

Once you checked your connector is working and fields are correctly listed, you can set some values for these fields:

```
$ coffee dev_tools.coffee --change freemobile --fields login:12345678,password:foobar,folderPath:
info - Konnector dev tool | Changing fields for freemobile with login:12345678,password:foobar,folderPath:.
Moment Timezone 0.5.3 was already loaded with data from 2016c
info - Konnector dev tool | Fields were successfully changed for freemobile
Note: only fields described in the connector file are stored.
```

and check that they are indeed taken into account and saved in database:

```
$ coffee dev_tools.coffee --status freemobile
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
$ coffee dev_tools.coffee --import freemobile
[...]

$ coffee dev_tools.coffee --status freemobile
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

**TODO**

Then, you can explore the fetched data using the `show` argument.

```
$ coffee dev_tools.coffee --show bill --columns vendor,date,amount --widths 20,20,10
```


## Delete

**TODO**

```
$ coffee dev_tools.coffee --delete bill
```

Note that a call to `--delete` will only delete items of the specified model. That is `--delete bill` will only delete bill and will leave any eventual `file` model associated to bills. You should then remove them as well, using `--delete file` if you want to remove anything.


## List

List the slug of all available connectors.

```
$ coffee dev_tools.coffee --list
Moment Timezone 0.5.3 was already loaded with data from 2016c
┌────────────────────┬────────────────────┐
│ slug               │ vendor             │
├────────────────────┼────────────────────┤
│ ameli              │                    │
├────────────────────┼────────────────────┤
│ aprr               │                    │
├────────────────────┼────────────────────┤
│ birthdays          │                    │
├────────────────────┼────────────────────┤
│ bouyguesbox        │                    │
├────────────────────┼────────────────────┤
│ bouyguestelecom    │                    │
├────────────────────┼────────────────────┤
│ captain_train      │                    │
├────────────────────┼────────────────────┤
│ digitalocean       │                    │
├────────────────────┼────────────────────┤
│ directenergie      │                    │
├────────────────────┼────────────────────┤
│ doctolib           │                    │
├────────────────────┼────────────────────┤
│ electrabel         │                    │
├────────────────────┼────────────────────┤
│ facebook_events    │                    │
├────────────────────┼────────────────────┤
│ free               │                    │
├────────────────────┼────────────────────┤
│ freemobile         │                    │
├────────────────────┼────────────────────┤
│ github             │                    │
├────────────────────┼────────────────────┤
│ githubcommits      │                    │
├────────────────────┼────────────────────┤
│ googlecontacts     │                    │
├────────────────────┼────────────────────┤
│ ical_feed          │                    │
├────────────────────┼────────────────────┤
│ isen               │                    │
├────────────────────┼────────────────────┤
│ jawbone            │                    │
├────────────────────┼────────────────────┤
│ kimsufi_ca         │                    │
├────────────────────┼────────────────────┤
│ kimsufi_eu         │                    │
├────────────────────┼────────────────────┤
│ linkedin           │                    │
├────────────────────┼────────────────────┤
│ materiel_net       │                    │
├────────────────────┼────────────────────┤
│ nest               │                    │
├────────────────────┼────────────────────┤
│ numericable        │                    │
├────────────────────┼────────────────────┤
│ online_net         │                    │
├────────────────────┼────────────────────┤
│ orange             │                    │
├────────────────────┼────────────────────┤
│ ovh_ca             │                    │
├────────────────────┼────────────────────┤
│ ovh_eu             │                    │
├────────────────────┼────────────────────┤
│ podcast            │                    │
├────────────────────┼────────────────────┤
│ rescuetime         │                    │
├────────────────────┼────────────────────┤
│ runabove           │                    │
├────────────────────┼────────────────────┤
│ sfr_box            │                    │
├────────────────────┼────────────────────┤
│ sfr_mobile         │                    │
├────────────────────┼────────────────────┤
│ sosh               │                    │
├────────────────────┼────────────────────┤
│ soyoustart_ca      │                    │
├────────────────────┼────────────────────┤
│ soyoustart_eu      │                    │
├────────────────────┼────────────────────┤
│ twitter            │                    │
├────────────────────┼────────────────────┤
│ uber               │                    │
├────────────────────┼────────────────────┤
│                    │                    │
├────────────────────┼────────────────────┤
│ meetup             │                    │
├────────────────────┼────────────────────┤
│ vente_privee       │                    │
├────────────────────┼────────────────────┤
│ virgin_mobile      │                    │
├────────────────────┼────────────────────┤
│ voyages_sncf       │                    │
├────────────────────┼────────────────────┤
│ withings           │                    │
└────────────────────┴────────────────────┘
45 rows
*******************************************************************************
```

## Testing your connector within Konnectors UI

**TODO**