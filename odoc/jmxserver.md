# jmxserver

* [JMXServer.JMXServer](#JMXServer.JMXServer)
* [JMXServer.addBean](#JMXServer.addBean)
* [JMXServer.addObjectBean](#JMXServer.addObjectBean)
* [JMXServer.start](#JMXServer.start)
* [JMXServer.stop](#JMXServer.stop)

----

## JMXServer.JMXServer

````javascript
JMXServer.JMXServer(aJMXObjectName) : JMXServer
````

Creates a new JMX server instance for a given default JMX object name (defaults to 'wedo.openaf:type=Values'.

----

## JMXServer.addBean

````javascript
JMXServer.addBean(aAttrJSON, getFunction, setFunction, opsFunction) : number
````

Adds a JMX bean given a JSON map of the attributes, aAttrJSON, and corresponding types (e.g. '[writable] double', &nbsp;'[writable] long', '[writable] string', 'operation'). Additionally you must provide a getFunction(aAttrName) that will receive &nbsp;the name of the attribute and should return the value of the attribute and optionally a setFunction(aAttrName, aNewValue) that will receive the name and value of the attribute and should return the new value of the attribute. You can also provide a opsFunction(operation, arrayOfParams, arrayOfSignatures) (arrayOfParams and return should be strings). Returns the number of attributes or 0 if unsuccessful.

----

## JMXServer.addObjectBean

````javascript
JMXServer.addObjectBean(aObjectName, aAttrJSON, getFunction, setFunction, opsFunction) : number
````

Equivalent to JMXServer.addBean but enables you to add a JMX bean a different JMX object name (aObjectName) given &nbsp;a JSON map of the attributes, aAttrJSON, and corresponding types (e.g. '[writable] double', &nbsp;'[writable] long', '[writable] string'). Additionally you must provide a getFunction(aAttrName) that will receive &nbsp;the name of the attribute and should return the value of the attribute and optionally a setFunction(aAttrName, aNewValue) that will receive the name and value of the attribute and should return the new value of the attribute. You can also provide a opsFunction(operation, arrayOfParams, arrayOfSignatures) (arrayOfParams and return should be strings). Returns the number of attributes or 0 if unsuccessful.

----

## JMXServer.start

````javascript
JMXServer.start(aPort, notLocal)
````

Starts the JMX server on the given aPort. You should use the addBean function after starting the server. You can optionally indicate that the server can be accessed from other hosts other than the local (NOT ADVISABLE).

----

## JMXServer.stop

````javascript
JMXServer.stop()
````

Stop the JMX server.

