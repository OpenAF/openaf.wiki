# console

* [Console.console](#Console.console)
* [Console.getConsoleReader](#Console.getConsoleReader)
* [Console.readChar](#Console.readChar)
* [Console.readCharB](#Console.readCharB)
* [Console.readCharNB](#Console.readCharNB)
* [Console.readLine](#Console.readLine)
* [Console.readLinePrompt](#Console.readLinePrompt)

----

## Console.console

````javascript
Console.console()
````

Creates a new instance of the object Console.

----

## Console.getConsoleReader

````javascript
Console.getConsoleReader() : ConsoleReader
````

Returns the internal ConsoleReader java object.

----

## Console.readChar

````javascript
Console.readChar(allowed) : char
````

Read a character from the console. If allowed is provided only the characters on the string allowed will be considered.

----

## Console.readCharB

````javascript
Console.readCharB() : int
````

Low level character read from console with waiting. Will return -1 - EOF or -2 - No character available or the available character

----

## Console.readCharNB

````javascript
Console.readCharNB() : number
````

Low level character read from the console with no waiting. Will return -1 for EOF or -2 for No character available or the available character

----

## Console.readLine

````javascript
Console.readLine(aMaskchar) : String
````

Read a line from the console. Will provide a mask for introduction of passwords if aMaskchar is provided. Returns the line read. NOTE: Use Console.readLinePrompt if you are using a prompt.

----

## Console.readLinePrompt

````javascript
Console.readLinePrompt(aPrompt, aMaskchar) : String
````

Read a line from the console providing aPrompt. Will provide a mask for introduction of passwords if aMaskchar is provided. Returns the line read. NOTE: Use this method instead of Console.readLine if you are using a prompt

