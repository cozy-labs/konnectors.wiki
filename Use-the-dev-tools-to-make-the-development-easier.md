> ⚠️ This section is still being written

To run the dev tool just launch the `dev_tools.coffee` script with the Coffeescript runtime:

```
$ coffee dev_tools.coffee [...]
```

Note: you can also use the locally installed CoffeeScript runtime (you need to run `npm install` first) : 
```
$ ./node_modules/.bin/coffee dev_tools.coffee [...]
```

## Before using the dev tool

- Ensure a data-system is running on your system
  - Either by running `cozy-data-system-dev` in another terminal, and leave it launched
  - If you have the `cozy-dev` virtual machine installed on your system, run `cozy-dev vm:start` in the same folder you run `cozy-dev vm:init` (in this folder you can find the file `VagrantFile`
- Install the dependencies of the application by typing `npm install` in the application folder
- Initialize your setup by running `coffee dev_tools.coffee --init`

You are now ready to use the dev tool.
Repeat these steps each time you want to use the dev tool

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
```


## Init

```
$ coffee dev_tools.coffee --init
$ coffee dev_tools.coffee --show CONNECTOR --columns slug,lastImport
$ coffee dev_tools.coffee --status CONNECTOR
```


## Init fields

```
$ coffee dev_tools.coffee --change CONNECTOR --fields login:example@cozy.io,password:******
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
$ coffee dev_tools.coffee --delete CONNECTOR
```