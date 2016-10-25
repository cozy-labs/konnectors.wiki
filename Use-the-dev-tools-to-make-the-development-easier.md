> ⚠️ This section is still being written

To run the dev tool just launch the `dev_tools.coffee` script with the Coffeescript runtime:

```
$ coffee dev_tools.coffee [...]
```

_Note_: you can also use the locally installed CoffeeScript runtime (you need to run `npm install` first) : 
```
$ ./node_modules/.bin/coffee dev_tools.coffee [...]
```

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

## Status

Then, you can get the status of your Konnectors install.

```
$ coffee dev_tools --status
```

Or get the status from a single connector:

```
$ coffee dev_tools.coffee --status CONNECTOR
```

This will list all available fields for this connector, and dump status (last success etc).


## Init fields

Once you checked your connector is working and fields are correctly listed, you can set some values for these fields:

```
$ coffee dev_tools.coffee --change CONNECTOR --fields login:example@cozy.io,password:******
```

and check that they are indeed taken into account and saved in database:

```
$ coffee dev_tools.coffee --status CONNECTOR
```


## Import

```
$ coffee dev_tools.coffee --import CONNECTOR
$ coffee dev_tools.coffee --status CONNECTOR
```


## Check data

```
$ coffee dev_tools.coffee --show bill --columns vendor,date,amount --widths 20,20,10
```


## Reset

```
$ coffee dev_tools.coffee --delete bill
```


## List