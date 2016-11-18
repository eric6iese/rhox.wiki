# Installation

## Preparation
Installing rhox is pretty easy if you have the right tools available.

The easiest way to install rhox is via npm, the package manager included in node.js. If you don't have node.js already, then you should consider installing it. If you ever want to use some external js-libraries, then you will need npm anyway. Wether you choose LTS or Current does not matter here.

Get it [here](https://nodejs.org/en/download/).

If you don't want or can't install npm then the following docs also always give you a zip link.
Then just download said file and unpack it in ${RHOX_HOME}/node_modules

## Folder structure
First of all, choose your basedir where you will write all of your rhox-scripts in.
We will call it RHOX_HOME for now, but you don't need an env-variable for it.

```
mkdir ${RHOX_HOME}
cd ${RHOX_HOME}
mkdir node_modules
mkdir scripts
cd ${RHOX_HOME}/scripts
```

'node_modules' is where your libraries (like rhox) will reside. You do not have to create (or care) about this directory if you use npm. Otherwise, you have to maintain and fill it by yourself.

The 'scripts' dir is where your scripts will reside. If can also name it src, js, or whatever you like. What's important is that is one layer below ${RHOX_HOME}


## Choose a require-js implementation for nashorn

Quick route:

```
npm install https://github.com/eric6iese/jvm-npm/releases/download/0.2.0/jvm-npm.tar.gz
set NASHORN_GLOBALS=${RHOX_HOME}/node_modules/jvm-npm/jvm-npm.js
```
This will install the most popular module manager for jvm-javascripting in a custom made build which allows for better debugging and stacktraces when using nashorn. NODE_GLOBAL is an env-variable which you should refer in all scripts. Its needed because without require(), no bootstrapping and module-finding is possible in your scripts. You will find details and alternatives [here](/eric6iese/rhox/wiki/Bootstrapping).

[jvm-npm.zip](https://github.com/eric6iese/jvm-npm/releases/download/0.2.0/jvm-npm.zip)

## Install the rhox modules

We will install all of them for now, but of course it's your choice:
```
npm install https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-classpath.tar.gz
npm install https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-maven.tar.gz
npm install https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-native.tar.gz
npm install https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-shell.tar.gz
```
This will install each rhox-module in the parent directory [locally](https://docs.npmjs.com/getting-started/installing-npm-packages-locally) in a folder called node_modules.

Alternatively, you can install rhox [globally](https://docs.npmjs.com/getting-started/installing-npm-packages-globally) if you do not want to use a common parent folder. But if you organize of your scripts in the scripts-dir (or subfolders of it), then this is not necessary.

[rhox-classpath.zip](https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-classpath.zip), [rhox-maven.zip](https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-maven.zip), [rhox-native.zip](https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-native.zip), [rhox-shell.zip](https://github.com/eric6iese/rhox/releases/download/0.2.0/rhox-shell.zip)

## Linking jjs
Obviously, you will need a java runtime in order to do nashorn scripting. Within jre/bin there's an executable called jjs. This is both a REPL and the runner of your nashorn scripts, see [here](https://docs.oracle.com/javase/8/docs/technotes/guides/scripting/nashorn/shell.html)

If you are using Linux then no further preparation is necessary as long as you integrate the she-bang in all of your scripts (explained above).

On windows, there's no she-bang like mechanism. In order to call nashorn scripts directly by double-clicking on them you should
* Give them another extension than .js like .jjs (damn you windows scripting host!)
* Then double-click on it and choose jjs (via 'more...'-Button) as the default application to run these kinds of files.


## Writing your first rhox script

```javascript
// Require-Bootstrapping
load(java.lang.System.getenv('NASHORN_GLOBALS'));

// Using rhox-maven
var maven = require('rhox-maven');
maven.include('org.apache.commons:commons-lang3:3.4');
maven.include('org.slf4j:slf4j-simple:1.7.21');

var SystemUtils = org.apache.commons.lang3.SystemUtils;
var log = org.slf4j.LoggerFactory.getLogger('');
log.info('You are running on {} with java {}!', SystemUtils.OS_NAME, SystemUtils.JAVA_VERSION);


// Using rhox-native
log.info('The following requires windows and msoffice');
var native = require('rhox-native');
var word = new native.ComObject('Word.Application');
word.Visible=true;
var Document = word.Documents.Add();
var range = Document.Range(0, 0);
range.Text='Hello from Javascript!';
word.Quit();

// Using rhox-shell
var exec = require('rhox-shell').exec;
exec([new java.io.File(java.lang.System.getProperty('java.home'),'bin/jjs')], {in: [
	'print("hello");',
	'print("wow this really works. I called myself!");',
	'print("bye!");',
	'exit()'
]});
```

That's it!

You might want to check out [Documentation](/eric6iese/rhox/wiki/Documentation) and [Libraries](/eric6iese/rhox/wiki/Libraries) now on what you can do with jjs and rhox.