![image](https://user-images.githubusercontent.com/49317353/178554465-11f06725-8492-49fe-8a23-8ba5590160a2.png)

Partitions input **Partition** by all function calls. Furthermore function calls will be partitioned by name and parameter blocks.

*Note:* This will also extract nested function calls, e.g. `Foo(Bar())` will return 2 partitions `Foo(Bar())` and `Bar()`.

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**FunctionNameFilter** (*type: regex string*) - only function calls with names matching this filter will be returned. If left empty, all functions will be returned.
**ParameterNameFilter** (*type: regex string*) - only function calls with parameter block matching this filter will be returned. If left empty, all functions will be returned.
***
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each function call.  
**FunctionCall** (*type: Partition*) - partitioned function call.  
**FunctionName** (*type: Partition*) - name of the function.
**Parameters** (*type: Partition*) - parameter block. *Note:* you will still need to partition parameter block with *PartitionByParameters* node to access individual parameters.

***
### Example:
![image](https://user-images.githubusercontent.com/49317353/178568442-b5934a81-c97d-426d-9782-5c045d4c4c21.png)


