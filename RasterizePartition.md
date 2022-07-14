![image](https://user-images.githubusercontent.com/49317353/178921340-1535b402-e4d5-4793-b788-8a239c45e839.png)

If partition is partitioned itself (split into sub-partitions) the returned data will be rasterized but will not rasterize partition itself.  This can be useful when performing multiple partition operations on the same partition.

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
***
### Output Ports:
**Done** - execution exit.  