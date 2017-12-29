# http

* [HTTP.exec](#HTTP.exec)
* [HTTP.get](#HTTP.get)
* [HTTP.getErrorResponse](#HTTP.getErrorResponse)
* [HTTP.getResponse](#HTTP.getResponse)
* [HTTP.http](#HTTP.http)
* [HTTP.login](#HTTP.login)
* [HTTP.response](#HTTP.response)
* [HTTP.responseBytes](#HTTP.responseBytes)
* [HTTP.responseCode](#HTTP.responseCode)
* [HTTP.responseHeaders](#HTTP.responseHeaders)
* [HTTP.responseStream](#HTTP.responseStream)
* [HTTP.responseType](#HTTP.responseType)
* [HTTP.wsConnect](#HTTP.wsConnect)

----

## HTTP.exec

````javascript
HTTP.exec(aUrl, aRequestType, aIn, aRequestMap, isBytes, aTimeout, returnStream) : Object
````

Builds a HTTP request for the aURL provided with aRequestType (e.g. "GET" or "POST") sending aIn body request (or "") and optionally sending aRequestMap headers and optionally specifying &nbsp;if the response isBytes and providing an optional custom HTTP aTimeout. &nbsp;If returnStream = true the response and return value will be in the form of a JavaStream.

----

## HTTP.get

````javascript
HTTP.get(aUrl, aIn, aRequestMap, isBytes, aTimeout, returnStream)
````

Builds a HTTP request for the aURL with a POST sending aIn body request (or "") and optionally sending aRequestMap headers and optionally specifying &nbsp;if the response isBytes and providing an optional custom HTTP aTimeout. If returnStream = true, the response will be in &nbsp;the form of a JavaStream (please use the returnStream function).

----

## HTTP.getErrorResponse

````javascript
HTTP.getErrorResponse() : Object
````

Returns the HTTP request error result string.

----

## HTTP.getResponse

````javascript
HTTP.getResponse() : Object
````

Returns the HTTP request result string or array of bytes.

----

## HTTP.http

````javascript
HTTP.http(aURL, aRequestType, aIn, aRequestMap, isBytes, aTimeout, returnStream)
````

Builds a HTTP request for the aURL provided with aRequestType (e.g. "GET" or "POST") sending aIn body request (or "") and optionally sending aRequestMap headers and optionally specifying &nbsp;if the response isBytes and providing an optional custom HTTP aTimeout. &nbsp; If needed use java.lang.System.setProperty("sun.net.http.allowRestrictedHeaders", "true") to &nbsp;allow you to use restricted request headers. If returnStream = true, the response will be in &nbsp;the form of a JavaStream (please use the returnStream function).

----

## HTTP.login

````javascript
HTTP.login(aUser, aPassword, forceBasic, urlPartial)
````

Tries to build a simple password authentication with the provided aUser and aPassword (encrypted or not). By default it tries to use the Java Password Authentication but it forceBasic = true it will force basic authentication to be use. It's advisable to use urlPartial to associate a login/password to a specific URL location.

----

## HTTP.response

````javascript
HTTP.response() : String
````

Returns the HTTP request result as a string (if isBytes = false or default)

----

## HTTP.responseBytes

````javascript
HTTP.responseBytes() : ArrayOfBytes
````

Returns the HTTP request result as an array of bytes (if isBytes = true)

----

## HTTP.responseCode

````javascript
HTTP.responseCode() : Number
````

Returns the HTTP request response code (e.g. 404, 500, ...)

----

## HTTP.responseHeaders

````javascript
HTTP.responseHeaders() : Map
````

Returns a Map with the response headers of the HTTP request.

----

## HTTP.responseStream

````javascript
HTTP.responseStream() : JavaStream
````

Returns a JavaStream if the option of returnStream = true in the previous instance function called.

----

## HTTP.responseType

````javascript
HTTP.responseType() : String
````

Returns the HTTP request response content mime type.

----

## HTTP.wsConnect

````javascript
HTTP.wsConnect(anURL, onConnect, onMsg, onError, onClose, aTimeout, supportSelfSigned) : WebSocketClient
````

Tries to establish a websocket connection (ws or wss) and returns a jetty WebSocketClient java object. As callbacks you should defined onConnect, onMsg, onError and onClose. The onConnect callback will &nbsp;provide, as argument, the created session that you should use to send data; the onMsg callback will provide, as arguments, aType (either "text" or "bytes"), aPayload (string or array of bytes) and an offset and length (in case type is "bytes"); the onError callback will provide the cause; the onClose callback will provide aStatusCode and aReason. You can optionally provide aTimeout (number) and indicate if self signed SSL certificates should be accepted (supportSelfSigned = true). Example:<br/>
<br/>
plugin("HTTP");<br/>
var session; var output = "";<br/>
var client = (new HTTP()).wsConnect("ws://echo.websocket.org",<br/>
 &nbsp;function(aSession) { log("Connected"); session = aSession; },<br/>
 &nbsp;function(aType, aPayload, aOffset, aLength) { if (aType == "text") output += aPayload; },<br/>
 &nbsp;function(aCause) { logErr(aCause); },<br/>
 &nbsp;function(aStatusCode, aReason) { log("Closed (" + aReason + ")"); }<br/>
);<br/>
session.getRemote().sendString("Hello World!");<br/>
while(output.length < 1) { sleep(100); };<br/>
client.stop();<br/>
print(output);<br/>
<br/>
NOTE: this functionality is only available if used with JVM >= 1.8<br/>
<br/>


