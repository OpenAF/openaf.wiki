# csv

* [CSV.CSV](#CSV.CSV)
* [CSV.clear](#CSV.clear)
* [CSV.csv](#CSV.csv)
* [CSV.fromCSV](#CSV.fromCSV)
* [CSV.readFile](#CSV.readFile)
* [CSV.setSeparator](#CSV.setSeparator)
* [CSV.setStringDelimiter](#CSV.setStringDelimiter)
* [CSV.toCsv](#CSV.toCsv)
* [CSV.w](#CSV.w)
* [CSV.writeFile](#CSV.writeFile)

----

## CSV.CSV

````javascript
CSV.CSV(aCsvString)
````

Creates a new instance of the CSV object. Optionally you can provide a string that contains a CSV.

----

## CSV.clear

````javascript
CSV.clear()
````

Clears all internal structures. This will clear all data stored previously in this instance.

----

## CSV.csv

````javascript
CSV.csv() : Array
````

Returns a javascript array of maps with the current internal CSV representation.

----

## CSV.fromCSV

````javascript
CSV.fromCSV(aCSVString)
````

Tries to convert aCSVString into an internal csv format.

----

## CSV.readFile

````javascript
CSV.readFile(aFilename) : Number
````

Tries to read aFilename into the internal CSV representation. If successful the number of read lines will be returned. Otherwise an exception will be raised.

----

## CSV.setSeparator

````javascript
CSV.setSeparator(aSeparator)
````

Sets the default separator to use when building a CSV output (default is ;)

----

## CSV.setStringDelimiter

````javascript
CSV.setStringDelimiter(aDelimiter)
````

Sets the default string delimited to use when building a CSV output (default is ")

----

## CSV.toCsv

````javascript
CSV.toCsv(anArrayOfMaps, anArrayOfKeys)
````

Tries to convert a javascript anArrayOfMaps into an internal csv format. The array should be composed of maps whose elements must have the same keys (example: [ { "F1": 1, "F2": abc}, { "F1": 2, "F2": xyz } ]). Optionally anArrayOfKeys can be provided to restrict the keys used and to force their order.

----

## CSV.w

````javascript
CSV.w() : String
````

Returns the current CSV internal representation in the form of a string.

----

## CSV.writeFile

````javascript
CSV.writeFile(aFilename) : Number
````

Tries to write the internal CSV representation into aFilename. If successful it will return the number of lines written, otherwise an exception will be raised.

