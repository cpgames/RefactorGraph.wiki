![image](https://user-images.githubusercontent.com/49317353/178190085-f1b2924f-8405-4df7-a45f-cee1f18ec7f2.png)

Enumerates all documents in the provided project.
***
### Input Ports:
**Start** - execution entry.  
**Project** (*type: Project*) - project containing documents.  
**FilenameFilter** (*type: regex string*) - if specified, only files with filename matching this filter will be returned. Leaving empty returns all files.
***
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each document found in the project.  
**Document** (*type: Document*) - Document found.