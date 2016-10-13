> ⚠️ This section is still being written

To run the dev tool just launch the `dev_tools.coffee` script with the Coffeescript runtime:

```bash
$ coffee dev_tools.coffee [...]
```


## Usage

```bash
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

```bash
$ coffee dev_tools.coffee --init
$ coffee dev_tools.coffee --show konnector --columns slug,lastImport
$ coffee dev_tools.coffee --status do
```


## Init fields

```bash
$ coffee dev_tools.coffee --change do --fields login:frank@cozycloud.cc,password:******
$ coffee dev_tools.coffee --status do
```


## Import

```bash
$ coffee dev_tools.coffee --import do
$ coffee dev_tools.coffee --status do
```


## Check data

```bash
$ coffee dev_tools.coffee --show bill --columns vendor,date,amount --widths 20,20,10
```


## Reset

```bash
$ coffee dev_tools.coffee --delete bill
$ coffee dev_tools.coffee --delete konnector
```