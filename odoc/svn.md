# svn

* [SVN.SVN](#SVN.SVN)
* [SVN.add](#SVN.add)
* [SVN.checkout](#SVN.checkout)
* [SVN.cleanup](#SVN.cleanup)
* [SVN.commit](#SVN.commit)
* [SVN.delete](#SVN.delete)
* [SVN.getClientManager](#SVN.getClientManager)
* [SVN.getCommitClient](#SVN.getCommitClient)
* [SVN.getDiffClient](#SVN.getDiffClient)
* [SVN.getFile](#SVN.getFile)
* [SVN.getLogClient](#SVN.getLogClient)
* [SVN.getLookClient](#SVN.getLookClient)
* [SVN.getURL](#SVN.getURL)
* [SVN.getUpdateClient](#SVN.getUpdateClient)
* [SVN.getWCClient](#SVN.getWCClient)
* [SVN.lock](#SVN.lock)
* [SVN.resolve](#SVN.resolve)
* [SVN.revert](#SVN.revert)
* [SVN.unlock](#SVN.unlock)
* [SVN.update](#SVN.update)

----

## SVN.SVN

````javascript
SVN.SVN(aURL, aUsername, aPassword, aFile, aPort) : SVN
````

Creates a new SVN instance object for the give SVN URL (e.g http://... ; svn://... ; file://... svn+ssh:// ...). To authenticate in the remote SVN (if needed), fFor svn+ssh you can also provide aUsername, aPassword, aFile and &nbsp;aPort; for file only the aUsername will be considered; for http, svn and https only the aUsername and aPassword &nbsp;will be considered.

----

## SVN.add

````javascript
SVN.add(anArrayOfFilePaths, shouldForce, createParentDirectories)
````

Flags all file paths in anArrayOFilePaths to be added on to the SVN repository on commit. To force the operation you can optionally use shouldForce = true and you can optionally indicate to createParentDirectories.

----

## SVN.checkout

````javascript
SVN.checkout(aFilePathDestiny, aRevision) : Number
````

Checkout a given aFilePathDestiny from the connected repository. The aRevision can be the number of the revision or HEAD, WORKING, PREVIOUS, BASE or COMMITED. Returns the value of the checkout revision.

----

## SVN.cleanup

````javascript
SVN.cleanup(aFilePath)
````

Executes a SVN cleanup on the provided aFilePath.

----

## SVN.commit

````javascript
SVN.commit(anArrayOfFroms, aCommitMessage, useForce) : Object
````

Commits anArrayOfFroms paths on the filesystem with aCommitMessage. If necessary to force commit, in case of conflict, you can use useForce = true. Returns a SVNCommitInfo object.

----

## SVN.delete

````javascript
SVN.delete(anArrayOfFilePaths, forceDelete)
````

Deletes all file paths in anArrayOfFilePaths from the current working copy (including file system &nbsp;level delete). Optionally you can indicate to forceDelete = true.

----

## SVN.getClientManager

````javascript
SVN.getClientManager() : SVNClientManager
````

Returns a SVNClientManager object.

----

## SVN.getCommitClient

````javascript
SVN.getCommitClient() : SVNCommitClient
````

Returns a SVNCommitClient object.

----

## SVN.getDiffClient

````javascript
SVN.getDiffClient() : SVNDiffClient
````

Returns a SVNDiffClient object.

----

## SVN.getFile

````javascript
SVN.getFile(aFilePath, aRevision) : JavaByteArrayOutputStream
````

Tries to retrieve a file from the provide aFilePath for aRevision (HEAD, WORKING, PREVIOUS, BASE or COMMITTED).

----

## SVN.getLogClient

````javascript
SVN.getLogClient() : SVNLogClient
````

Returns a LogClient object.

----

## SVN.getLookClient

````javascript
SVN.getLookClient() : SVNLookClient
````

Returns a SVNLookClient object.

----

## SVN.getURL

````javascript
SVN.getURL() : Object
````

Returns the current SVN URL.

----

## SVN.getUpdateClient

````javascript
SVN.getUpdateClient() : SVNUpdateClient
````

Returns a SVNUpdateClient object.

----

## SVN.getWCClient

````javascript
SVN.getWCClient() : SVNWCClient
````

Returns a WCClient object.

----

## SVN.lock

````javascript
SVN.lock(anArrayOfFilePaths, stealLock, lockMessage)
````

Locks all file paths in anArrayOfFilePaths. Optionally you can stealLock = true and provided a lockMessage.

----

## SVN.resolve

````javascript
SVN.resolve(aFilePath, conflictChoice)
````

Resolves a conflict for the provided aFilePath. For the conflictChoice choose one of the available options: &nbsp;Base, Merged, Mine_Conflict, Mine_Full, Postpone, Theirs_Conflict and Theirs_Full.

----

## SVN.revert

````javascript
SVN.revert(anArrayOfFilePaths)
````

Reverts all file paths in anArrayOfFilePaths from the current working copy.

----

## SVN.unlock

````javascript
SVN.unlock(anArrayOfFilePaths, breakLock)
````

Unlocks all file paths in anArrayOfFilePaths. Optionally you can indicate to breakLock = true.

----

## SVN.update

````javascript
SVN.update(anArrayOfFroms, aRevision) : anArrayOfNumbers
````

Commits anArrayOfFroms paths on the filesystem. The aRevision can be the number of the revision or HEAD, WORKING, PREVIOUS, BASE or COMMITED. Returns the value of each update revision.

