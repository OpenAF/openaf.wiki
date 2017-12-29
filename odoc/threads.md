* [Threads.Threads](#threadsthreads)
* [Threads.addOpenAFShutdownHook](#threadsaddopenafshutdownhook)
* [Threads.addThread](#threadsaddthread)
* [Threads.getNumberOfCores](#threadsgetnumberofcores)
* [Threads.start](#threadsstart)
* [Threads.startAtFixedRate](#threadsstartatfixedrate)
* [Threads.startNoWait](#threadsstartnowait)
* [Threads.startWithFixedRate](#threadsstartwithfixedrate)
* [Threads.stop](#threadsstop)
* [Threads.sync](#threadssync)
* [Threads.waitForThreads](#threadswaitforthreads)

----

## Threads.Threads

````javascript
Threads.Threads() : Threads
````

Creates a new instance of a group of threads to manage.

----

## Threads.addOpenAFShutdownHook

````javascript
Threads.addOpenAFShutdownHook(aFunction)
````

Adds aFunction to try to execute whenever OpenAF is going to shutdown. The latest hook added will be the first to be executed until the first hook added.

----

## Threads.addThread

````javascript
Threads.addThread(aFunction) : String
````

Add a thread to call aFunction as callback. Returns an UUID associated with the thread. The aFunction will receive the corresponding UUID as the first parameter.

----

## Threads.getNumberOfCores

````javascript
Threads.getNumberOfCores() : number
````

Returns the number of cores identified by Java.

----

## Threads.start

````javascript
Threads.start()
````

Start normally all threads added. Will wait for the end of execution of all threads.

----

## Threads.startAtFixedRate

````javascript
Threads.startAtFixedRate(aTime)
````

Start all threads and restarts them at a fixed rate determined by aTime (in ms) independently of the time when the thread execution ends. Execution will stop upon Threads.stop.

----

## Threads.startNoWait

````javascript
Threads.startNoWait()
````

Start normally all threads added. Will not wait for the end of the execution of all threads. See Threads.waitForThreads for waiting for the execution of threads when needed or, in alternative, to Threads.start.

----

## Threads.startWithFixedRate

````javascript
Threads.startWithFixedRate(aTime)
````

Start all threads and restarts them at a fixed rate determined by aTime (in ms) starting on the time when the thread execution ends. Execution will stop upon Threads.stop.

----

## Threads.stop

````javascript
Threads.stop(shouldForce)
````

Stop all thread execution. If all threads need to be stopped immediately without waiting for the end of thread execution then used shouldForce = true.

----

## Threads.sync

````javascript
Threads.sync(aFunction)
````

Try to execute the aFunction in a synchronized method. Useful in parallel processing to safely access variables/resources shared between threads.

----

## Threads.waitForThreads

````javascript
Threads.waitForThreads(aTimeout) : boolean
````

Waits for all threads to finish during aTimeout period (in ms). Returns true if all threads stopped or false otherwise.

