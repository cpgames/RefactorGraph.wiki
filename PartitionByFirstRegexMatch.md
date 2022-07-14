![image](https://user-images.githubusercontent.com/49317353/178893067-d09a3ac5-858d-4398-95b4-5f15c1fdb819.png)

Partitions input partition by first regex match.  

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**Pattern** (*type: regex string*) - regex match to search in **Partition** data.  
**RegexOptions** - regex options for match function.
***
### Output Ports:
**NotFound** - executes if no match found.  
**Done** - executes if match found.  
**Match** (*type: Partition*) - partitioned regex match.  