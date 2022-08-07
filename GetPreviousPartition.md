![image](https://user-images.githubusercontent.com/49317353/178552255-b73d392a-0fc1-4916-a552-4c953709530f.png)

Gets previous partition.
***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
***
### Output Ports:
**Done** - execution exit.  
**PreviousPartition** (*type: Partition*) - previous partition if not null, otherwise parent's previous partition.