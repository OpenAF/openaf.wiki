* [af.compile](#afcompile)
* [af.compileToClasses](#afcompiletoclasses)
* [af.cp](#afcp)
* [af.create2FACredentials](#afcreate2facredentials)
* [af.crypt](#afcrypt)
* [af.decrypt](#afdecrypt)
* [af.e](#afe)
* [af.encrypt](#afencrypt)
* [af.enl](#afenl)
* [af.eval](#afeval)
* [af.externalAddClasspath](#afexternaladdclasspath)
* [af.externalClass](#afexternalclass)
* [af.externalClassLoader](#afexternalclassloader)
* [af.externalPlugin](#afexternalplugin)
* [af.fromArray2Bytes](#affromarray2bytes)
* [af.fromBase64](#affrombase64)
* [af.fromBytes2Array](#affrombytes2array)
* [af.fromBytes2InputStream](#affrombytes2inputstream)
* [af.fromBytes2OutputStream](#affrombytes2outputstream)
* [af.fromBytes2String](#affrombytes2string)
* [af.fromInputStream2Bytes](#affrominputstream2bytes)
* [af.fromInputStream2String](#affrominputstream2string)
* [af.fromString2Bytes](#affromstring2bytes)
* [af.fromString2InputStream](#affromstring2inputstream)
* [af.fromString2OutputStream](#affromstring2outputstream)
* [af.fromXML](#affromxml)
* [af.get2FAToken](#afget2fatoken)
* [af.getClass](#afgetclass)
* [af.getDistribution](#afgetdistribution)
* [af.getOpenAFJar](#afgetopenafjar)
* [af.getScopeIds](#afgetscopeids)
* [af.getVersion](#afgetversion)
* [af.js2s](#afjs2s)
* [af.load](#afload)
* [af.loadRequire](#afloadrequire)
* [af.mkdir](#afmkdir)
* [af.mv](#afmv)
* [af.newOutputStream](#afnewoutputstream)
* [af.p](#afp)
* [af.plugin](#afplugin)
* [af.pnl](#afpnl)
* [af.rename](#afrename)
* [af.restartOpenAF](#afrestartopenaf)
* [af.rm](#afrm)
* [af.runFromClass](#afrunfromclass)
* [af.sh](#afsh)
* [af.showDebugger](#afshowdebugger)
* [af.sleep](#afsleep)
* [af.sync](#afsync)
* [af.toBase64Bytes](#aftobase64bytes)
* [af.validate2FA](#afvalidate2fa)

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

## af.create2FACredentials

````javascript
af.create2FACredentials(anAccountName, anIssuer) : Map
````

Given anAccountName and anIssuer will create a the 2FA/TOTP (Time-Based One-Time Password) returning a map with the scratchCodes, the verificationCode, the key, the openaf encryptedKey, the QR code URL &nbsp;and the OTP URL.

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

## af.fromBytes2InputStream

````javascript
af.fromBytes2InputStream(anArrayOfBytes) : Stream
````

Converts anArrayOfBytes into a ByteArrayInputStream.

----

## af.fromBytes2OutputStream

````javascript
af.fromBytes2OutputStream(anArrayOfBytes) : Stream
````

Converts anArrayOfBytes into a ByteArrayOutputStream. After using this stream you can, for example, use .toString and toByteArray methods from the resulting stream.

----

## af.fromBytes2String

````javascript
af.fromBytes2String(anArrayOfBytes) : aString
````

Converts anArrayOfBytes into a string.

----

## af.fromInputStream2Bytes

````javascript
af.fromInputStream2Bytes(aStream) : anArrayOfBytes
````



----

## af.fromInputStream2String

````javascript
af.fromInputStream2String(aStream) : String
````

Tries to convert an input aStream into a String.

----

## af.fromString2Bytes

````javascript
af.fromString2Bytes(aString) : anArrayOfBytes
````

Converts aString into anArrayOfBytes.

----

## af.fromString2InputStream

````javascript
af.fromString2InputStream(aString) : Stream
````

Converts aString into a ByteArrayInputStream.

----

## af.fromString2OutputStream

````javascript
af.fromString2OutputStream(aString) : Stream
````

Converts aString into a ByteArrayOutputStream. After using this stream you can, for example, use .toString and toByteArray methods from the resulting stream.

----

## af.fromXML

````javascript
af.fromXML(aXMLObject) : aString
````

Converts aXMLObject (E4X) into a String. Warning: beware that E4X is an obsolete object.

----

## af.get2FAToken

````javascript
af.get2FAToken(aKey) : String
````

Given 2FA aKey it will return the current token. Note: it will use the current date/time of the system so it must be in sync with the authenticator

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

## af.newOutputStream

````javascript
af.newOutputStream() : Stream
````

Creates a new ByteArrayOutputStream. After using this stream you can, for example, use .toString and toByteArray methods from the resulting stream.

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

----

## af.validate2FA

````javascript
af.validate2FA(aKey, aToken) : boolean
````

Given aToken and a 2FA aKey returns true if it's valid. Note: it will use the current date/time of the system so it must be in sync with the authenticator app; scratchCodes are not handled.

