![image](https://user-images.githubusercontent.com/49317353/179051171-758db4e2-0509-40de-bb63-0976507f0b13.png)

Checks if a partition matching regex pattern exists in collection.  

***
### Input Ports:
**Start** - execution entry.  
**PartitionCollection** (*type: List<Partition>*) - input partition collection.  
**Pattern** (*type: string*) - match to search for in the collection.  
**RegexOptions** - regex options for match function.
***
### Output Ports:
**True** - executes if at least one partition in **PartitionCollection** matches specified **Pattern**.  
**False** - executes if no partitions in **PartitionCollection** matches specified **Pattern**.  