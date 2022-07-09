## Start
Node that starts execution of a graph.
### Input Ports:
_None_
### Output Ports:
**Done** - execution exit.
***

## Enumerate Projects
Enumerates all projects in solution.
### Input Ports:
**Start** - execution entry.  
**ProjectFilter** (_type: string_) - if specified, only projects with name matching this regex pattern will be returned. Leaving empty returns all projects.
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each project found in solution.  
**Project** (_type: Project_) - project found in solution.
***