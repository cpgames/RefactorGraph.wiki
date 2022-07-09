## Start
### Description:
Node that starts execution of a graph.
### Output Flow Ports:
**Done** - execution exit.
***

## Enumerate Projects
### Description:
Enumerates all projects in solution.
### Input Flow Ports:
**Start** - execution entry.
### Input Property Ports:
**ProjectFilter** _[string]_ - if specified, only projects with name matching this regex pattern will be returned. Leaving empty returns all projects.
### Output Flow Ports:
**Done** - execution exit.
**Loop** - executes for each project found in solution.
### Output Property Ports:
**Project** _[Project]_ - project found in solution.
***