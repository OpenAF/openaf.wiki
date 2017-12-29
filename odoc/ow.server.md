# ow.server

* [ow.server.auth.add](#ow.server.auth.add)
* [ow.server.auth.check](#ow.server.auth.check)
* [ow.server.auth.del](#ow.server.auth.del)
* [ow.server.auth.dump](#ow.server.auth.dump)
* [ow.server.auth.initialize](#ow.server.auth.initialize)
* [ow.server.checkIn](#ow.server.checkIn)
* [ow.server.daemon](#ow.server.daemon)
* [ow.server.getPid](#ow.server.getPid)
* [ow.server.httpd.addHTTPCode](#ow.server.httpd.addHTTPCode)
* [ow.server.httpd.addMimeType](#ow.server.httpd.addMimeType)
* [ow.server.httpd.authBasic](#ow.server.httpd.authBasic)
* [ow.server.httpd.getFromOpenAF](#ow.server.httpd.getFromOpenAF)
* [ow.server.httpd.getFromZip](#ow.server.httpd.getFromZip)
* [ow.server.httpd.getMimeType](#ow.server.httpd.getMimeType)
* [ow.server.httpd.mapRouteWithLibs](#ow.server.httpd.mapRouteWithLibs)
* [ow.server.httpd.replyFile](#ow.server.httpd.replyFile)
* [ow.server.httpd.replyRedirect](#ow.server.httpd.replyRedirect)
* [ow.server.httpd.route](#ow.server.httpd.route)
* [ow.server.httpd.start](#ow.server.httpd.start)
* [ow.server.httpd.stop](#ow.server.httpd.stop)
* [ow.server.jmx.call](#ow.server.jmx.call)
* [ow.server.jmx.get](#ow.server.jmx.get)
* [ow.server.jmx.localConnect](#ow.server.jmx.localConnect)
* [ow.server.jmx.serverExec](#ow.server.jmx.serverExec)
* [ow.server.jmx.set](#ow.server.jmx.set)
* [ow.server.ldap](#ow.server.ldap)
* [ow.server.ldap.close](#ow.server.ldap.close)
* [ow.server.ldap.search](#ow.server.ldap.search)
* [ow.server.ldap.searchStrings](#ow.server.ldap.searchStrings)
* [ow.server.ldap.startTLS](#ow.server.ldap.startTLS)
* [ow.server.openafServer.exec](#ow.server.openafServer.exec)
* [ow.server.openafServer.load](#ow.server.openafServer.load)
* [ow.server.openafServer.start](#ow.server.openafServer.start)
* [ow.server.openafServer.stop](#ow.server.openafServer.stop)
* [ow.server.processArguments](#ow.server.processArguments)
* [ow.server.rest.parseIndexes](#ow.server.rest.parseIndexes)
* [ow.server.rest.reply](#ow.server.rest.reply)
* [ow.server.rest.replyData](#ow.server.rest.replyData)
* [ow.server.rest.writeIndexes](#ow.server.rest.writeIndexes)
* [ow.server.simpleCheckIn](#ow.server.simpleCheckIn)

----

## ow.server.auth.add

````javascript
ow.server.auth.add(aUser, aPass)
````

Adds the aUser and aPass to the current authentication list.

----

## ow.server.auth.check

````javascript
ow.server.auth.check(aUser, aPass) : boolean
````

Checks if the aUser and aPass provided are authenticated with the current internal list (returns true) or not (returns false).

----

## ow.server.auth.del

````javascript
ow.server.auth.del(aUser)
````

Removes the aUSer from the current authentication list.

----

## ow.server.auth.dump

````javascript
ow.server.auth.dump() : Map
````

Dumps the current authentication list into a Map.

----

## ow.server.auth.initialize

````javascript
ow.server.auth.initialize(aPreviousDumpMap)
````

Initializes with a previous dump from ow.server.auth.dump.

----

## ow.server.checkIn

````javascript
ow.server.checkIn(aPidFile, onAlreadyRunning, onShutdown, anExitCode) : Boolean
````

Will check if a server for the give aPidFile is running or not. Will return false if it's running &nbsp;and server start shouldn't proceed. Will return true if nothing is running and server start should proceed. Optionally you can provide an onShutdown function to execute any code needed upon controlled shutdown of the server and provide an onAlreadyRunning function (that will received the corresponding aPidFile). If the onAlreadyRunning function returns false the process will exit with -1 (or the anExitCode provided), if true will continue processing. Example:<br/>
<br/>
var params = processExpr();<br/>
ow.server.checkIn("server.pid", function(aPid) {<br/>
 &nbsp; log("there is another me " + aPid + " already running... bye!");<br/>
 &nbsp; if (isDefined(params.restart)) {<br/>
 &nbsp; &nbsp; &nbsp;log("I will kill him!");<br/>
 &nbsp; &nbsp; &nbsp;pidKill(ow.server.getPid(aPid), true);<br/>
 &nbsp; &nbsp; &nbsp;return true;<br/>
 &nbsp; } else {<br/>
 &nbsp; &nbsp; &nbsp;log("... I will die now...");<br/>
 &nbsp; &nbsp; &nbsp;return false;<br/>
 &nbsp; }<br/>
}, function() {<br/>
 &nbsp; log("I'm going to die....");<br/>
});<br/>
<br/>
ow.server.daemon();<br/>
<br/>
(available after ow.loadServer())

----

## ow.server.daemon

````javascript
ow.server.daemon(aTimePeriod, aPeriodicFunction)
````

Will start an infinite cycle to keep a server running. If aTimePeriod (in ms) is not provided a default of 5 seconds will be considered. Optionally you can provide aPeriodicFunction to run every aTimePeriod. If this aPeriodicFunction returns true, the infinite cycle is broken. (available after ow.loadServer())

----

## ow.server.getPid

````javascript
ow.server.getPid(aPidFile) : String
````

Retrieve the server pid on the given aPidFile. (available after ow.loadServer())

----

## ow.server.httpd.addHTTPCode

````javascript
ow.server.httpd.addHTTPCode(aCodeRef, aCodeNum)
````

Adds a new HTTP aCodeNum number that will be referenced by the name aCodeRef.

----

## ow.server.httpd.addMimeType

````javascript
ow.server.httpd.addMimeType(anExtension, aMimeType)
````

Adds a new aMimeType for the corresponding anExtension.

----

## ow.server.httpd.authBasic

````javascript
ow.server.httpd.authBasic(aRealm. aHTTPd, aReq, aAuthFunc, aReplyFunc, aUnAuthFunc) : Map
````

Wraps a httpd reply with basic HTTP authentication for the provided aRealm on the aHTTPd server. The aReq request map should be provided along with aAuthFunc (that receives the user and password and should return true of false if authentication is successful). If authentication is successful aReplyFunc will be executed receiving aHTTPd and aReq. Otherwise an optional aUnAuthFunc will be executed also receiving aHTTPd and aReq. Example:<br/>
<br/>
ow.server.httpd.route(hs, ow.server.httpd.mapRoutesWithLibs(hs, {<br/>
 &nbsp; "/f": function(req) { <br/>
 &nbsp; &nbsp; &nbsp;return ow.server.httpd.authBasic(<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; "realm", hs, req,<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; function(user, pass) {<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;if (user == "adm" && pass == "Password1") return true; else return false;<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; },<br/>
 &nbsp;	 &nbsp; &nbsp;function(hss, areq) {<br/>
	 &nbsp; &nbsp; &nbsp; return ow.server.httpd.replyFile(hss, "/some/path", "/f", areq.uri);<br/>
	 &nbsp; &nbsp;},<br/>
	 &nbsp; &nbsp;function(hss, ar) {<br/>
	 &nbsp; &nbsp; &nbsp; return hss.reply("Not authorized.", "text/plain", ow.server.httpd.codes.UNAUTHORIZED);<br/>
	 &nbsp; &nbsp;}<br/>
 &nbsp; &nbsp; );<br/>
 &nbsp;}<br/>
}),<br/>
function(req) {<br/>
 &nbsp; return hs.replyOKText("nothing here...");<br/>
}<br/>
);<br/>
<br/>


----

## ow.server.httpd.getFromOpenAF

````javascript
ow.server.httpd.getFromOpenAF(aResource, inBytes, anEncoding) : anArrayOfBytes
````

Retrieves aResource, as anArrayOfBytes, from the openaf.jar. This resource can be inBytes = true or not and anEncoding can be provided.

----

## ow.server.httpd.getFromZip

````javascript
ow.server.httpd.getFromZip(aZipFile, aResource, inBytes, anEncoding) : anArrayOfBytes
````

Retrieves aResource, as anArrayOfBytes, from aZipFile. This resource can be inBytes = true or not and anEncoding can be provided.

----

## ow.server.httpd.getMimeType

````javascript
ow.server.httpd.getMimeType(aFilename) : String
````

Tries to determine the mime type of aFilename and returns it. If not determined it will default to application/octet-stream.

----

## ow.server.httpd.mapRouteWithLibs

````javascript
ow.server.httpd.mapRouteWithLibs(aHTTPd, aMapOfRoutes) : Map
````

Helper to use with ow.server.httpd.route to automatically add routes for JQuery, Backbone, Handlebars, jLinq and Underscore from the openaf.jar.

----

## ow.server.httpd.replyFile

````javascript
ow.server.httpd.replyFile(aHTTPd, aBaseFilePath, aBaseURI, aURI, notFoundFunction, documentRootArray) : Map
````

Provides a helper aHTTPd reply that will enable the download of a file, from aBaseFilePath, given aURI part of &nbsp;aBaseURI. Optionally you can also provide a notFoundFunction and an array of file strings (documentRootArraY) to replace as documentRoot. Example:<br/>
<br/>
ow.server.httpd.route(hs, ow.server.httpd.mapRoutesWithLibs(hs, {<br/>
 &nbsp; "/stuff/to/server": function(req) {<br/>
 &nbsp; &nbsp; &nbsp;return ow.server.httpd.replyFile(hs, "/some/path/to/serve/files", "/stuff/to/server", req.uri);<br/>
 &nbsp; }<br/>
},<br/>
function(req) {<br/>
 &nbsp; return hs.replyOKText("nothing here...");<br/>
}<br/>
);<br/>
<br/>


----

## ow.server.httpd.replyRedirect

````javascript
ow.server.httpd.replyRedirect(aHTTPd, newLocation) : Map
````

Provides a helper aHTTPd reply that will redirect the request to the newLocation provided (HTTP code 303).

----

## ow.server.httpd.route

````javascript
ow.server.httpd.route(aHTTPd, aMapOfRoutes, aDefaultRoute, aPath, aPreRouteFunc)
````

Adds a request router to aHTTPd given aMapOfRoutes. This router will use aPath if defined or /r otherwise. Optionally you can also specify aPreRouteFunc that will run before any routing is made.<br/>
Example:<br/>
<br/>
ow.loadServer();<br/>
var hs = ow.server.httpd.start(17878);<br/>
ow.server.httpd.route(hs, ow.server.httpd.mapRoutesWithLibs(hs, {<br/>
		"/myapp": function(req) {<br/>
			return hs.replyOKText("my stuff!!");<br/>
		}<br/>
}),<br/>
function(req) {<br/>
		return hs.replyOKText("nothing here...");<br/>
});<br/>
log("READY!");<br/>
ow.server.daemon();<br/>
<br/>
(available after ow.loadServer())

----

## ow.server.httpd.start

````javascript
ow.server.httpd.start(aPort, aHost, keyStorePath, password, errorFunction) : Object
````

Will prepare a HTTP server to be used returning a HTTPServer object. Optionally you can provide &nbsp;aPort where you want the HTTP server to run. Otherwise a free port will be assigned. (available after ow.loadServer())

----

## ow.server.httpd.stop

````javascript
ow.server.httpd.stop(aHTTPd)
````

Will stop the aHTTPd server running. &nbsp;(available after ow.loadServer())

----

## ow.server.jmx.call

````javascript
ow.server.jmx.call(aJMXObject, objName, aOperation, param1, ...) : value
````

Invokes aOperation on the object objName using aJMXObject connected to a server using ow.server.jmx.serverExec. Optionally you can provide extra arguments to be passed to the jmx remote operation. Example (based on ow.server.jmx.serverExec):<br/>
<br/>
var jmx = ow.loadServer().jmx.localConnect("12345");<br/>
ow.server.jmx.call(jmx, "wedo.openaf:type=server", "increment"); // 1<br/>
ow.server.jmx.call(jmx, "wedo.openaf:type=server", "resetTo", 10); // 10

----

## ow.server.jmx.get

````javascript
ow.server.jmx.get(aJMXObject, objName, aProperty) : value
````

Returns the current value of aProperty on the object objName using aJMXObject connected to a JMX server.

----

## ow.server.jmx.localConnect

````javascript
ow.server.jmx.localConnect(aPid) : JMX
````

Tries to connect with a local aPid via JMX and returns a JMX plugin object instance. If no aPid is provided it will try to retrieve the current process pid and connect to it.

----

## ow.server.jmx.serverExec

````javascript
ow.server.jmx.serverExec(aParamsArray, aFunction)
````

Helper function to be used with JMXServers. Receives aParamsArray passed on the JMX bean operations handling function and will call aFunction passing the parameters as arguments and converting the returned result into a JSON string to be transmitted to the calling JMX client. Example:<br/>
<br/>
plugin("JMX");<br/>
var jmxs = new JMXServer("wedo.openaf:type=server");<br/>
jmxs.start();<br/>
<br/>
var c = 0;<br/>
jmxs.addBean({"count": "long", "increment": "operation", "resetTo": "operation"},<br/>
 &nbsp;function(key) { if (key == "count") return c; },<br/>
 &nbsp;function(key, value) { if (key == "count") c = value; },<br/>
 &nbsp;function(op, params) { switch(op) {<br/>
 &nbsp; &nbsp; case "increment": return ow.server.jmx.serverExec(params, function() { return ++c; });<br/>
 &nbsp; &nbsp; case "resetTo" &nbsp;: return ow.server.jmx.serverExec(params, function(v) { c = v; });<br/>
 &nbsp; &nbsp; }<br/>
 &nbsp;}<br/>
);

----

## ow.server.jmx.set

````javascript
ow.server.jmx.set(aJMXObject, objName, aProperty, aNewValue)
````

Sets aProperty with the value aNewValue on the object objName using aJMXObject connected to a JMX server.

----

## ow.server.ldap

````javascript
ow.server.ldap(aServer, aUsername, aPassword) : Object
````

Creates a ow.server.ldap object for the given aServer, aUsername and aPassword. Example:<br/>
<br/>
var ldapAdServer = "ldap://ldap.forumsys.com:389";<br/>
var ldapUsername = "cn=read-only-admin,dc=example,dc=com";<br/>
var ldapPassword = "password";<br/>
<br/>
var ldap = new ow.server.ldap(ldapAdServer, ldapUsername, ldapPassword);<br/>
var res = ldap.search("dc=example,dc=com", "(uid=*)");<br/>
<br/>
print(beautifier(res));<br/>


----

## ow.server.ldap.close

````javascript
ow.server.ldap.close()
````

Closes the current connection.

----

## ow.server.ldap.search

````javascript
ow.server.ldap.search(baseSearch, searchFilter) : Array
````

Tries to return the result of using searchFilter under the baseSearh. See also ow.server.ldap

----

## ow.server.ldap.searchStrings

````javascript
ow.server.ldap.searchStrings(baseSearch, searchFilter) : Array
````

Tries to return the result of using searchFilter under the baseSearch converting each entry to string See also ow.server.ldap

----

## ow.server.ldap.startTLS

````javascript
ow.server.ldap.startTLS()
````

Starts TLS over the current connection.

----

## ow.server.openafServer.exec

````javascript
ow.server.openafServer.exec(aId, aScript, aServerPid)
````

Tries to execute the given aScript locally or in the aServerPid provided (created by a ow.server.openafServer.start). Optionally you can also specify aId.

----

## ow.server.openafServer.load

````javascript
ow.server.openafServer.load(aId, aScriptFilePath, aServerPid)
````

Tries to execute the given aScriptFilePath locally or in the aServerPid provided (created by a ow.server.openafServer.start). Optionally you can also specify aId.

----

## ow.server.openafServer.start

````javascript
ow.server.openafServer.start(aId, aPort, notLocal)
````

Starts an internal JMX server with a give optional aId. If there is a need to access it externally &nbsp;(do keep in mind security) you can provide also aPort. This server allows for the load or execution &nbsp;of OpenAF scripts. In extreme cases you can use notLocal = true to make the server available outside the localhost (NOT ADVISABLE!).

----

## ow.server.openafServer.stop

````javascript
ow.server.openafServer.stop()
````

Attempts to stop the existing server.

----

## ow.server.processArguments

````javascript
ow.server.processArguments(aRouterFunction, aMainSeparator, aSubSeparator) : Array
````

Processes the __expr (-e or opack arguments) value for arguments splitting first by aMainSeparator (if not defined defaults to " ") and then splitting by aSubSeparator (if not defined defaults to "="). Example with &nbsp;__expr = "opensomething exec count=5=123 some=1<br/>
<br/>
ow.server.processArguments(function(aParam) { ... });<br/>
<br/>
Will produce function calls where aParam will have the following values:<br/>
<br/>
"opensomething"<br/>
"exec"<br/>
[ "count", "5", "123" ]<br/>
[ "some", "1" ]<br/>
<br/>
(available after ow.loadServer())

----

## ow.server.rest.parseIndexes

````javascript
ow.server.rest.parseIndexes(aBaseURI, aHTTPRequest) : Map
````

Given aBaseURI and aHTTPRequest will parse and determine the implicit REST API indexes

----

## ow.server.rest.reply

````javascript
ow.server.rest.reply(aBaseURI, aRequest, aCreateFunc, aGetFunc, aSetFunc, aRemoveFunc) : RequestReply
````

Provides a REST compliant HTTPServer request replier given a aBaseURI, aRequest, aCreateFunc, aGetFunc, aSetFunc and aRemoveFunc. Each function will receive a map with the provided indexes from the request.<br/>
<br/>
var hs = ow.loadServer().httpd.start(8080);<br/>
ow.server.httpd.route(hs, ow.server.httpd.mapRoutesWithLibs(hs, {<br/>
 &nbsp; "/rest": function(req) { return ow.server.rest.reply("/rest", req,<br/>
 &nbsp; &nbsp; &nbsp;function(idxs, data) { // Create and return a map },<br/>
 &nbsp; &nbsp; &nbsp;function(idxs) &nbsp; &nbsp; &nbsp; { // Get and return a map },<br/>
 &nbsp; &nbsp; &nbsp;function(idxs, data) { // Set and return a map },<br/>
 &nbsp; &nbsp; &nbsp;function(idxs) &nbsp; &nbsp; &nbsp; { // Remove and return a map }<br/>
 &nbsp; )}}, function(req) { return hs.replyOKText("nothing here"); });<br/>
ow.server.daemon();<br/>
\

----

## ow.server.rest.replyData

````javascript
ow.server.rest.replyData(aBaseURI, aRequest, aDataArray) : RequestReply
````

Provides a REST JSON compliant HTTPServer request replier given a aBaseURI, aRequest and aDataArray. &nbsp;The data array provided will be manipulated by REST calls.<br/>
<br/>
var hs = ow.loadServer().httpd.start(8080);<br/>
ow.server.httpd.route(hs, ow.server.httpd.mapRoutesWithLibs(hs, {<br/>
 &nbsp; "/rest": function(req) { <br/>
 &nbsp; &nbsp; &nbsp;return ow.server.rest.replyData("/rest", req, myData);<br/>
 &nbsp; });<br/>
ow.server.daemon();<br/>
\

----

## ow.server.rest.writeIndexes

````javascript
ow.server.rest.writeIndexes(aPropsMap) : String
````

Given a map of REST API indexes (aPropsMap) will return a corresponding URI. Note: just a shortcut for ow.obj.rest.writeIndexes.

----

## ow.server.simpleCheckIn

````javascript
ow.server.simpleCheckIn(aName)
````

If aName is provided it will check for 'aName.pid'. If the pid is running it will stop the current execution unless &nbsp;stop or restart is provided as a script parameter. If stop is provided as a script parameter it will stop execution and try to kill the existing pid (force stop will try to kill it anyway). If restart is provided as a script parameter it will continue execution and try to kill the existing pid.

