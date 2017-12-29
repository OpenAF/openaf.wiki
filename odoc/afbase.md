# AF

* [af.compile](#af.compile)
* [af.compileToClasses](#af.compileToClasses)
* [af.cp](#af.cp)
* [af.crypt](#af.crypt)
* [af.decrypt](#af.decrypt)
* [af.e](#af.e)
* [af.encrypt](#af.encrypt)
* [af.enl](#af.enl)
* [af.eval](#af.eval)
* [af.externalAddClasspath](#af.externalAddClasspath)
* [af.externalClass](#af.externalClass)
* [af.externalClassLoader](#af.externalClassLoader)
* [af.externalPlugin](#af.externalPlugin)
* [af.fromArray2Bytes](#af.fromArray2Bytes)
* [af.fromBase64](#af.fromBase64)
* [af.fromBytes2Array](#af.fromBytes2Array)
* [af.fromBytes2String](#af.fromBytes2String)
* [af.fromString2Bytes](#af.fromString2Bytes)
* [af.fromXML](#af.fromXML)
* [af.getClass](#af.getClass)
* [af.getDistribution](#af.getDistribution)
* [af.getOpenAFJar](#af.getOpenAFJar)
* [af.getScopeIds](#af.getScopeIds)
* [af.getVersion](#af.getVersion)
* [af.js2s](#af.js2s)
* [af.load](#af.load)
* [af.loadRequire](#af.loadRequire)
* [af.mkdir](#af.mkdir)
* [af.mv](#af.mv)
* [af.p](#af.p)
* [af.plugin](#af.plugin)
* [af.pnl](#af.pnl)
* [af.rename](#af.rename)
* [af.restartOpenAF](#af.restartOpenAF)
* [af.rm](#af.rm)
* [af.runFromClass](#af.runFromClass)
* [af.sh](#af.sh)
* [af.showDebugger](#af.showDebugger)
* [af.sleep](#af.sleep)
* [af.sync](#af.sync)
* [af.toBase64Bytes](#af.toBase64Bytes)

----

## af.compile

````javascript
af.compile(aScriptString, aSourceName) : Object
````

Compiles the aScriptString executing it and returning the corresponding result. &nbsp;Optionally you can provide aSourceName.

----

## af.compileToClasses

````javascript
af.compileToClasses(aClassfile, aScriptString, aPath)
````

Given aClassfile name, aScriptString and, optionally, a filesystem aPath it will generate Java bytecode as result of compiling the aScriptString into a filesystem aClassfile (on the provided aPath). Example:<br/>
<br/>
af.compileToClasses("SomeClass", "print('hello world!');", "/some/path")<br/>
<br/>


----

## af.cp

````javascript
af.cp(aSourceFilePath, aTargetFilePath)
````

Tries to copy aSourceFilePath to aTargetFilePath preserving file attributes.

----

## af.crypt

````javascript
af.crypt(aKey, aSalt) : String
````

Tries to mimic crypt(3) password encryption using the org.apache.commons.codec.digest.Crypt.crypt function. Please check https://commons.apache.org/proper/commons-codec/apidocs/org/apache/commons/codec/digest/Crypt.html for more.

----

## af.decrypt

````javascript
af.decrypt(aString, aKey) : String
````

Decrypts the provided aString with the provided aKey.

----

## af.e

````javascript
af.e(aString)
````

Outputs to stderr aString ending with a newline.

----

## af.encrypt

````javascript
af.encrypt(aString, aKey) : String
````

Encrypts the provided aString as password for most of the OpenAF password functionality. If aKey is provided it will encrypt using it.

----

## af.enl

````javascript
af.enl(aString)
````

Outputs to stderr aString without a newline on the end.

----

## af.eval

````javascript
af.eval(aScript) : Object
````

Performs the equivalent version of the javascript eval function for the provided aScript. Returns &nbsp;the corresponding result of the evaluation.

----

## af.externalAddClasspath

````javascript
af.externalAddClasspath(aURL)
````

Tries to add aURL to the current classpath. Don't forget that directories must end with a '/', for &nbsp;example: file:/my/own/dir/<br/>
<br/>
Note: This might not work for some JVMs.

----

## af.externalClass

````javascript
af.externalClass(anArrayOfClasspathEntries, aClassName) : JavaClass
````

Returns an external Java class with the aClassName, not included in the initial OpenAF's classpath, loaded from a list of jars/folders in anArrayOfClasspathEntries.

----

## af.externalClassLoader

````javascript
af.externalClassLoader(anArrayOfClasspathEntries) : ClassLoader
````

Returns a ClassLoader suitable to be use with af.getClass to dynamically load Java classes that weren't included &nbsp;on the initial OpenAF's classpath and are included in the jars/folders provided in anArrayOfClasspathEntries.

----

## af.externalPlugin

````javascript
af.externalPlugin(anArrayOfClasspathEntries, aPluginClass)
````

Loads a OpenAF's plugin identified by the aPluginClass that isn't available in the initial OpenAF's classpath, loaded from a list of jars/folders in anArrayOfClasspathEntries.

----

## af.fromArray2Bytes

````javascript
af.fromArray2Bytes(anArray) : anArrayOfBytes
````

Converts a javascript array of integers into a Java anArrayOfBytes.

----

## af.fromBase64

````javascript
af.fromBase64(aBase) : anArrayOfBytes
````

Given aBase as a string or an array of bytes will convert it to anArrayOfBytes in Base 64.

----

## af.fromBytes2Array

````javascript
af.fromBytes2Array(anArrayOfBytes) : Array
````

Converts a Java anArrayOfBytes into a javascript array of integers with the value representation of &nbsp;each byte.

----

## af.fromBytes2String

````javascript
af.fromBytes2String(anArrayOfBytes) : aString
````

Converts anArrayOfBytes into a string.

----

## af.fromString2Bytes

````javascript
af.fromString2Bytes(aString) : anArrayOfBytes
````

Converts aString into anArrayOfBytes.

----

## af.fromXML

````javascript
af.fromXML(aXMLObject) : aString
````

Converts aXMLObject (E4X) into a String. Warning: beware that E4X is an obsolete object.

----

## af.getClass

````javascript
af.getClass(aName, aLoader) : JavaClass
````

Returns the JavaClass object the Java class identified by aName. Optionally you can provide a Java classloader ( this can be the result of using af.externalClassLoader).

----

## af.getDistribution

````javascript
af.getDistribution() : String
````

Returns the current OpenAF's distribution channel.

----

## af.getOpenAFJar

````javascript
af.getOpenAFJar() : String
````

Retrives the fullpath for the OpenAF jar.

----

## af.getScopeIds

````javascript
af.getScopeIds() : Array
````

Returns an array of the current scope IDs.

----

## af.getVersion

````javascript
af.getVersion() : String
````

Returns the current OpenAF's build version.

----

## af.js2s

````javascript
af.js2s(aObject) : String
````

Tries to convert an object into a beautified string representation.

----

## af.load

````javascript
af.load(aFilename)
````

Loads an OpenAF script/file aFilename. The variable __loadedfrom will always be set to the aFilename value a after each execution. The aFilename can be composed not only by a filename but also with a zip/opack file where it resides (for example: "aZipFile.zip::aScriptInsideTheZip.js"). The variable __loadedfromzip would hold, &nbsp;in this case, the zip file from which the script was executed.

----

## af.loadRequire

````javascript
af.loadRequire(arrayOfPaths, isSandboxed)
````

Will redefine the require function on the current scope to use the arrayOfPaths provided. &nbsp;Optionally you can the require function can provide a sandbox enviroment if isSandboxed = true.

----

## af.mkdir

````javascript
af.mkdir(aNewDirectory) : boolean
````

Tries to create aNewDirectory. Returns true if successfull, false otherwise.

----

## af.mv

````javascript
af.mv(aSourceFilePath, aTargetFilePath)
````

Tries to move aSourceFilePath to aTargetFilePath preserving file attributes.

----

## af.p

````javascript
af.p(aString)
````

Outputs to stdout aString ending with a newline.

----

## af.plugin

````javascript
af.plugin(aPluginClass)
````

Loads a OpenAF's plugin class (aPluginClass).

----

## af.pnl

````javascript
af.pnl(aString)
````

Outputs to stdout aString without a newline on the end.

----

## af.rename

````javascript
af.rename(aSourceFilePath, aTargetFilePath)
````

Tries to rename aSourceFilePath to aTargetFilePath.

----

## af.restartOpenAF

````javascript
af.restartOpenAF(aCommandLineArray)
````

Terminates the current OpenAF execution and tries to start a new with the same command line, if aCommandLineArray is not provided. If aCommandLineArray is provided each array element will be use sequentially to build the command line to start a new OpenAF instance.

----

## af.rm

````javascript
af.rm(aFilePath)
````

Tries to delete a file or a directory on the provided aFilePath. In case it's a directory it will try to &nbsp;recursively delete all directory contents.

----

## af.runFromClass

````javascript
af.runFromClass(aCompiledJavascriptClass) : Object
````

Runs aCompiledJavascriptClass returning it's output. Example:<br/>
<br/>
af.compileToClasses("SomeClass", "print('hello world!');", "/some/path");<br/>
var aScriptClass = af.externalClass(["file://some/path/"], "SomeClass");<br/>
af.runFromClass(aScriptClass.newInstance());<br/>
<br/>


----

## af.sh

````javascript
af.sh(commandArguments, aStdIn, aTimeout, shouldInheritIO, aDirectory, returnMap) : String/Map
````

Tries to execute commandArguments (either a String or an array of strings) in the operating system. Optionally aStdIn can be provided, aTimeout can be defined for the execution and if shouldInheritIO is true the stdout, stderr and stdin will be inherit from OpenAF. If shouldInheritIO is not defined or false it will return the stdout of the command execution. It's possible also to provide a different working aDirectory. The variables __exitcode and __stderr can be checked for the command exit code and the stderr output correspondingly. In alternative &nbsp;if returnMap = true a map will be returned with stdout, stderr and exitcode.

----

## af.showDebugger

````javascript
af.showDebugger(shouldRedirect)
````

Shows the default Rhino debugger. If shouldRedirect is true then stdin, stdout and stderr will be &nbsp;redirected to the debugger's console.

----

## af.sleep

````javascript
af.sleep(aTime)
````

Suspends the current script execution (if using Threads only the thread executing this function) for a &nbsp;period of aTime in ms. For example aTime = 1000 would result in suspending the execution for 1 second.

----

## af.sync

````javascript
af.sync(aFunction, aObject)
````

When running in multithreaded scripts will ensure that aFunction is synchronized. Optionally aObject for synchronization can be provided.

----

## af.toBase64Bytes

````javascript
af.toBase64Bytes(arrayOfBytes) : anArrayOfBytes
````

Given arrayOfBytes as a string or an array of bytes in Base 64 will convert it back to an array of bytes.

