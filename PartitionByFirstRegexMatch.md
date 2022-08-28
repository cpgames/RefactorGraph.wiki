![image](https://user-images.githubusercontent.com/49317353/187094734-7ea51324-fa4b-4d7b-98c1-b02cff51f6b2.png)

Partitions input partition by first regex match.  

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**Pattern** (*type: regex string*) - regex match to search in **Partition** data.  
**RegexOptions** - regex options for match function.
***
### Output Ports:
**Found** - executes if match found.  
**NotFound** - executes if no match found.  
**Match** (*type: Partition*) - partitioned regex match.  