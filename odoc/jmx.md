# jmx

* [JMX.JMX](#JMX.JMX)
* [JMX.attach2Local](#JMX.attach2Local)
* [JMX.getLocals](#JMX.getLocals)
* [JMX.getObject](#JMX.getObject)

----

## JMX.JMX

````javascript
JMX.JMX(aURL, aLogin, aPassword, aProvider) : JMX
````

Creates an instance to connect to aURL (e.g. service:jmx:rmi:///jndi/rmi://127.0.0.1:12345/jmxrmi). If needed aLogin and aPassword can be provided. aProvider can also be specified to access custom MX bean classes (e.g. WebLogic application servers).<br/>
Example:<br/>
<br/>
var jmx = new JMX("service:jmx:rmi:///jndi/rmi://127.0.0.1:12345/jmxrmi");<br/>
<br/>


----

## JMX.attach2Local

````javascript
JMX.attach2Local(aId) : Object
````

Establishes a connection with a local Java process given the aId provided by JMX.getLocals() returning an URL to establish a JMX connection, a list of System environment variables and a Agent describing the Java Management Agent activated on the local Java process.

----

## JMX.getLocals

````javascript
JMX.getLocals() : Object
````

Returns a Locals map with an id and name of each Java process detected locally. To be used with JMX.attach2Local().

----

## JMX.getObject

````javascript
JMX.getObject(aObjName) : Object
````

Obtains a bean aObject (e.g. aObjName = "wedo.openaf:type=Values").<br/>
Example:<br/>
<br/>
jmx.getObject("wedo.openaf:type=Values");<br/>
<br/>


