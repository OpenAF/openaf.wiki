The idea of this page is to list some useful code snippets. Please always indicate if it needs to use any specific plugin or oPack.

## Variable checks

### Checking if provided file exists

````javascript
function doStuffWithFiles(aFile) {
   aFile = _$(aFile)
           .isString("The aFile argument provided needs to be a string.")
           .check(io.fileExists, "The provided aFile doesn't exist.")
           .$_("You need to provide aFile.");

   ...
}
````