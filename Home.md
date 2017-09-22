# OpenAF

## Installing 

````bash
java -jar openaf.jar --install
````

### Minimum requirements

* Java: JRE 1.7 (full support for JRE 1.9 is on going (see [issue #23](../issues/23)))
* Memory: 128MB (for installing and updating, runtime can be lower)
* Storage: around 160MB (for installing and updating, runtime can be 64MB)

(storage requirements can be made lower if needed, _tbc_)

## Update

````bash
openaf --update
````

## Building

After cloning the repository locally execute: 
````bash 
ojob build.yaml
````

## Testing a build

After building, on the tests sub-folder, the recommend way is to use the just openaf just built:

````bash
ojob autoTestAll.yaml
````

But you can use a previous stable openaf build if the ow.test and ojob functionality could be broken by your changes.