![image](https://user-images.githubusercontent.com/49317353/178410908-759c80ad-de6b-49ec-8e69-e750eacc60d6.png)

Finds first partition matching regex **Pattern**. Executes **NotFound** instead of **Done** if no matching partition found.  
***
### Input Ports:
**Start** - execution entry.  
**PartitionCollection** (*type: List<Partition>*) - collection of partitions to search.  
**Pattern** (*type: regex string*) - pattern to search for in partition data.  
**RegexOptions** - regex options for match operation.
***
### Output Ports:
**Done** - execution exit if partition is found.  
**NotFound** - execution exit if partition not found.  
**Partition** (*type: Partition*) - First partition in **PartitionCollection** that matches **Pattern**.