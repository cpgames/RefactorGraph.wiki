![image](https://user-images.githubusercontent.com/49317353/178392755-bb07686f-d94c-4983-8d66-cf94006fc149.png)

Enumerates all projects in solution.
***
### Input Ports:
**Start** - execution entry.  
**ProjectFilter** (*type: regex string*) - if specified, only projects with name matching this filter will be returned. Leaving empty returns all projects.
***
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each project found in solution.  
**Project** (*type: Project*) - project found in solution.