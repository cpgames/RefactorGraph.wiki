## Start
Node that starts execution of a _graph_.
### Input Ports:
*None*
### Output Ports:
**Done** - execution exit.
***

## Enumerate Projects
Enumerates all projects in solution.
### Input Ports:
**Start** - execution entry.  
**ProjectFilter** (*type: string*) - if specified, only projects with name matching this regex pattern will be returned. Leaving empty returns all projects.
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each project found in solution.  
**Project** (*type: Project*) - project found in solution.
***