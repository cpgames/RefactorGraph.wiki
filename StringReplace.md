![image](https://user-images.githubusercontent.com/49317353/179076602-5e2f4221-6e9b-4cd0-95bf-563624954e36.png)

Replaces all **Pattern** matches found in **Source*.  

***
### Input Ports:
**Start** - execution entry.  
**Source** (*type: string*) - input string.  
**Pattern** (*type: regex string*) - regex match to search for in **Source**.  
**Replacement** (*type: string*) - replacement string.  
**RegexOptions** - regex options for match function.  
***
### Output Ports:
**Done** - execution exit.   
**Result** (*type: string*) - A copy of **Source** in which all matches of **Pattern** have been replaced by **Replacement**.