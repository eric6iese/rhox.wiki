# Rhox Documentation

## About Rhox
First of all: Rhox is intended to help you writing scripts, nothing else. It might be useful for enterprise or application development if that requires on-demand loading of classes and downloads of maven artifacts and a really simple (though inefficient) way to use native libraries.

It takes many of its inspirations from groovy. rhox-classpath, for example, takes its inspiration from groovy's Rootloader, and rhox-maven is comparable to groovy-grape.

Rhox's design goals are:
* Do not write your own libraries - where applicable, rhox reuses other libraries and encourages you to do so. If there is a good library in java or javascript available, then use it.
* Bridging - Rhox tries to fill gaps between libraries, nothing more. There will be no javascript-friendly facades around apis which are already good enough to use. For that reason, there will never ever be a ~~rhox-shell-module~~, or a rhox-windows-automation-module. ~~For the former, countless java-exec-libraries exist which can be loaded via rhox-maven~~ (or so I thought), while the later is done by AutoIt, which can be loaded as a ComObject with rhox-native.
* Minimalistic API - if rhox really must provide an API, then expect it to be extremly small and focussed on the concrete problem. Rhox will interact only with core javascript-types like strings or simple inline-objects.

# Rhox API Documetation
The following paragraphs list all 'official' methods provided by rhox.
A module might export more functions, for the time being these are considered as internal functions whose contract might break with any minor version. In other words: Don't use them. :-)

## rhox-classpath
```javascript
var classpath = require("rhox-classpath");

// Adds all jars directly in the lib-folder to the classpath
classpath.include('lib/*.jar');

// Adds the directory classes to the classpath
classpath.include('mystuff/classes')

// Adds all files in directly in files, be it jars, directories or readme-files
classpath.include('files/*')

// include will not add files which already exist on the classpath
// because of lib/*.jar statement above, the file already exists
classpath.include('lib/something.jar');

// NOTE: deep matching by ** is currently not possible:
classpath.include('lib/**.jar'); // result is not defined

```

rhox-classpath is the core module upon which all other rhox-libraries are depend. It allows you to add files at runtime to the classpath, i.e. within a script. In practice, you should only use this add some of your custom-made libs to the classpath, or if you are on a system with no internet access. For all other usecase, rhox-maven should be prefered (see below).

## rhox-maven
```javascript
var classpath = require("rhox-maven");

// Resolves (and potentially downloads) guava, commons-lang and slf4j via maven, including all transitive artifacts like slf4j-api
maven.include('com.google.guava:guava:19.0',
        'org.apache.commons:commons-lang3:3.4',
        {group: 'org.slf4j', name: 'slf4j-simple', version: '1.7.21'});

// Of course you can call include with just one dependency. In this case, the duplicate guava library will not be added again
maven.include('com.google.guava:guava:19.0');

var logger = org.slf4j.LoggerFactory.getLogger('');
var ImmutableList = com.google.common.collect.ImmutableList;

logger.info("Hello: {}", ImmutableList.of(1, 2, 3);

// Gotcha: This will currently be added because this is a different file than guava 18.0
// the result of this is therefore undefined, try to avoid using multiple versions directly for now
maven.include('com.google.guava:guava:18.0');
```

rhox-maven is an 'upgrade' to rhox-classpath in that it directly resolves dependency identifiers from maven. If you know gradle then the syntax should be familiar to you. In general you should prefer the string-syntax over the verbose one because its shorter, but of course that's entirely up to you. Supported attributes are group, name, [ext (extension)], [classifier] and version.

How does it work? Internally rhox-maven uses 'aether', the maven repository connector to resolve dependencies. Your local repository settings and network and proxy configuration are directly taken out of ~/.m2/settings.xml. So if you have already have a configured maven instance it will just work, otherwise (like, if you are behind a proxy) refer to maven how to set it up. Like maven, dependencies are only downloaded if they are not in your local repository to avoid unnessary network connections.

Note that rhox-maven does not expose the aether libraries to your classpath, it uses an internal classloader to avoid sideeffects if the internal libraries are ever changed. The same is true for all rhox-libraries which include additional jars, by the way.

## rhox-native
```javascript
var native = require('rhox-native');
// Builds up a connection to a registered com object in msoffice
var word = new native.win32.ComObject('Word.Application');

// Com-Properties can be directly read and written
word.Visible=true;

// Functions are invoked natively like in VBA
var Document = word.Documents.Add();
var range = Document.Range(0, 0);
range.Text='Hello from Javascript!';
word.Quit();
```

Rhox-Native internally wraps the java native interface (jna) and provides adapters which make it simple to call native functions from javascript. Currently, only ms-com is supported, and not a direct access to native functions of DLLs or libs. These will might be implemented later.

The syntax above closely resembles VBA and 'upgrades' Nashorn to a microsoft automation language. For example you can use AutoItX to directly record keyboard typings and window-controls. It was, in fact, the primary driver behind the whole rhox project. Note, however, that the 'concise' syntax comes at the cost of error-tracing - it is not possible to debug com-objects, and of course, unlike with ms-languages there is no kind of autocompletion available.

Therefore if you want to use this you need to read the documentation of the com api carefully. We will give some recommendations which apis are really useful with rhox on the scripting-tipps page.

## rhox-shell
```javascript
var shell = require(rhox-shell);

// Prints hello to stdout (on windows, prefix this with 'cmd /c')
shell.exec('echo hello');

// Executes echo again, but sends out to an array insteadof stdout
// take note of arg-based way to execute an command. that's just like in java's ProcessBuilder or Runtime.exec
var output = [];
shell.exec('echo hello', {out: output});
shell.exec(['echo', 'world'], {out: output});

// Prints 'hello,world'
print(output);

// executes ping
var proc = shell.start('ping www.google.de');
print('ping is still running');
proc.waitFor();


// there are a lot of different ways to redirect output:
// append out and err to a file in unix way. options include '>', '&>', '>>', '<'.
shell.exec('ping www.google.de', {'&>>': 'myfile.txt'});
// send both out and err to an array
shell.exec('ping www.google.de', {'&out': output});

```
Rhox-Shell 


Have fun and report all bugs which you find! :-)