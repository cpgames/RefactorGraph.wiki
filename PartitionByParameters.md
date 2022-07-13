![image](https://user-images.githubusercontent.com/49317353/178788447-96ae3154-7599-4115-99ce-a1c6bcb64ace.png)   

Partitions input **Partition** by comma-delimited parameters.

***
### Input Ports:
**Start** - execution entry.  
**Partition** (*type: Partition*) - input partition.  
**ParameterFilter** (*type: regex string*) - only parameters matching this filter will be returned. If left empty, all parameters will be returned.
***
### Output Ports:
**Done** - execution exit.  
**Loop** - executes for each parameter.  
**Parameter** (*type: Partition*) - individual parameter.  
***