![image](https://user-images.githubusercontent.com/49317353/179051941-51b13a47-4f50-47e4-ad85-38b45dc3ce72.png)

Checks whether regex **Pattern** exists in **Partition* data.  

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**Pattern** (*type: regex string*) - regex match to search in **Partition** data.  
**RegexOptions** - regex options for match function.  
***
### Output Ports:
**True** - executes if match exists.  
**False** - executes if no match exists.  
