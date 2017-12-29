# xls

* [XLS.XLS](#XLS.XLS)
* [XLS.autoSizeColumn](#XLS.autoSizeColumn)
* [XLS.close](#XLS.close)
* [XLS.getCell](#XLS.getCell)
* [XLS.getCellStyler](#XLS.getCellStyler)
* [XLS.getCellValue](#XLS.getCellValue)
* [XLS.getCellValueRaw](#XLS.getCellValueRaw)
* [XLS.getCellValues](#XLS.getCellValues)
* [XLS.getDataFormat](#XLS.getDataFormat)
* [XLS.getNewDataFormat](#XLS.getNewDataFormat)
* [XLS.getNewFont](#XLS.getNewFont)
* [XLS.getSheet](#XLS.getSheet)
* [XLS.getTable](#XLS.getTable)
* [XLS.getWorkbook](#XLS.getWorkbook)
* [XLS.setCell](#XLS.setCell)
* [XLS.setColumnWidth](#XLS.setColumnWidth)
* [XLS.setDataFormat](#XLS.setDataFormat)
* [XLS.setJSON](#XLS.setJSON)
* [XLS.setRowHeight](#XLS.setRowHeight)
* [XLS.setTable](#XLS.setTable)
* [XLS.toDate](#XLS.toDate)
* [XLS.toName](#XLS.toName)
* [XLS.toNumber](#XLS.toNumber)
* [XLS.writeFile](#XLS.writeFile)

----

## XLS.XLS

````javascript
XLS.XLS(aObject) : XLS
````

Creates a new instance. You can optionally provide a filename to load or use as a template and/or an array of bytes (aObject). Example:<br/>
<br/>
var xls = new XLS("c:/test.xlsx");<br/>
<br/>


----

## XLS.autoSizeColumn

````javascript
XLS.autoSizeColumn(aSheet, aColumn, useMergedCells)
````

Auto-sizes the given column on the given sheet. Optionally you can indicate to use merged cells on the auto-size operation. Example:<br/>
<br/>
var xls = new XLS("spreadsheet.xlsx");<br/>
var sheet = xls.getSheet("Sheet4");<br/>
\ &nbsp;xls.autoSizeColumn(sheet, "B");<br/>
xls.writeFile("spreadsheet.xlsx");<br/>
<br/>


----

## XLS.close

````javascript
XLS.close()
````

Closes the current workbook.

----

## XLS.getCell

````javascript
XLS.getCell(aSheet, aColumn, aRow, evaluateFormulas) : Object
````

Returns the value, on a given sheet (aSheet), located on the given column and row. Optionally the evaluated formula can be provided also. Example:<br/>
<br/>
var xls = new XLS("spreadsheet.xlsx");<br/>
var sheet = xls.getSheet("Sheet4");<br/>
<br/>
print(xls.getCell(sheet, "B", 3, true));<br/>
// {<br/>
// &nbsp; &nbsp;"type": "FORMULA",<br/>
// &nbsp; &nbsp;"formula": "=B1+B2",<br/>
// &nbsp; &nbsp;"val": 34<br/>
// }<br/>
<br/>


----

## XLS.getCellStyler

````javascript
XLS.getCellStyler() : Object
````

Returns the current workbook CellStyle Java object to use to build cell styles.

----

## XLS.getCellValue

````javascript
XLS.getCellValue(aSheet, aColumn, aRow, evaluateFormulas) : Object
````

Returns the raw value from a given sheet (aSheet) on the given column and row. Optionally the evaluated formula can be provided also. Example:<br/>
<br/>
var xls = new XLS("spreadsheet.xlsx");<br/>
var sheet = xls.getSheet("Sheet4");<br/>
<br/>
print(xls.getCellValue(sheet, "B", 3, true));<br/>
// 34<br/>
<br/>


----

## XLS.getCellValueRaw

````javascript
XLS.getCellValueRaw(aXSSFCellObject, isFormulaEvaluated, shouldEvaluateFormula) : Object
````

Provides a low level conversion of the value of a cell given the corresponding XSSFCell Java object. Optionally you can provide the indication if the formula has been evaluated or not and if it should be re-evaluated.

----

## XLS.getCellValues

````javascript
XLS.getCellValues(aSheet, shouldEvaluateFormulas, startOnX, startOnY) : Object
````

Returns a map indexed by row and column with all the values and types on the current memory excel representation. &nbsp;Example:<br/>
<br/>
var excel = xls.getCellValues(sheet, true);<br/>
\ &nbsp;print(beautifier(excel[2]["C"]));<br/>
// { "type": "STRING", "val": "Example value" }<br/>
<br/>


----

## XLS.getDataFormat

````javascript
XLS.getDataFormat() : String
````

Gets the format conversion currently being use.

----

## XLS.getNewDataFormat

````javascript
XLS.getNewDataFormat() : Object
````

Returns a new Java Data Format object to be used with CellStyle

----

## XLS.getNewFont

````javascript
XLS.getNewFont() : Object
````

Returns a new Java Font object to be used with CellStyle.

----

## XLS.getSheet

````javascript
XLS.getSheet(aSheetRef) : Object
````

Returns the Apache Java POI Sheet object to be used together with other plugin functions whenever an operation &nbsp;should be performed on this specific sheet (aSheetRef as a name or number). If the sheet doesn't exist it will try to create it. Example:<br/>
<br/>
var xls = new XLS();<br/>
var sheet = xls.getSheet("Sheet4");<br/>
<br/>


----

## XLS.getTable

````javascript
XLS.getTable(aSheet, shoudEvaluateFormulas, startOnColumn, startOnRow) : Object
````

Tries to retrieve JSON array representation of a table from the provided sheet starting on the provided column and row. Optionally existing formulas values can be evaluated so the result will be the value included in the returned JSON array. Example:<br/>
<br/>
// &nbsp; &nbsp; &nbsp; &nbsp;A &nbsp; &nbsp; &nbsp; &nbsp;B &nbsp; &nbsp; &nbsp; &nbsp; C <br/>
// 1 &nbsp; FieldA &nbsp; &nbsp;FieldB &nbsp; &nbsp;FieldC &nbsp; <br/>
// 2 &nbsp; &nbsp; 123 &nbsp; &nbsp; &nbsp; ON &nbsp; &nbsp; &nbsp; =A2+1 &nbsp;<br/>
// 3 &nbsp; &nbsp; 120 &nbsp; &nbsp; &nbsp; OFF &nbsp; &nbsp; &nbsp;=A3+1 <br/>
<br/>
var tab = xls.getTable(sheet, true, "A", 1);<br/>
print(beautifier(tab));<br/>
<br/>
// {<br/>
// &nbsp; &nbsp;"table": [<br/>
// &nbsp; &nbsp; &nbsp; { "FieldA": 123, "FieldB": "ON", "FieldC": 124 },<br/>
// &nbsp; &nbsp; &nbsp; { "FieldA": 120, "FieldB": "OFF", "FieldC": 121 }<br/>
// &nbsp; &nbsp;]<br/>
// } <br/>


----

## XLS.getWorkbook

````javascript
XLS.getWorkbook() : Workbook
````

Returns the Apache Java POI Workbook object used internally.

----

## XLS.setCell

````javascript
XLS.setCell(aSheet, aColumn, aRow, aValue, aStyle)
````

Sets a cell with the provided value given a sheet, column and row. Optionally a CellStyle Java object can be provided. Example: <br/>
<br/>
xls.setCell(sheet, "B", 5, "An example");<br/>
<br/>


----

## XLS.setColumnWidth

````javascript
XLS.setColumnWidth(aSheet, aColumn, aWidth)
````

Sets the column width of a column of the provided sheet.

----

## XLS.setDataFormat

````javascript
XLS.setDataFormat(aNewDataFormat)
````

Sets the format conversion for date values (e.g. yyyy-m-d h:mm:ss).

----

## XLS.setJSON

````javascript
XLS.setJSON(aSheet, aColumn, aRow, aMap, shouldFormatCells, aStyle) : Number
````

Provides a representation of a JSON map starting on the column and row of the provided sheet. Optionally it can perform minimal cell formatting by merging cells and correcting vertical alignment. A cell style to apply to every cell can also optionally be provided. Example:<br/>
<br/>
var a = af.exec("DM.GetAllEntities");<br/>
<br/>
xls.setJSON(sheet, "B", 2, a, true);<br/>
<br/>


----

## XLS.setRowHeight

````javascript
XLS.setRowHeight(aSheet, aRow, aHeight)
````

Sets the row height for a row of the provided sheet.

----

## XLS.setTable

````javascript
XLS.setTable(aSheet, aColumn, aRow, anArray, keyStyler, lineStyler)
````

Provides a tabular representation of a JSON array starting on the column and row of the provided sheet. Optionally you can provide a cell style for the headings (keyStyler) and lines (lineStyler). Example: <br/>
<br/>
var arr = [<br/>
 { "FIELD A": 1, "FIELD B": 2, "FIELD C": "OFF" },<br/>
 { "FIELD A": 2, "FIELD B": 2, "FIELD C": "ON" }<br/>
];<br/>
<br/>
xls.setTable(sheet, "B", 2, arr);<br/>
<br/>


----

## XLS.toDate

````javascript
XLS.toDate(aDateValue) : String
````

Converts a excel date value into a string given the data format (see getDataFormat())

----

## XLS.toName

````javascript
XLS.toName(aNumber) : String
````

Converts a column number into the corresponding column letter combination. Example:<br/>
<br/>
var xls = new XLS();<br/>
xls.toName(32); // AF<br/>
<br/>


----

## XLS.toNumber

````javascript
XLS.toNumber(aName) : Number
````

Converts a column letter combination into the corresponding column number. Example:<br/>
<br/>
var xls = new XLS();<br/>
xls.toNumber("AF"); // 32<br/>
<br/>


----

## XLS.writeFile

````javascript
XLS.writeFile(aFilename)
````

Writes the memory excel instance into a file. Example:<br/>
<br/>
xls.writeFile("spreadsheet.xlsx");<br/>
<br/>


