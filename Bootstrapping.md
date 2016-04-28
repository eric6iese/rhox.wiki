# Bootstrapping
One of the biggest issues to solve with scripting additions like rhox and the like might be the bootstrapping of the module loader. This might be changed if java 9 is completely ES6 compatible, but up to this point we need a workable and simple solution which can be used in ALL scripts in the same way. That requires two steps:
1. Choose an implementation of the commonjs-require function
2. Load the function in each of your scripts

## select a the require function implementation
First of all, you need an implementation of the require-function for nashorn.
* The best and most well-known implementation of this jvm-npm, a fully working implementation of the npm way of doing require(). It is a side-product of the now abandoned nodyn-Project which tried to provide a full node.js implementation. Get it here: https://github.com/nodyn/jvm-npm
* One of the problems of jvm-npm is that the way in which it invokes your module provides very little support for debugging and logging in java, because the load()-function of nashorn is not used. Therefore your debugger will have no idea from where the script is called, and the stacktraces are also not for the weak of heart. Therefore I have created an fork of jvm-npm which does the compatibility with rhino and other js-engines in favor of a better nashorn experience. Get it here: https://github.com/eric6iese/jvm-npm
* There might also be other alternatives but I would strongly recommend you to make sure that you choose a node-compatible module-loader as rhox also uses node's format.

## load the implementation in your scripts
Loading the requirefunction should be the first line in each of your scripts which is invoked by jjs. There might be other alternatives as well, like classpath magic or stuff on the commandline when invoking jjs, but here I expect you are using jjs the 'normal' way and bootstrap everything in each of your scripts. I would recommend this way because it allows your scripts to be run simpler and on more platforms.  There are various ways to do this, and when considering that should try to use the same idiom in all of your local scripts the same you should choose wisely.

### with Environment variables
Using an enviroment variable is the 'classical' way to do this, with a name like NASHORN_REQUIRE, NASHORN_GLOBALS.

While it offers a very high amount of flexibility and ensures that your scripts always use the 'right' way,
introducing env-variables might annoy some people as there are usually more than enough of these
Choosing an enviroment variable does not solve the problem by itself, but now at least you are free to change the path later on

```javascript
// Accessing env-variables via java's System object:
load(java.lang.System.getenv('NASHORN_GLOBALS'));

// If you are in nashorn shell-scripting mode, you can also use the $ENV-map
// However, I strongly prefer the only slightly longer call via System because it works in all enviroments the same
load($ENV.NASHORN_GLOBALS));
```

### from the Classpath
The more natural approach in java would be to put the script on the classpath
Then you can load i.e. jvm-npm simply like this:
```javascript
// use jvm-npm
load('classpath:jvm-npm.js');

// you might want to rename the script for stylistic reasons:
load('classpath:require.js');
```

The problem here is: 
How to put the script on the classpath in the first place?
The whole reason for an inscript-classpath-manipulation was that scripts should not have to be configured from the outside.
So, supplying it from the commandline via classpath-param is a no-go and also too verbose.

A possible solution to this might be to checkout and compile one of the jvm-npm distributions with maven to get a jar containing the script.
This jar can then be placed in your java/jre/lib/ext folder and 'voila', it just works.
Note that this mechanism is now considered deprecated, but thats not a problem.
Even if java9 removes this feature, it's es6-nashorn implementation might support modules which solve the problem in a much better way.

This solution is elegant and concise, but because it requires modifiying your java-home many peoply might shun away from it.
Its also not portable to other systems where you don't have root permissions (shouldn't be problem for many scripts, but I wanted to mention this)

### from a default Property Directory
You should never hardcore the full or relative path in your scripts!
You can put the Script into one of the default system directories which are easily reached by a call to System.getProperty()
Add a nice-sounding subdirectory to one, and maybe define a wrapper script like globals.js for more flexibility later on and you're done:

```javascript
// stupid choice because you don't need the prefix at all for relative (not recommended) loading
load(System.getProperty('user.dir')/js/globals.js');

// creating scripts in your jdk has exactly the same advantages as the classpath-approach above.
// choose whichever you prefer
load(System.getProperty('java.home')/js/globals.js');

// a better idea. problem is that each user who wants to execute the script must create the dir
// still perhaps the most portable solution out of this bunch
load(System.getProperty('user.home')/js/globals.js');
```

### Recommendation
Like it or not, env-variables are the most flexible approach and make it easier to maintain your scripts.
So go for it unless you REALLY like to use some magic directory (still possible with env-vars) or the classpath.

But when you are using the ENV-Variable approach above, then where to put your script?
There are many different alternatives, and I have to admit that I do not have a preference right now...