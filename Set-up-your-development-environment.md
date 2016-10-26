### Introduction

Can't wait to have your data automatically stored in your tools? You're in the right place! We are going to help you writing your own data connector. Before starting to write it, you need a proper development environment that requires the following elements:

* [Node.js](#nodejs-4) >= 4.0
* [Coffeescript](#coffeescript-runtime) (to run the dev tools)
* [Data-system](#data-system)
  * [cozy-dev](#cozy-dev) (cozy development environment)
  * [cozy-data-system-dev](#cozy-data-system-dev) (standalone `data-system`)
* [The Konnectors sources](#konnector-source)


### Node.js 4

To install Node.js 4.x, it's **recommended** to use your **distribution package**. If that's not the case, you can find it in the download section of the official website: https://nodejs.org/en/download/.

On Linux, if not using your distribution package, the simplest solution is to download the sources and compile them:

```
wget https://nodejs.org/dist/v4.4.2/node-v4.4.2.tar.gz
tar -xvzf node-v4.4.2.tar.gz
cd node-v4.4.2
./configure
make
sudo make install
```

To check that Node.js is properly installed, type the following commands:

```
node -v
npm -v
```
The output should be `node 4.x` and `npm 2.x`.


### Coffeescript runtime

Coffeescript runtime will allow you to run the dev tools that will help you in making your connector. 

For that simply install it with your distribution packages or the following command:

```
npm install coffee-script -g
```

### Data-system

You need an instance of the data-system running on your system to be able to test and develop a connector. Two possibilities exist : 

* Use the `cozy-dev` virtual machine, it will allow you to have persistent data and a full cozy-stack.
* Use the `cozy-data-system-dev` simplified data-system. The data are then not persistent if you stop the process, but it is enough for developing a new connector.

#### Cozy-dev

An easy way to test and run your konnectors is to use the [cozy development environment](https://dev.cozy.io/#set-up-the-development-environment).

Once you have your development VM up and running, you can proceed. Remember to start again the VM (`cozy-dev vm:start` before coming back to work on Konnectors).

#### Cozy-data-system-dev

An even easier way is to use a locally operated data-system : 

* Install the cozy-data-system-dev package globally  
```
$ sudo npm install -g cozy-data-system-dev
```
* Run it in its own terminal  
```
$ cozy-data-system-dev
```
You will get some messages like this:
```
[2016-10-26 21:33:17:995] warn - indexer | Last index sequence was not found. If no document is indexed yet, it's ok.
In other cases, there is probably an error with the data-system indexer.
[2016-10-26 21:33:17:995] warn - indexer | Last index sequence was not found. If no document is indexed yet, it's ok.
In other cases, there is probably an error with the data-system indexer. 
```
And it's OK :-)

### Konnectors Source

Now get the Konnectors source (it's recommended that you fork the repo first and clone your fork):

```
git clone https://github.com/cozy-labs/konnectors
```

Once you have the sources, install the dependencies:

```
cd konnectors
npm install
```

To get more infos about the way to use these development tools, you can read [this wiki page](Use-the-dev-tools-to-make-the-development-easier), but for now, you are ready to [write your first konnector](Write your first connector)!