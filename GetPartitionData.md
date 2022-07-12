![image](https://user-images.githubusercontent.com/49317353/178450984-44fdffe2-b667-44b3-b355-be7238d2d550.png)

Gets partition data. If partition is partitioned itself (split into sub-partitions) the returned data will be rasterized but will not rasterize partition itself.  
***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
***
### Output Ports:
**Done** - execution exit.  
**Data** (*type: string*) - partition data.