![image](https://user-images.githubusercontent.com/49317353/183313107-f4e12952-d806-404f-baa0-279ae881f085.png)

Gets leading new line followed by empty space before input partition. This is useful with [[InsertBefore]] and [[InsertAfter]] operations to preserve tabs and new lines.

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
***
### Output Ports:
**Done** - execution exit.  
**Function** (*type: string*) - leading spacing including new line character.  
***