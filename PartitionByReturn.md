![image](https://user-images.githubusercontent.com/49317353/183312903-2fca215b-882a-43dc-ba1e-06be354f43aa.png)

Partitions input partition by return statements.  

*Note:* this is non-recursive partitioning.  

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**ReturnValueFilter** (*type: regex string*) - only return partitions where regex match is present in the return value.  
***
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each return statement.  
**ReturnBlock** (*type: Partition*) - partitioned return block.  
**ReturnValue** (*type: Partition*) - partitioned return value (everything that follows the "return" keyword excluding surrounding spaces or new lines).  