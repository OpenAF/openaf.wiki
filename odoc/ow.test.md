* [ow.test.assert](#owtestassert)
* [ow.test.getChannel](#owtestgetchannel)
* [ow.test.reset](#owtestreset)
* [ow.test.setMemoryProfile](#owtestsetmemoryprofile)
* [ow.test.setOutput](#owtestsetoutput)
* [ow.test.setShowStackTrace](#owtestsetshowstacktrace)
* [ow.test.start](#owteststart)
* [ow.test.stop](#owteststop)
* [ow.test.test](#owtesttest)
* [ow.test.testExternally](#owtesttestexternally)
* [ow.test.toJUnitXML](#owtesttojunitxml)

----

## ow.test.assert

````javascript
ow.test.assert(aResult, checkValue, errorMessage, notShowDiff)
````

Will throw an exception if aResult is different from checkValue. The exception will contain the errorMessage and the different values (if notShowDiff = true).<br/>
(available after ow.loadTest())

----

## ow.test.getChannel

````javascript
ow.test.getChannel() : Channel
````

Gets the current channel being used for test results.

----

## ow.test.reset

````javascript
ow.test.reset()
````

Resets the internal test counters (test, pass and fail).<br/>
(available after ow.loadTest())

----

## ow.test.setMemoryProfile

````javascript
ow.test.setMemoryProfile(aBooleanSetting)
````

Turns on (off by default) the gathering of memory differences if aBooleanSetting = true.

----

## ow.test.setOutput

````javascript
ow.test.setOutput(aBooleanSetting)
````

Turns off (on by default) the output of the result of each test.

----

## ow.test.setShowStackTrace

````javascript
ow.test.setShowStackTrace(aBooleanSetting)
````

Turns on (off by default) the display of java stack trace on java exceptions if aBooleanSetting = true.

----

## ow.test.start

````javascript
ow.test.start(aKey) : String
````

Starts a timer for the provided aKey to determined the elapsed time when ow.test.stop(aKey) is invoked. Returns the aKey provided.

----

## ow.test.stop

````javascript
ow.test.stop(aKey) : Number
````

Stops an existing timer for the provided aKey to determine the elapsed time since a ow.test.start(aKey) was invoked.

----

## ow.test.test

````javascript
ow.test.test(aTest, aFunction) : Object
````

Test aFunction for a test named aTest. &nbsp;If aTest is divided with "::" the first part sill be consider to be a test suite name. Will return whatever the function returns.<br/>
(available after ow.loadTest())

----

## ow.test.testExternally

````javascript
ow.test.testExternally(aTest, aCommand, aTimeout) : Object
````

Test executing aCommand for a give aTimeout (if provided) for a test named aTest. If aTest is divided with "::" the first part will be consider to be a test suite name. Will return whatever the command returns.<br/>
(available after ow.loadTest())

----

## ow.test.toJUnitXML

````javascript
ow.test.toJUnitXML(testSuitesId, testSuitesName) : String
````

Returns a JUnit results XML using testSuitesId and testSuitesName as identifiers.

