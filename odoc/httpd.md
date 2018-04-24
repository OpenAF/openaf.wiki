* [HTTPd.HTTPd](#httpdhttpd)
* [HTTPd.add](#httpdadd)
* [HTTPd.addEcho](#httpdaddecho)
* [HTTPd.addFileBrowse](#httpdaddfilebrowse)
* [HTTPd.addSession](#httpdaddsession)
* [HTTPd.addStatus](#httpdaddstatus)
* [HTTPd.addXDTServer](#httpdaddxdtserver)
* [HTTPd.delSession](#httpddelsession)
* [HTTPd.getPort](#httpdgetport)
* [HTTPd.getSession](#httpdgetsession)
* [HTTPd.hasSession](#httpdhassession)
* [HTTPd.reply](#httpdreply)
* [HTTPd.replyBytes](#httpdreplybytes)
* [HTTPd.replyOKBin](#httpdreplyokbin)
* [HTTPd.replyOKHTML](#httpdreplyokhtml)
* [HTTPd.replyOKJSON](#httpdreplyokjson)
* [HTTPd.replyOKText](#httpdreplyoktext)
* [HTTPd.replyOKXML](#httpdreplyokxml)
* [HTTPd.replyStream](#httpdreplystream)
* [HTTPd.setDefault](#httpdsetdefault)
* [HTTPd.setSession](#httpdsetsession)
* [HTTPd.stop](#httpdstop)

----

## HTTPd.HTTPd

````javascript
HTTPd.HTTPd(aPort, aLocalInteface, keyStorePath, keyStorePassword, logFunction)
````

Creates a HTTP server instance on the provided port and optionally on the identified local interface. If the port provided is 0 or negative a random port will be assigned. To determine what this port is &nbsp;you can use the function HTTPServer.getPort(). If keyStorePath is defined, the corresponding SSL Key Store will be used (connections will be https) with the provided keyStorePassword. Do note that the keyStorePath should be included in the OpenAF classpath. The logFunction, if defined, will be called by the server whenever there is any logging to be performed &nbsp;by the HTTPServer. This function will receive 3 arguments. Example:<br/>
<br/>
plugin("HTTPServer");<br/>
var s = new HTTPd(8091, undefined, undefined, undefined, function(aType, aMsg, anException) {<br/>
 &nbsp; if(aType.toString() != "DEBUG" && anException.getMessage() != "Broken pipe")<br/>
 &nbsp; &nbsp; &nbsp;logErr("Type: " + aType + " | Message: " + aMsg + anException.printStackTrace());<br/>
});<br/>
s.addEcho("/echo"); s.add("/stuff", function(req) {<br/>
 &nbsp; print(beautifier(req));<br/>
 &nbsp; return s.replyOKText("Stuff!!");<br/>
};<br/>
s.setDefault("/stuff");<br/>
\ &nbsp;To generate a SSL key store you can use Java's keytool:<br/>
<br/>
keytool -genkey -keyalg RSA -alias selfsigned -keystore keystore.jks -storepass password -validity 360 -keysize 2048 -ext SAN=DNS:localhost,IP:127.0.0.1 &nbsp;-validity 9999<br/>
<br/>
And then add keystore.jks to the openaf.jar and have keyStorePath = "/keystore.jks".

----

## HTTPd.add

````javascript
HTTPd.add(aURI, aFunction)
````

Adds a custom responder to the provided URI. Any call to the URI will trigger a call to &nbsp;the provided function. The function will receive the request as an argument. For example:<br/>
<br/>
 &nbsp;var hs = new HTTPd(1234);<br/>
 &nbsp;hs.add("/example", function(req) { hs.replyOKText(beautifier(req)); } <br/>


----

## HTTPd.addEcho

````javascript
HTTPd.addEcho(aURI)
````

Adds a echo responder to the provided URI. Useful for debugging http requests to &nbsp;a server instance.

----

## HTTPd.addFileBrowse

````javascript
HTTPd.addFileBrowse(aURI, aFilepath)
````

Adds a responder to the provided URI that provides a very basic file browse to the provided aFilepath. Warning: keep in mind that this will expose files without any credential checking.

----

## HTTPd.addSession

````javascript
HTTPd.addSession(aSessionID)
````

Provides a simple session track mechanism adding the session ID provided. See HTTPServer.setSession to add data.

----

## HTTPd.addStatus

````javascript
HTTPd.addStatus(aURI)
````

Adds a status responder to the provided URI. Useful for debugging proposes

----

## HTTPd.addXDTServer

````javascript
HTTPd.addXDTServer(aURI, aAuthFunction, aOpsBrokerFunction)
````

Adds a WeDo XDT server responder to the provided URI with authentication provided by the aAuthFunction and operations provided by the aOpsBrokerFunction. For example:<br/>
<br/>
 &nbsp;var hs = new HTTPd(1234);<br/>
 &nbsp;hs.addXDTServer('/xdt',<br/>
 &nbsp; &nbsp;function(auth) {<br/>
 &nbsp; &nbsp; &nbsp; if (auth.getUser() == 'adm' && auth.getPass() == 'Password1') {<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;return true;<br/>
 &nbsp; &nbsp; &nbsp; } else {<br/>
 &nbsp; &nbsp; &nbsp; 	 return false;<br/>
 &nbsp; &nbsp; &nbsp; }<br/>
 &nbsp; &nbsp;},<br/>
 &nbsp; &nbsp;function(sessionId, operation, paramIn, request) {<br/>
 &nbsp; &nbsp; &nbsp; switch(operation) {<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;case "HelloWorld":<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return {"hello": "world!"};<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;case "Ping":<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return paramIn;<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;default:<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; return paramIn;<br/>
 &nbsp; &nbsp; &nbsp; }<br/>
 &nbsp; &nbsp;}<br/>
 &nbsp;);<br/>
<br/>


----

## HTTPd.delSession

````javascript
HTTPd.delSession(aSessionID)
````

Removes the provided session ID data from memory.

----

## HTTPd.getPort

````javascript
HTTPd.getPort() : number
````

Returns the listen port of the HTTP server instance.

----

## HTTPd.getSession

````javascript
HTTPd.getSession(aSessionID) : Object
````

Retrieves the current data stored for the provided session ID.

----

## HTTPd.hasSession

````javascript
HTTPd.hasSession(aSessionID) : boolean
````

Returns true if the provided session ID was add to memory. False otherwise.

----

## HTTPd.reply

````javascript
HTTPd.reply(data, aMimetype, aHTTPCode, aMapOfHeaders) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return aMimetype (string representation) with the provided data (string format) and the aHTTPCode and the map of extra HTTP headers.

----

## HTTPd.replyBytes

````javascript
HTTPd.replyBytes(data, aMimetype, aHTTPCode, aMapOfHeaders) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return aMimetype (string representation) with the provided data (as an array of bytes), the aHTTPCode and the map of extra HTTP headers.

----

## HTTPd.replyOKBin

````javascript
HTTPd.replyOKBin(data) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return application/octet-stream mimetype with the provided data (as an array of bytes) and a HTTP code of OK.

----

## HTTPd.replyOKHTML

````javascript
HTTPd.replyOKHTML(data) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return a HTML mimetype with the provided data (in string format) and a HTTP code of OK.

----

## HTTPd.replyOKJSON

````javascript
HTTPd.replyOKJSON(data) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return a JSON mimetype with the provided data (in string format) and a HTTP code of OK.

----

## HTTPd.replyOKText

````javascript
HTTPd.replyOKText(data) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return a text mimetype with the provided data and a HTTP code of OK.

----

## HTTPd.replyOKXML

````javascript
HTTPd.replyOKXML(data) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return a XML mimetype with the provided data (in string format) and a HTTP code of OK.

----

## HTTPd.replyStream

````javascript
HTTPd.replyStream(stream, aMimetype, aHTTPCode, aMapOfHeaders) : Object
````

Builds a response object suitable to provide a reply to a HTTP request for a function used with the HTTPServer.add method. It will return aMimetype (string representation) with the provided input stream, the aHTTPCode and the map of extra HTTP headers.

----

## HTTPd.setDefault

````javascript
HTTPd.setDefault(aURI)
````

Sets the default URI to redirect all requests that don't have a responder associated. For example:<br/>
<br/>
 &nbsp;var hs = new HTTPd(1234);<br/>
 &nbsp;hs.addEcho("/echo");<br/>
 &nbsp;hs.setDefault("/echo");<br/>
<br/>


----

## HTTPd.setSession

````javascript
HTTPd.setSession(aSessionID, anObject)
````

Sets the provided anObject as the session data for the session ID provided.

----

## HTTPd.stop

````javascript
HTTPd.stop()
````

Tries to stop the currently running HTTP server instance.

