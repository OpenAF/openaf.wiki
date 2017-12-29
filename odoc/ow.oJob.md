# ow.oJob

* [oJob.__addLog](#oJob.__addLog)
* [oJob.addTodos](#oJob.addTodos)
* [oJob.getID](#oJob.getID)
* [oJob.load](#oJob.load)
* [oJob.oJob](#oJob.oJob)
* [oJob.removeJob](#oJob.removeJob)
* [oJob.setJob](#oJob.setJob)
* [oJob.start](#oJob.start)
* [oJob.stop](#oJob.stop)
* [ow.oJob.addJob](#ow.oJob.addJob)
* [ow.oJob.addTodo](#ow.oJob.addTodo)
* [ow.oJob.getJobsCh](#ow.oJob.getJobsCh)
* [ow.oJob.getLogCh](#ow.oJob.getLogCh)
* [ow.oJob.getMainCh](#ow.oJob.getMainCh)
* [ow.oJob.getTodoCh](#ow.oJob.getTodoCh)
* [ow.oJob.loadFile](#ow.oJob.loadFile)
* [ow.oJob.loadJSON](#ow.oJob.loadJSON)
* [ow.oJob.previewFile](#ow.oJob.previewFile)
* [ow.oJob.run](#ow.oJob.run)
* [ow.oJob.runFile](#ow.oJob.runFile)
* [ow.oJob.runJob](#ow.oJob.runJob)

----

## oJob.__addLog

````javascript
oJob.__addLog(aOperation, aJobName, aJobExecId, anErrorMessage) : String
````

Adds a new log entry to the channel oJob::log for the aJobName provided for the following operations:<br/>
<br/>
- start (start of a job)<br/>
- success (successfully end of a job)<br/>
- error (erroneous end of a job)<br/>
- depsfail (job not started do to failed dependencies)<br/>
<br/>
Optionally, for the operation error, you can provide also anErrorMessage.<br/>
Returns the current aJobExecId (or the created one for the operation start).

----

## oJob.addTodos

````javascript
oJob.addTodos(aTodoList, aId) : oJob
````

Adds a new aTodoList array of job names. Optionally you can provide aId to segment these specific jobs.

----

## oJob.getID

````javascript
oJob.getID() : String
````

Returns this oJob instance ID. Useful to lookup logging in the oJob::log channel.

----

## oJob.load

````javascript
oJob.load(aJobsList, aTodoList, aoJobList, args, aId)
````

Loads a set of aJobsList, corresponding aTodoList and a list of aoJobList. Optionally you can provide aId to segment these specific jobs.

----

## oJob.oJob

````javascript
oJob.oJob() : oJob
````

Creates an instance of an oJob. O Uses the channel oJob::log for job logging, oJob::jobs for job register, oJob::todo as job todo register and oJob::oJob for oJob instances registry.

----

## oJob.removeJob

````javascript
oJob.removeJob(aJobName) : oJob
````

Removes aJobName.

----

## oJob.setJob

````javascript
oJob.setJob(aJobName, aJob) : oJob
````

Adds or overwrites an existing aJobName with the configuration aJob.

----

## oJob.start

````javascript
oJob.start(args, shouldStop, aId) : oJob
````

Starts the todo list. Optionally you can provide arguments to be used by each job. Optionally you can provide aId to segment these specific jobs.

----

## oJob.stop

````javascript
oJob.stop()
````

Stops all oJob processing.

----

## ow.oJob.addJob

````javascript
ow.oJob.addJob(aJobsCh, aName, jobDeps, jobType, aJobTypeArgs, jobArgs, jobFunc, jobFrom, jobTo, jobHelp)
````

Provided aJobsCh (a jobs channel) adds a new job with the provided aName, an array of jobDeps (job dependencies), a jobType (e.g. single, peoridic, shutdown), aJobTypeArgs (a map), jobArgs and a jobFunc (a job function). &nbsp;Optionally you can inherit the job definition from a jobFrom and/or jobTo name ("from" will execute first, "to" will execute after). Also you can include jobHelp.

----

## ow.oJob.addTodo

````javascript
ow.oJob.addTodo(aOJobID, aJobsCh, aTodoCh, aJobName, aJogArgs, aJobType, aJobTypeArgs)
````

Provided aOJobID (a oJob instance), aJobsCh (a jobs channel), aTodoCh (a todo channel), aJobArgs (job arguments). Optionally you can force the aJobType and aJobTypeArgs.

----

## ow.oJob.getJobsCh

````javascript
ow.oJob.getJobsCh() : Channel
````

Gets the oJob::jobs channel

----

## ow.oJob.getLogCh

````javascript
ow.oJob.getLogCh() : Channel
````

Gets the oJob::log channel

----

## ow.oJob.getMainCh

````javascript
ow.oJob.getMainCh() : Channel
````

Gets the oJob::oJob channel

----

## ow.oJob.getTodoCh

````javascript
ow.oJob.getTodoCh() : Channel
````

Gets the oJob::todo channel

----

## ow.oJob.loadFile

````javascript
ow.oJob.loadFile(aFile, aId)
````

Loads the configuration from a YAML or JSON aFile and loads all configuration.<br/>
Optionally you can provide aId to segment these specific jobs.<br/>
<br/>
Example of YAML:<br/>
# Name your includes<br/>
#<br/>
include:<br/>
 &nbsp;- hello.js &nbsp; # Some nice hello function<br/>
<br/>
# Define the jobs<br/>
jobs:<br/>
 &nbsp; # Start processing<br/>
 &nbsp; - name &nbsp; &nbsp; &nbsp; &nbsp;: Start processing<br/>
 &nbsp; &nbsp; exec &nbsp; &nbsp; &nbsp; &nbsp;: ><br/>
 &nbsp; &nbsp; &nbsp; &nbsp;log("init");<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;//sprint(ow.oJob.getJobsCh().getAll());<br/>
<br/>
# Stop processing<br/>
 &nbsp; - name &nbsp; &nbsp; &nbsp; &nbsp;: Stop processing<br/>
 &nbsp; &nbsp; type &nbsp; &nbsp; &nbsp; &nbsp;: shutdown<br/>
 &nbsp; &nbsp; exec &nbsp; &nbsp; &nbsp; &nbsp;: ><br/>
 &nbsp; &nbsp; &nbsp; &nbsp;log("done");<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;sprint(ow.oJob.getLogCh().getAll());<br/>
<br/>
# Hello world after start processing<br/>
 &nbsp; - name	 &nbsp; &nbsp; &nbsp;: Hello world<br/>
 &nbsp; &nbsp; deps &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;: <br/>
 &nbsp; &nbsp; &nbsp; &nbsp;- Start processing<br/>
 &nbsp; &nbsp; exec 	 &nbsp; &nbsp; &nbsp;: ><br/>
 &nbsp; &nbsp; &nbsp; &nbsp;sprint(args); &nbsp;<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;hello("nuno");<br/>
<br/>
# Bye world<br/>
 &nbsp; - name &nbsp; &nbsp; &nbsp; &nbsp;: Bye<br/>
 &nbsp; &nbsp; deps &nbsp; &nbsp; &nbsp; &nbsp;:<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;- Hello world<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;- Say the time<br/>
 &nbsp; &nbsp; exec &nbsp; &nbsp; &nbsp; &nbsp;:<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;print("bye, nice to meet you.");<br/>
<br/>
# Say the time regularly<br/>
 &nbsp; - name &nbsp; &nbsp; &nbsp; &nbsp;: Say the time<br/>
 &nbsp; &nbsp; type &nbsp; &nbsp; &nbsp; &nbsp;: periodic<br/>
 &nbsp; &nbsp; typeArgs &nbsp; &nbsp;:<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;timeInterval &nbsp; : 1000<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;waitForFinish &nbsp;: true<br/>
 &nbsp; &nbsp; &nbsp; &nbsp;cron &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; : "*\/5 * * * * *"<br/>
 &nbsp; &nbsp; exec &nbsp; &nbsp; &nbsp; &nbsp;: ><br/>
 &nbsp; &nbsp; &nbsp; &nbsp;print(new Date());<br/>
<br/>
# List what to do <br/>
todo:<br/>
 &nbsp; - Start processing<br/>
 &nbsp; - Say the time<br/>
 &nbsp; - Hello world<br/>
 &nbsp; - Bye<br/>
 &nbsp; - Stop processing<br/>
<br/>
# This will be a daemon<br/>
ojob:<br/>
 &nbsp; daemon: false<br/>
 &nbsp; unique:<br/>
 &nbsp; &nbsp; &nbsp;pidFile &nbsp; &nbsp; : helloworld.pid<br/>
 &nbsp; &nbsp; &nbsp;killPrevious: true<br/>
 &nbsp; channels:<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; : true<br/>
 &nbsp; &nbsp; &nbsp;port &nbsp; &nbsp; &nbsp; : 17878<br/>
 &nbsp; &nbsp; &nbsp;permissions: r<br/>
 &nbsp; &nbsp; &nbsp;#list &nbsp; &nbsp; &nbsp; :<br/>
 &nbsp; &nbsp; &nbsp;# &nbsp;- oJob::log<br/>
 &nbsp; &nbsp; &nbsp;#auth &nbsp; &nbsp; &nbsp; :<br/>
 &nbsp; &nbsp; &nbsp;# &nbsp;- login: ojob<br/>
 &nbsp; &nbsp; &nbsp;# &nbsp; &nbsp;pass : ojob<br/>
 &nbsp; &nbsp; &nbsp;# &nbsp; &nbsp;permissions: r<br/>
<br/>


----

## ow.oJob.loadJSON

````javascript
ow.oJob.loadJSON(aJSON) : Object
````

Loads aJSON oJob configuration and returns the processed map (with all includes processed).

----

## ow.oJob.previewFile

````javascript
ow.oJob.previewFile(aFile) : Map
````

Returns a map with a preview of the oJob configuration that would be executed with aFile.

----

## ow.oJob.run

````javascript
ow.oJob.run(providedArgs, aId)
````

Tries to run the current loaded configuration jobs (on the corresponding channels) with the provided arguments (providedArgs). Optionally you can provide aId to segment these specific jobs.

----

## ow.oJob.runFile

````javascript
ow.oJob.runFile(aFile, args, aId)
````

Loads aFile configuration and executes the oJob defined with the provided args. Optionally you can provide aId to segment these specific jobs.

----

## ow.oJob.runJob

````javascript
ow.oJob.runJob(aJob, provideArgs, aId)
````

With jobs defined try to execute/start aJob, with the provideArgs, directly passing any existing todo list. &nbsp;Optionally you can provide aId to segment this specific jobs.

