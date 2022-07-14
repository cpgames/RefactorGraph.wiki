![image](https://user-images.githubusercontent.com/49317353/178893283-a6a4a62a-1ab6-4e4e-943e-e12f49d892c1.png)

Partitions input partition by all regex matches.  

*Note:* this is non-recursive partitioning.  

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**Pattern** (*type: regex string*) - regex match to search in **Partition** data.  
**RegexOptions** - regex options for match function.
***
### Output Ports:
**Done** - executes if match found.  
**Loop** - executes for each match found.  
**Match** (*type: Partition*) - partitioned regex match.  