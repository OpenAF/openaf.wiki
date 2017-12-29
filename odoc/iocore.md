# IO

* [io.convertFileToEncoding](#io.convertFileToEncoding)
* [io.cp](#io.cp)
* [io.fileExists](#io.fileExists)
* [io.fileInfo](#io.fileInfo)
* [io.getDefaultEncoding](#io.getDefaultEncoding)
* [io.getFileEncoding](#io.getFileEncoding)
* [io.gunzip](#io.gunzip)
* [io.gzip](#io.gzip)
* [io.listFilenames](#io.listFilenames)
* [io.listFiles](#io.listFiles)
* [io.mkdir](#io.mkdir)
* [io.mv](#io.mv)
* [io.randomAccessFile](#io.randomAccessFile)
* [io.readFile](#io.readFile)
* [io.readFileAsArray](#io.readFileAsArray)
* [io.readFileBytes](#io.readFileBytes)
* [io.readFileGzipStream](#io.readFileGzipStream)
* [io.readFileStream](#io.readFileStream)
* [io.readFileString](#io.readFileString)
* [io.readFileXML](#io.readFileXML)
* [io.rename](#io.rename)
* [io.rm](#io.rm)
* [io.writeFile](#io.writeFile)
* [io.writeFileAsArray](#io.writeFileAsArray)
* [io.writeFileBytes](#io.writeFileBytes)
* [io.writeFileGzipStream](#io.writeFileGzipStream)
* [io.writeFileStream](#io.writeFileStream)
* [io.writeFileString](#io.writeFileString)
* [io.writeFileXML](#io.writeFileXML)

----

## io.convertFileToEncoding

````javascript
io.convertFileToEncoding(aOriginalFile, aNewFile, anEncoding)
````

Converts an original file into a new file using the provided enconding.

----

## io.cp

````javascript
io.cp(aSourceFilePath, aTargetFilePath)
````

Tries to copy aSourceFilePath to aTargetFilePath preserving file attributes.

----

## io.fileExists

````javascript
io.fileExists(aFilename) : boolean
````

Returns true or false to determine if aFilename exists on the filesystem.

----

## io.fileInfo

````javascript
io.fileInfo(aFilePath)
````

Returns a file map with filename, filepath, lastModified, createTime, lastAccess, &nbsp;size, permissions, isDirectory and isFile.

----

## io.getDefaultEncoding

````javascript
io.getDefaultEncoding()
````

Returns the current default encoding used.

----

## io.getFileEncoding

````javascript
io.getFileEncoding(aFile)
````

Tries to determine the file encoding of a given file and returns the same.

----

## io.gunzip

````javascript
io.gunzip(anArrayOfBytes) : anObject
````

Uncompresses a gziped array of bytes.

----

## io.gzip

````javascript
io.gzip(anObject) : anArrayOfBytes
````

Compresses an object into an array of bytes.

----

## io.listFilenames

````javascript
io.listFilenames(aFilePath, fullPath)
````

Returns a files array with a map with filepath (if fullPath = true) or filename otherwise.

----

## io.listFiles

````javascript
io.listFiles(aFilePath, usePosix)
````

Returns a files array with a map with filename, filepath, lastModified, createTime, lastAccess, &nbsp;size, permissions, isDirectory and isFile for each entry on a file path. Alternatively you can specify to usePosix=true and it will add to the map the owner, group and full permissions of each file and folder.

----

## io.mkdir

````javascript
io.mkdir(aNewDirectory) : boolean
````

Tries to create aNewDirectory. Returns true if successfull, false otherwise.

----

## io.mv

````javascript
io.mv(aSourceFilePath, aTargetFilePath)
````

Tries to move aSourceFilePath to aTargetFilePath preserving file attributes.

----

## io.randomAccessFile

````javascript
io.randomAccessFile(aFilename, aMode) : RandomAccessFile
````

Creates a java RandomAccessFile to enable random access to files and returns the same.

----

## io.readFile

````javascript
io.readFile(aFilename, anEncoding)
````

Reads a file auto detecting between JSON, ParameterMap, PMap and configuration PMap, optionally providing an encoding.<br/>
Note: aFilename can contain "a.zip::afile" to read from zip files.

----

## io.readFileAsArray

````javascript
io.readFileAsArray(aFilename, anEncoding)
````

Reads a file, optionally providing a specific encoding to use, and returns an array where each &nbsp;line is an array element.

----

## io.readFileBytes

````javascript
io.readFileBytes(aFilename)
````

Reads a file into an array of bytes.<br/>
Note: aFilename can contain "a.zip::afile" to read from zip files.

----

## io.readFileGzipStream

````javascript
io.readFileGzipStream(aFilename) : JavaStream
````

Creates and returns a JavaStream to read from a gzip aFilename. For example:<br/>
<br/>
var stream = io.readFileGzipStream("afile.txt.gz");<br/>
ioStreamRead(stream, function(buffer) { // you can also use ioStreamReadBytes <br/>
 &nbsp; printnl(buffer);<br/>
});<br/>
stream.close();<br/>
<br/>


----

## io.readFileStream

````javascript
io.readFileStream(aFilename) : JavaStream
````

Creates and returns a JavaStream to read aFilename. For example:<br/>
<br/>
var stream = io.readFileStream("afile.txt");<br/>
ioStreamRead(stream, function(buffer) { // you can also use ioStreamReadBytes <br/>
 &nbsp; printnl(buffer);<br/>
});<br/>
stream.close();<br/>
<br/>


----

## io.readFileString

````javascript
io.readFileString(aFilename, anEncoding)
````

Reads a file, optionally providing a specific encoding to use, and returns a string with the entire contents of the file.<br/>
Note: aFilename can contain "a.zip::afile" to read from zip files.

----

## io.readFileXML

````javascript
io.readFileXML(aFilename, numOfLinesToSkip, anEncoding)
````

Reads a file, optionally providing a specific encoding to use and/or the number of lines to skip (e.g. 1 to exclude the xml main header) and returns the contents in a XML object.<br/>
Note: aFilename can contain "a.zip::afile" to read from zip files.

----

## io.rename

````javascript
io.rename(aSourceFilePath, aTargetFilePath)
````

Tries to rename aSourceFilePath to aTargetFilePath.

----

## io.rm

````javascript
io.rm(aFilePath)
````

Tries to delete a file or a directory on the provided aFilePath. In case it's a directory it will try to &nbsp;recursively delete all directory contents.

----

## io.writeFile

````javascript
io.writeFile(aFilename, aJSONobject, anEncoding, shouldAppend)
````

Writes a JSON object into the given filename, optionally with the provided encoding and/or determine if it shouldAppend to an existing file.

----

## io.writeFileAsArray

````javascript
io.writeFileAsArray(aFilename, anArrayOfLines, anEncoding)
````

Writes an array of string lines into a file, optionally with the provided encoding

----

## io.writeFileBytes

````javascript
io.writeFileBytes(aFilename, anArrayOfBytes)
````

Writes an array of bytes into the given filename.

----

## io.writeFileGzipStream

````javascript
io.writeFileGzipStream(aFilename) : JavaStream
````

Creates and returns a JavaStream to write to a gzip aFilename. For example:<br/>
<br/>
var stream = io.writeFileGzipStream("afile.txt.gz");<br/>
ioStreamWrite(stream, "Hello "); // you can also use ioStreamWriteBytes <br/>
ioStreamWrite(stream, "World!");<br/>
stream.close();<br/>
<br/>


----

## io.writeFileStream

````javascript
io.writeFileStream(aFilename) : JavaStream
````

Creates and returns a JavaStream to write to aFilename. For example:<br/>
<br/>
var stream = io.writeFileStream("afile.txt");<br/>
ioStreamWrite(stream, "Hello "); // you can also use ioStreamWriteBytes <br/>
ioStreamWrite(stream, "World!");<br/>
stream.close();<br/>
<br/>


----

## io.writeFileString

````javascript
io.writeFileString(aFilename, aJSONobject, anEncoding, shouldAppend)
````

Writes a string into the given filename, optionally with the provided encoding and/or determine if it shouldAppend to an existing file.

----

## io.writeFileXML

````javascript
io.writeFileXML(aFilename, aXMLobject, anEncoding, shouldAppend)
````

Writes a XML object into the given filename, optionally with the provided encoding and/or determine if it shouldAppend to an existing file.

