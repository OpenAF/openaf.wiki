# oJob

_tbc_

## oJob Format

oJob is a map with three main entries: include, ojob, jobs and todo.

You can have as many other entries on the oJob map for different reasons.

### jobs entry

This is where you define all the jobs you need. It's actually an array of job definitions. Each job definition has the following entries:

| Entry | Type | Mandatory? | Description |
|-------|------|------------|-------------|
| name  | string | yes | The **unique name** of the job. |
| deps  | array | no | An array/list of job dependencies where you refer other jobs by their unique name. |
| args  | map/array | no | A map of arguments to be used by the job. It will be available on openaf code as a "args" map |
| exec  | string | no | OpenAF code that gets executed for this job. If it throws an exception the job will fail otherwise it will be considered successfull |

_tbc_

### todo entry

This is where you define the list of what needs to be done.

_tbc_

### include entry

This is where you can include other ojob files with more job definitions.

_tbc_

### ojob entry

This is where you set specific settings on how the ojob should run.

_tbc_