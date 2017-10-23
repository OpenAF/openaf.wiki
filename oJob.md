oJob is an automated OpenAF job executor. It basically tries to modularize and organize script processing hiding most of the complexity of handling execution dependencies, parallel processing, running scripts as daemons, remote coordinated job execution, reusable modules for multiple targets, etc.

A oJob is mainly defined by a YAML file that looks like a shopping list:

````yaml
jobs:
   - name: Get eggs
   - name: Get sugar
   - name: Get floor
   
   - name: Make cake
     deps:
       - Get eggs
       - Get sugar
       - Get floor

todo:
   - Get eggs
   - Get sugar
   - Get floor
   - Make cake
````

From this yaml file oJob already understands that we need to somehow get eggs, sugar and floor (even in parallel if possible) in order to be ready to prepare a cake.

So basically you have a jobs section that defines each job (for the sake of simplicity of the example we didn't define how to execute each job) and if they have dependencies to start. Then you have a to do section that defines, by order, what needs to happen.

To run it you would just execute:
````bash
ojob myrecipe.yaml
````

In the next chapters will go through how you can add arguments to each job (e.g. how many eggs, how much sugar, …), how you can have jobs chains (e.g. job “Get ingredients” → “Make cake” → “Serve cake” for just a to do “Make cake”), how you can make a production line of cakes with array arguments and more.

# Jobs

A job is simple module unit in oJob, identified by an unique name that can be plug in different ways to reach the end goal. As input they accept arguments, as output they execute the actions you define:

````yaml
jobs:
   - name: Say hello
     exec: >
       print("Hello " + args.who);
       
todo:
   - name: Say hello
     args: 
       who: world
````

As you can see on the example above, the todo list can also contain arguments for a job. And inside a job you have the “args” map available with the args provide in the todo.

Each job definition has the following possible entries:

| Entry | Type | Mandatory? | Description |
|-------|------|------------|-------------|
| name  | _string_ | _yes_ | _The **unique name** of the job._ |
| args  | _map/array_ | _no_ | _A map of arguments to be used by the job. It will be available on openaf code as a "args" map. If instead of a map is defined as an array it will execute the job for each array entry that will represent each job execution map of arguments._ |
| exec  | _string_ | _no_ | _OpenAF code that gets executed for this job. If it throws an exception the job will fail otherwise it will be considered successful._ |
| deps  | _array_ | _no_ | _An array of job dependencies where you refer other jobs by their unique name or a map with the following entries: name, onSuccess, onFail. The onSuccess and onFail can be used to define OpenAF code to execute on the success or failure of the job dependency executions. If the code returns true it will be consider as a satisfied dependency allowing the current job definition to execute, if false it will be consider that the current job definition can't be executed._ |
| type  | _string_ | _no_ | _The oJob type. By default they are of type "single". But you can specify other types of jobs like shutdown, periodic and "jobs". See more on the job types sub-chapter._ |
| typeArgs | _map_ | _no_ | _A map of arguments to be provided for each job type. See more on the job types sub-chapter._ |
| from  | _string_ | _no_ | _The name of a job whose execution will be prefixed (like a document header) with the current job execution (e.g. if you want all job executions to execute another job initially)._ |
| to    | _string_ | _no_ | _The name of a job whose execution will be suffixed (like a document footer) with the current job execution (e.g. if you want all job executions to execute another job when they end)._ | 
| help  | _string_ | _no_ | _A help text to be presented whenever you execute "ojob -jobhelp 'My job'"_ |

## Job types

The most used type of job is "simple" that doesn't have any typeArgs available but there are others:

### periodic

This job when included on a todo list will execute on a separate thread the job periodically until the ojob ends or it's stopped (if ojob.daemon is set to true). You can optionally provide a cron like expression time. To set this you can provide as typeArgs:

| typeArgs entry | Type | Mandatory? | Description |
|----------------|------|------------|-------------|
| timeInterval | _number_ | _no_ |  _The time interval (defaults to 2 seconds if not defined) in milliseconds between each job execution periodic execution._ |
| cron | _string_ | _no_ | _If defined, a minutes-based (e.g. * * * * *) or seconds-based (e.g. * * * * * *) cron-like expression to indicate if the job should run between. This cron expression will be checked for on the start of each timeInterval._ |
| waitForFinish | _boolean_ | _no_ | _If defined and set to true the timeInterval is considered from the end of execution (even if bigger than the defined timeInterval). Thus preventing more than one concurrent execution to occur. If not defined or set to false the timeInterval is considered from the beginning of execution. So even if the first execution didn't end and second will start if the timeInterval has reach it's end._ |

Example:

````yaml
ojob:
   daemon: true

jobs:
   # Say the time regularly
   - name         : Say the time
     type         : periodic
     typeArgs     :
     timeInterval : 1000 
     waitForFinish: false
     cron         : */5 * * * * *
     exec         : >
        print(new Date());

todo:
   - Say the time
````

### shutdown

This is equivalent to single but it will only be triggered on the end of the oJob script or if a shutdown signal is received. It's ideal use is closing open connections, saving data before a crash, etc... It has no typeArgs available.

Example:

````yaml
jobs:
   - name: Do stuff
     exec: >
       print("I'm doing stuff...");
       // connectionStart()
   
   - name: Close
     type: shutdown
     exec: >
       print("I'm going to die now... bye!");
       // connectionClose()
       
todo:
   
   - Close
   - Do stuff
````

_Why isn't there a “startup” type? That's because you control what runs first in the todo list and with job dependencies or you can use the sequence mode (see oJob settings)._

### jobs

"The mother of all jobs" in the sense that will execute any other provided ojob yaml file with it's jobs and todo. The arguments received by this job will be passed through as arguments all jobs in the ojob yaml file. It has one typeArgs: file. This argument is the file path to the other ojob yaml file.

````yaml
jobs:
   - name    : Do stuff for a date
     type    : jobs
     typeArgs:
        file: lotsOfStuff.yaml
     args    :
        dateToProcess: 20170101
   
   - name    : Done
     deps    :
        - Do stuff for a date
     exec    : >
       print("Finally... everything is done.");
       
todo:
   - Do stuff for a date
   - Done
````

## todo entry

This is where you define the list of what needs to be done (e.g. to do). Let's consider the example: 

````yaml
jobs:
   - name: Get eggs
   - name: Get sugar
   - name: Get floor
   
   - name: Make cake
     deps:
       - Get eggs
       - Get sugar
       - Get floor

todo:
   - Get eggs
   - Get sugar
   - Get floor
   - Make cake
````

oJob will try to "Get eggs", "Get sugar", "Get floor" and "Make cake" in parallel. Since "Make cake" depends on the success of "Get eggs", "Get sugar", "Get floor" it won't start until all of them end successfully. This behavior can be changed by the ojob.sequential = true where oJob will honor the order of the todo list and execute subsequent job only when the previous and ended it's execution (but this doesn't disable the job dependencies check).

_tbc_

## include entry

This is where you can include other ojob files with more job definitions.

_tbc_

## ojob entry

This is where you set specific settings on how the ojob should run.

_tbc_