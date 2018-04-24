* [ow.format.addNumberSeparator](#owformataddnumberseparator)
* [ow.format.cron.isCronMatch](#owformatcroniscronmatch)
* [ow.format.cron.nextScheduled](#owformatcronnextscheduled)
* [ow.format.cron.parse](#owformatcronparse)
* [ow.format.cron.prevScheduled](#owformatcronprevscheduled)
* [ow.format.cron.sleepUntilNext](#owformatcronsleepuntilnext)
* [ow.format.cron.timeUntilNext](#owformatcrontimeuntilnext)
* [ow.format.dateDiff.inDays](#owformatdatediffindays)
* [ow.format.dateDiff.inHours](#owformatdatediffinhours)
* [ow.format.dateDiff.inMinutes](#owformatdatediffinminutes)
* [ow.format.dateDiff.inMonths](#owformatdatediffinmonths)
* [ow.format.dateDiff.inSeconds](#owformatdatediffinseconds)
* [ow.format.dateDiff.inWeeks](#owformatdatediffinweeks)
* [ow.format.dateDiff.inYears](#owformatdatediffinyears)
* [ow.format.elapsedTime](#owformatelapsedtime)
* [ow.format.elapsedTime4ms](#owformatelapsedtime4ms)
* [ow.format.escapeHTML](#owformatescapehtml)
* [ow.format.escapeString](#owformatescapestring)
* [ow.format.fromBinary](#owformatfrombinary)
* [ow.format.fromByte](#owformatfrombyte)
* [ow.format.fromDate](#owformatfromdate)
* [ow.format.fromHex](#owformatfromhex)
* [ow.format.fromOctal](#owformatfromoctal)
* [ow.format.fromUnixDate](#owformatfromunixdate)
* [ow.format.fromWedoDate](#owformatfromwedodate)
* [ow.format.fromWedoDateToDate](#owformatfromwedodatetodate)
* [ow.format.getActualTime](#owformatgetactualtime)
* [ow.format.getPublicIP](#owformatgetpublicip)
* [ow.format.isWedoDate](#owformatiswedodate)
* [ow.format.round](#owformatround)
* [ow.format.string.bestPrefix](#owformatstringbestprefix)
* [ow.format.string.closest](#owformatstringclosest)
* [ow.format.string.distance](#owformatstringdistance)
* [ow.format.string.leftPad](#owformatstringleftpad)
* [ow.format.string.lsHash](#owformatstringlshash)
* [ow.format.string.lsHashDiff](#owformatstringlshashdiff)
* [ow.format.string.progress](#owformatstringprogress)
* [ow.format.string.rightPad](#owformatstringrightpad)
* [ow.format.string.separatorsToUnix](#owformatstringseparatorstounix)
* [ow.format.string.separatorsToWindows](#owformatstringseparatorstowindows)
* [ow.format.string.wordWrap](#owformatstringwordwrap)
* [ow.format.testPort](#owformattestport)
* [ow.format.testPublicPort](#owformattestpublicport)
* [ow.format.timeago](#owformattimeago)
* [ow.format.toAbbreviation](#owformattoabbreviation)
* [ow.format.toBinary](#owformattobinary)
* [ow.format.toBytesAbbreviation](#owformattobytesabbreviation)
* [ow.format.toDate](#owformattodate)
* [ow.format.toHex](#owformattohex)
* [ow.format.toOctal](#owformattooctal)
* [ow.format.toUnixDate](#owformattounixdate)
* [ow.format.toWedoDate](#owformattowedodate)
* [ow.format.transposeArrayLines](#owformattransposearraylines)
* [ow.format.xls.autoFilter](#owformatxlsautofilter)
* [ow.format.xls.getStyle](#owformatxlsgetstyle)

----

## ow.format.addNumberSeparator

````javascript
ow.format.addNumberSeparator(aNumber, aSeparator) : String
````

Returns a formatted number with decimal separators (default is comma but you can provide a custom aSeparator).<br/>
(available after ow.loadFormat())

----

## ow.format.cron.isCronMatch

````javascript
ow.format.cron.isCronMatch(aDate, aCronExpression) : boolean
````

Returns trues if the provided aDate is a match for the provided aCronExpression. Otherwise returns false.

----

## ow.format.cron.nextScheduled

````javascript
ow.format.cron.nextScheduled(expr, count, start, end) : Date
````

Given a cron expr returns the next Date object when it will occur. If count > 1 it will provide an array of Dates with the next n Dates. If start and end Date are defined they will limit the range on which to provide dates.

----

## ow.format.cron.parse

````javascript
ow.format.cron.parse(aCronExpression) : Map
````

Parses aCronExpression and produces a Map with a schedules array and a exceptions array (if any error is found). Each schedules array item map has a key with all the number possibilities for the given aCronExpression provided:<br/>
<br/>
s - seconds (0-59)<br/>
m - minutes (0-59)<br/>
h - hours (0-23)<br/>
D - month day (1-31)<br/>
M - month (1-12)<br/>
d - week day (1-7)<br/>
<br/>
Example:<br/>
<br/>
ow.format.cron.parse("0 5 * * *"); // 5am<br/>
<br/>


----

## ow.format.cron.prevScheduled

````javascript
ow.format.cron.prevScheduled(expr, count, start, end) : Date
````

Given a cron expr returns the previous Date object when it will occur. If count > 1 it will provide an array of Dates with the previous n Dates. If start and end Date are defined they will limit the range on which to provide dates.

----

## ow.format.cron.sleepUntilNext

````javascript
ow.format.cron.sleepUntilNext(expr)
````

Sleeps until the cron expr is expected to be true.

----

## ow.format.cron.timeUntilNext

````javascript
ow.format.cron.timeUntilNext(expr) : Number
````

Returns a number of ms until the cron expr is expected to be true.

----

## ow.format.dateDiff.inDays

````javascript
ow.format.dateDiff.inDays(dateBefore, dateAfter, shouldRound) : Number
````

Difference between dateAfter and dateBefore in days. If shouldRound = true will round from the previous time unit.

----

## ow.format.dateDiff.inHours

````javascript
ow.format.dateDiff.inHours(dateBefore, dateAfter, shouldRound) : Number
````

Difference between dateAfter and dateBefore in hours. &nbsp;If shouldRound = true will round from the previous time unit.

----

## ow.format.dateDiff.inMinutes

````javascript
ow.format.dateDiff.inMinutes(dateBefore, dateAfter, shouldRound) : Number
````

Difference between dateAfter and dateBefore in minutes. If shouldRound = true will round from the previous time unit.

----

## ow.format.dateDiff.inMonths

````javascript
ow.format.dateDiff.inMonths(dateBefore, dateAfter) : Number
````

Difference between dateAfter and dateBefore in months.

----

## ow.format.dateDiff.inSeconds

````javascript
ow.format.dateDiff.inSeconds(dateBefore, dateAfter, shouldRound) : Number
````

Difference between dateAfter and dateBefore in seconds. If shouldRound = true will round from the previous time unit.

----

## ow.format.dateDiff.inWeeks

````javascript
ow.format.dateDiff.inWeeks(dateBefore, dateAfter, shouldRound) : Number
````

Difference between dateAfter and dateBefore in weeks. If shouldRound = true will round from the previous time unit.

----

## ow.format.dateDiff.inYears

````javascript
ow.format.dateDiff.inYears(dateBefore, dateAfter) : Number
````

Difference between dateAfter and dateBefore in years.

----

## ow.format.elapsedTime

````javascript
ow.format.elapsedTime(aStartTime, aEndTime, aFormat) : String
````

Shortcut for ow.format.elapsedTime4ms calculating the absolute difference, in ms, between aStartTime and aEndTime.

----

## ow.format.elapsedTime4ms

````javascript
ow.format.elapsedTime4ms(aMs, aFormat) : String
````

Given aMs (milleseconds) will convert into a string with the corresponding human-readable time and date components up to years. This is usually helpful when comparing dates (see also ow.format.elapsedTime). You can control the output format by adding options to aFormat:<br/>
<br/>
Example:<br/>
<br/>
aFormat = {<br/>
 &nbsp; full : false, // when true outputs everything even if it's 0 value<br/>
 &nbsp; abrev: false, // when true outputs smaller "1h2m3s" instead of "1 hour, 2 minutes and 3 seconds"<br/>
 &nbsp; pad &nbsp;: false, // when true pads values with 0 on the left<br/>
 &nbsp; colon: false, // when true outputs just values separated by ":"<br/>
 &nbsp; sep &nbsp;: ", ", &nbsp;// customizes the values separator, defaults to ", " or "" (in case of abrev = true)<br/>
 &nbsp; maxLeft : 7, &nbsp;// the maximum number of time units to show counting from the left<br/>
 &nbsp; maxRight: 7 &nbsp; // the maximum number of time units to show counting from the right<br/>
}

----

## ow.format.escapeHTML

````javascript
ow.format.escapeHTML(aString) : String
````

Will escape, and return, aString for HTML/XML special characters.<br/>
(available after ow.loadFormat())

----

## ow.format.escapeString

````javascript
ow.format.escapeString(aString, aExceptString) : String
````

Will escape, and return, aString for RegExp special characters with the exception of any characters in aExceptString.<br/>
(available after ow.loadFormat())

----

## ow.format.fromBinary

````javascript
ow.format.fromBinary(aString) : Number
````

Converts a provided binary aString into the decimal number.

----

## ow.format.fromByte

````javascript
ow.format.fromByte(aByte) : Number
````

Converts a byte info a decimal number.

----

## ow.format.fromDate

````javascript
ow.format.fromDate(aDate, aFormat, aTimeZone) : String
````

Will convert a javascript aDate into a String representation given aFormat:<br/>
<br/>
 &nbsp;G - Era descriptor (AD)<br/>
 &nbsp;y - Year (1996; 96)<br/>
 &nbsp;Y - Week year (2009; 09)<br/>
 &nbsp;M - Month in year (July; Jul; 07)<br/>
 &nbsp;w - Week in year (27)<br/>
 &nbsp;W - Week in month (2)<br/>
 &nbsp;D - Day in year (189)<br/>
 &nbsp;d - Day in month (10)<br/>
 &nbsp;F - Day of week in month (2)<br/>
 &nbsp;E - Day name in week (Tuesday; Tue)<br/>
 &nbsp;u - Day number of week (1 = Monday, ..., 7 = Sunday) (1)<br/>
 &nbsp;a - Am/pm number (PM)<br/>
 &nbsp;H - Hour in day (0-23)<br/>
 &nbsp;k - Hour in day (1-24)<br/>
 &nbsp;K - Hour in am/pm (0-11)<br/>
 &nbsp;h - Hour in am/pm (1-12)<br/>
 &nbsp;m - Minute in hour (30)<br/>
 &nbsp;s - Second in minute (55)<br/>
 &nbsp;S - Millisecond (978)<br/>
 &nbsp;z - Time zone (Pacific Standard Time; PST; GMT-08:00)<br/>
 &nbsp;Z - Time zone (-0800)<br/>
 &nbsp;X - Time zone (-08; -0800; -08:00)<br/>
<br/>
Optionally you can also provide aTimeZone (like 'America/New_York', 'Europe/London', 'UTC', ...)<br/>
<br/>
(available after ow.loadFormat())

----

## ow.format.fromHex

````javascript
ow.format.fromHex(aString) : Number
````

Converts a provided hexadecimal aString into the decimal number.

----

## ow.format.fromOctal

````javascript
ow.format.fromOctal(aString) : Number
````

Converts a provided octal aString into the decimal number.

----

## ow.format.fromUnixDate

````javascript
ow.format.fromUnixDate(aUnixDate) : Date
````

Converts aUnixDate timestamp into a javascript Date.

----

## ow.format.fromWedoDate

````javascript
ow.format.fromWedoDate(aWedoDate, aFormat) : String
````

Shortcut for ow.format.fromDate but using a wedo date. See ow.format.fromDate for more help. &nbsp;<br/>
(available after ow.loadFormat())

----

## ow.format.fromWedoDateToDate

````javascript
ow.format.fromWedoDateToDate(aWedoDate) : Date
````

Returns a date object from a wedo date. (available after ow.loadFormat())

----

## ow.format.getActualTime

````javascript
ow.format.getActualTime(useAlternative) : Date
````

Retrieves the current actual time from NIST (through https). The current actual time will be returned in a Date. If useAlternative = true it will use now.httpbin.org (through http)

----

## ow.format.getPublicIP

````javascript
ow.format.getPublicIP() : Map
````

Uses the functionality provided by http://ifconfig.co to return a map with the apparent current public ip address, public hostname and a guess of country and city. Please be aware of the request limits of the service (around 1 request per minute).

----

## ow.format.isWedoDate

````javascript
ow.format.isWedoDate(aWedoDate) : boolean
````

Determines if the aWedoDate object is a wedo date type (returns true if yes, false otherwise). &nbsp;<br/>
(available after ow.loadFormat())

----

## ow.format.round

````javascript
ow.format.round(aNumber, aDigits) : String
````

Will return aNumber rounded to 0 decimal digits or aDigits decimal digits.<br/>
(available after ow.loadFormat())

----

## ow.format.string.bestPrefix

````javascript
ow.format.string.bestPrefix(aString, anArrayOfStrings) : aString
````

Given anArrayOfStrings will try to find the best prefix string on that array for the provided aString. See ow.format.string.closest if you don't want to be based on the prefix.<br/>
Example:<br/>
var anArrayOfStrings = [ "/user", "/use", "/username", "/u" ];<br/>
ow.format.string.bestPrefix("/user/1", anArrayOfStrings); // Returns /user<br/>
ow.format.string.bestPrefix("/u1", anArrayOfStrings); // Returns /u<br/>
ow.format.string.bestPrefix("/userna", anArrayOfStrings); // Returns /user<br/>
<br/>


----

## ow.format.string.closest

````javascript
ow.format.string.closest(aString, anArrayOfStrings, aThreshold) : aString
````

Given anArrayOfStrings will try to find the closest string on that array for the provided aString. If aThreshold is not provided a default value of 3 will be used. See ow.format.string.bestPrefix if you want to be based on the prefix.<br/>
Example:<br/>
var anArrayOfStrings = [ "/user", "/use", "/username", "/u" ];<br/>
ow.format.string.closest("/user/1", anArrayOfStrings); // Returns /user<br/>
ow.format.string.closest("/u1", anArrayOfStrings); // Returns /u<br/>
ow.format.string.closest("/userna", anArrayOfStrings); // Returns /user<br/>
ow.format.string.closest("/usernam", anArrayOfStrings); // Returns /username<br/>
<br/>


----

## ow.format.string.distance

````javascript
ow.format.string.distance(aStringA, aStringB, maxOffset) : Number
````

Calculates the distance between aStringA and aStringB into the number of inserts, deletions and updates needed. If the maxOffset is not provided a value of 5 maximum characters difference will be &nbsp;used. (Currently based on Sift4)

----

## ow.format.string.leftPad

````javascript
ow.format.string.leftPad(aString, length, padExpression) : String
````

Using a padExpression will left pad aString for the given length.

----

## ow.format.string.lsHash

````javascript
ow.format.string.lsHash(aStringA, aStringB, dontCareDiffSize) : String
````

Generates a locality sensitive hash for aStringA. If aStringB is provided it will compute the &nbsp;hash difference between aStringA and aStringB returning a number (if 0 means the strings are almost identical; if 200 or higher means the strings are very different). Optionally you can indicate that the difference should care about differences in size dontCareDiffSize = true. This is based on https://github.com/trendmicro/tlsh/blob/master/js_ext.<br/>
<br/>
Note: A aStringA and aStringB should be, at least, 512 characters long and have enough randomness to &nbsp;generate a proper hash.

----

## ow.format.string.lsHashDiff

````javascript
ow.format.string.lsHashDiff(aHashA, aHashB, dontCareDiffSize) : String
````

From a previously created, with ow.format.string.lsHash, aHashA and aHashB will calculate &nbsp;the difference between them returning a number (if 0 means the strings are almost identical; if 200 or higher means the strings are very different). Optionally you can indicate that the difference should care about differences in size dontCareDiffSize = true. This is based on https://github.com/trendmicro/tlsh/blob/master/js_ext.

----

## ow.format.string.progress

````javascript
ow.format.string.progress(aNumericValue, aMax, aMin, aSize, aIndicator, aSpace) : String
````

Outputs an in-line progress bar given aNumericValue, aMax value, aMin value, the aSize of the bar and the aIndicator to use. If not provided, aMax defaults to aValue, aMin defaults to 0, aSize defaults to 5, aIndicator defaults to "#" &nbsp;and aSpace defaults to " ". Example:<br/>
<br/>
loadLodash(); ow.loadFormat();<br/>
var arr = [-30, -25, -10, 0, 3, 5], max = _.max(arr), min = _.min(arr);<br/>
for(let i in arr) {<br/>
 &nbsp; print(ow.format.string.progress(arr[i], max, min, 5, '-'));<br/>
}<br/>
<br/>


----

## ow.format.string.rightPad

````javascript
ow.format.string.rightPad(aString, length, padExpression) : String
````

Using a padExpression will right pad aString for the given length.

----

## ow.format.string.separatorsToUnix

````javascript
ow.format.string.separatorsToUnix(aFilenamePath) : String
````

Tries to convert the provided aFilenamePath into a path with unix folder separators.

----

## ow.format.string.separatorsToWindows

````javascript
ow.format.string.separatorsToWindows(aFilenamePath) : String
````

Tries to convert the provided aFilenamePath into a path with windows folder separators.

----

## ow.format.string.wordWrap

````javascript
ow.format.string.wordWrap(aString, maxWidth, newLineSeparator) : String
````

Given aString word wraps the text on it given the maxWidth length per line. Optionally you can provide a newLineSeparator otherwise '\n' will be used. (available after ow.loadFormat())

----

## ow.format.testPort

````javascript
ow.format.testPort(aAddress, aPort, aCustomTimeout) : boolean
````

Tries to connect to aPort (e.g. 1234) on aAddress (e.g. 1.2.3.4). If the connection is successfull it will disconnect and return true, otherwise it will return false. If aCustomTimeout (in ms) is defined, it will use that value as the timeout instead of the 1,5 seconds by default.

----

## ow.format.testPublicPort

````javascript
ow.format.testPublicPort(aPort) : Map
````

Uses the functionality provided by http://ifconfig.co to return a map with the result of testing if aPort is within public &nbsp;reach from your apparent current public ip address. Please be aware of the request limits of the service (around 1 request per minute).

----

## ow.format.timeago

````javascript
ow.format.timeago(aDate) : String
````

Will output how much time ago aDate is (e.g. 2 years ago, 30 minutes ago, etc...).<br/>
(available after ow.loadFormat())

----

## ow.format.toAbbreviation

````javascript
ow.format.toAbbreviation(aNumber, aDigits) : String
````

Returns a number abbreviation to "k", "m", "b", "t". Will round number to 2 decimals if aDigits doesn't provide a different decimal digits to round to.<br/>
(available after ow.loadFormat())

----

## ow.format.toBinary

````javascript
ow.format.toBinary(aNumber, aLength) : String
````

Converts a provided aNumber to the binary representation. Optionally you can provide a length for 0 left pad.

----

## ow.format.toBytesAbbreviation

````javascript
ow.format.toBytesAbbreviation(aNumber, aDigits) : String
````

Returns a number abbreviation to "bytes", "KB", "MB", "GB", "TB", etc. Will round number to 3 significant digits if aDigits doesn't provide a different number of precision digits to convert to.<br/>
(available after ow.loadFormat())

----

## ow.format.toDate

````javascript
ow.format.toDate(aStringDate, aFormat) : Date
````

Will convert aStringDate into a javascript Date given aFormat:<br/>
<br/>
 &nbsp;G - Era descriptor (AD)<br/>
 &nbsp;y - Year (1996; 96)<br/>
 &nbsp;Y - Week year (2009; 09)<br/>
 &nbsp;M - Month in year (July; Jul; 07)<br/>
 &nbsp;w - Week in year (27)<br/>
 &nbsp;W - Week in month (2)<br/>
 &nbsp;D - Day in year (189)<br/>
 &nbsp;d - Day in month (10)<br/>
 &nbsp;F - Day of week in month (2)<br/>
 &nbsp;E - Day name in week (Tuesday; Tue)<br/>
 &nbsp;u - Day number of week (1 = Monday, ..., 7 = Sunday) (1)<br/>
 &nbsp;a - Am/pm number (PM)<br/>
 &nbsp;H - Hour in day (0-23)<br/>
 &nbsp;k - Hour in day (1-24)<br/>
 &nbsp;K - Hour in am/pm (0-11)<br/>
 &nbsp;h - Hour in am/pm (1-12)<br/>
 &nbsp;m - Minute in hour (30)<br/>
 &nbsp;s - Second in minute (55)<br/>
 &nbsp;S - Millisecond (978)<br/>
 &nbsp;z - Time zone (Pacific Standard Time; PST; GMT-08:00)<br/>
 &nbsp;Z - Time zone (-0800)<br/>
 &nbsp;X - Time zone (-08; -0800; -08:00)<br/>
<br/>
(available after ow.loadFormat())

----

## ow.format.toHex

````javascript
ow.format.toHex(aNumber, aLength) : String
````

Converts a provided aNumber to the hexadecimal representation. Optionally you can provide a length for 0 left pad.

----

## ow.format.toOctal

````javascript
ow.format.toOctal(aNumber, aLength) : String
````

Converts a provided aNumber to the octal representation. Optionally you can provide a length for 0 left pad.

----

## ow.format.toUnixDate

````javascript
ow.format.toUnixDate(aDate) : Number
````

Returns a unix timestamp from the provided javascript aDate.

----

## ow.format.toWedoDate

````javascript
ow.format.toWedoDate(aStringDate, aFormat) : Map
````

Shortcut for using ow.format.toDate but converting the output into a wedo date. &nbsp;<br/>
(available after ow.loadFormat())

----

## ow.format.transposeArrayLines

````javascript
ow.format.transposeArrayLines(anLineArray) : Array
````

Given anLineArray transposes into a new array of lines.

----

## ow.format.xls.autoFilter

````javascript
ow.format.xls.autoFilter(aXLSSheet, aRange)
````

Applies a auto filter on the provided aXLSSheet object (from XLS.getSheet) to aRange.<br/>
<br/>
Example:<br/>
<br/>
 &nbsp; ow.format.xls.autoFilter(sheet, "A1:D1");<br/>
<br/>


----

## ow.format.xls.getStyle

````javascript
ow.format.xls.getStyle(aXLS, aStyleMap)
````

Creates a cell styler object, for the aXLS object (XLS plugin object instance), given the provided aStyleMap. The aStyleMap can have the following keys to define a style:<br/>
<br/>
 &nbsp;- bold (boolean)<br/>
 &nbsp;- italic (boolean)<br/>
 &nbsp;- underline (boolean)<br/>
 &nbsp;- strikeout (boolean)<br/>
 &nbsp;- fontPoints (number)<br/>
 &nbsp;- fontName (string)<br/>
 &nbsp;- fontColor (string)<br/>
 &nbsp;- wrapText (boolean)<br/>
 &nbsp;- shrinkToFit (boolean)<br/>
 &nbsp;- backgroundColor (string)<br/>
 &nbsp;- foregroundColor (string)<br/>
 &nbsp;- borderBottom (string)<br/>
 &nbsp;- borderLeft (string)<br/>
 &nbsp;- borderRight (string)<br/>
 &nbsp;- borderTop (string)<br/>
 &nbsp;- borderBottom (string)<br/>
 &nbsp;- borderLeftColor (string)<br/>
 &nbsp;- borderRightColor (string)<br/>
 &nbsp;- borderTopColor (string)<br/>
 &nbsp;- borderBottomColor (string)<br/>
 &nbsp;- rotation (number)<br/>
 &nbsp;- indention (number)<br/>
 &nbsp;- valign ("top", "bottom", "center", "justify")<br/>
 &nbsp;- align ("center", "centerSelection", "fill", "general", "justify", "left", "right")<br/>
<br/>
Color names:\ &nbsp;<br/>
aqua,auto,black,blue,blue_grey,bright_green,brown,coral,cornflower_blue,dark_blue,dark_green,dark_red,dark_teal, dark_yellow,gold,green,grey25,grey40,grey50,grey80,indigo,lavender,lemon_chiffon,light_blue,light_cornflower_blue, light_green,light_orange,light_turquoise,light_yellow,lime,maroon,olive_green,orange,orchid,pale_blue,pink,plum, red,rose,royal_blue,sea_green,sky_blue,tan,teal,turquoise,violet,white,yellow<br/>
<br/>
Border names:<br/>
<br/>
dash_dot,dash_dot_dot,dashed,dotted,double,hair,medium,medium_dash_dot,medium_dash_dot_dot,medium_dashed,none, slanted_dash_dot,thick,thin<br/>
<br/>


