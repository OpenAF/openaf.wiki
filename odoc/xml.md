# xml

* [XML.XML](#XML.XML)
* [XML.doc](#XML.doc)
* [XML.find](#XML.find)
* [XML.findAll](#XML.findAll)
* [XML.from](#XML.from)
* [XML.get](#XML.get)
* [XML.toNativeXML](#XML.toNativeXML)
* [XML.w](#XML.w)
* [XML.x](#XML.x)

----

## XML.XML

````javascript
XML.XML(aXML) : XML
````

Creates a XML object instance. You can provide a string representation of an XML to instantiate the internal representation. NOTE: This plugin uses a DOM parser (all XML will be read into memory).

----

## XML.doc

````javascript
XML.doc() : Document
````

Returns the org.w3c.dom.Document object with the internal representation.

----

## XML.find

````javascript
XML.find(aXPathQuery) : Node
````

Returns an org.w3c.dom.Node object from the XPathQuery provided.

----

## XML.findAll

````javascript
XML.findAll(aXPathQuery) : NodeList
````

Returns a org.w3c.dom.NodeList object given the XPathQuery provided.

----

## XML.from

````javascript
XML.from(aXPathQuery) : Object
````

Returns an XMLBuilder2 object from the XPathQuery provided.

----

## XML.get

````javascript
XML.get(aXPathQuery) : String
````

Returns the string value for the given XPathQuery provided.

----

## XML.toNativeXML

````javascript
XML.toNativeXML() : Object
````

Returns an E4X representation.

----

## XML.w

````javascript
XML.w() : String
````

Returns the internal representation into a XML string.

----

## XML.x

````javascript
XML.x(aRoot) : Object
````

Starts a XMLBuilder2 object given a root element string. This code:<br/>
<br/>
plugin("XML");<br/>
plugin("Beautifiers");<br/>
var xml = new XML();<br/>
xml.x("test")<br/>
 .e("test1").a("status", "ok").a("language", "javascript")<br/>
 &nbsp;.e("path").a("type", "sharepath")<br/>
 &nbsp; .t("\\\\machine\\share\\test1")<br/>
 &nbsp;.up()<br/>
 .up()<br/>
 .e("test2").a("status", "ongoing").a("language", "python")<br/>
 &nbsp;.e("path").a("type", "URL")<br/>
 &nbsp; .t("http://some.url/test2");<br/>
\ &nbsp;print(beautify.xml(xml.w()));<br/>
\ &nbsp;var nodes = xml.findAll("/test/*");<br/>
for(var i = 0; i < nodes.getLength(); i++) {<br/>
 &nbsp;var name = nodes.item(i).getNodeName();<br/>
 &nbsp; var status = nodes.item(i).getAttributes().getNamedItem("status").getNodeValue();<br/>
 &nbsp; //var value = notes.item(i).getTextContent();<br/>
 &nbsp; print("name = " + name + <br/>
	 &nbsp;"; status = " + status + "; " + <br/>
	 &nbsp;"; " + xml.get("//" + name + "/path/@type") + <br/>
 &nbsp; &nbsp; &nbsp; " = " + xml.get("//" + name + "/path"));<br/>
}<br/>
<br/>
will generate the following output:<br/>
<br/>
<test><br/>
 &nbsp; <test1 language="javascript" status="ok"><br/>
 &nbsp; &nbsp; &nbsp; <path type="sharepath">\\machine\share\test1</path><br/>
 &nbsp; </test1><br/>
 &nbsp; <test2 language="python" status="ongoing"><br/>
 &nbsp; &nbsp; &nbsp;<path type="URL">http://some.url/test2</path><br/>
 &nbsp; </test2><br/>
</test><br/>
name = test1; status = ok; ; sharepath = \\machine\share\test1<br/>
name = test2; status = ongoing; ; URL = http://some.url/test2<br/>


