![image](https://user-images.githubusercontent.com/49317353/178393653-b6768ab2-410d-4290-b0e9-2fd4235d586b.png)

Partitions document's contents. After executing **Done** port, rasterizes the partition and updates document's contents if any edits were made.
***
### Input Ports:
**Start** - execution entry.  
**Document** (*type: Document*) - Document to partition.
***
### Output Ports:
**Done** - execution exit.  
**Partition** (*type: Partition*) - new partition with data containing document's contents.  
