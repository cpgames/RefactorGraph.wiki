![image](https://user-images.githubusercontent.com/49317353/178603554-30df06e2-696c-4aa3-b2a4-4754b43d0c19.png)

Partitions input partition by first regex match.  

***
### Input Ports:
**Start** - execution entry.  
**PartitionIn** (*type: Partition*) - input partition.  
**Pattern** (*type: regex string*) - regex match to search in **PartitionIn** data.  
**RegexOptions** - regex options for match function.
***
### Output Ports:
**NotFound** - executes if no match found.  
**Done** - executes if match found.  
**Partition** (*type: Partition*) - partitioned regex match.  
***
### Example:
```
PartitionIn = "zero one two three one"
Pattern = "one"
Partition (out) = "one"
PartitionIn after partitioning =
"zero " -> "one" -> " two three one"
```