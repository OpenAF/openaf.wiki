* [Ignite.Ignite](#igniteignite)
* [Ignite.getConfiguration](#ignitegetconfiguration)
* [Ignite.getIgnite](#ignitegetignite)
* [Ignite.start](#ignitestart)
* [Ignite.stop](#ignitestop)
* [Ignite.stopAll](#ignitestopall)

----

## Ignite.Ignite

````javascript
Ignite.Ignite(shouldLog)
````

Setups an Apache Ignite node with no logging (unless shouldLog = true)

----

## Ignite.getConfiguration

````javascript
Ignite.getConfiguration() : IgniteConfiguration
````

Retrieves the current Apache Ignite configuration.

----

## Ignite.getIgnite

````javascript
Ignite.getIgnite() : Ignite
````

Retrieves the Apache Ignite object.

----

## Ignite.start

````javascript
Ignite.start(aName, secretKey, isClient)
````

Starts an Ignite grid. Optionally you can provide the grid aName, a secret key and determine if it's a client.

----

## Ignite.stop

````javascript
Ignite.stop(aName, cancel)
````

Stops the current Ignite grid. Optionally providing the grid name and cancel = true to cancel all current jobs.

----

## Ignite.stopAll

````javascript
Ignite.stopAll(cancel)
````

Stops all accessible Ignite grids. Optionally with cancel = true to cancel all current jobs.

