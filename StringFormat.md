![image](https://user-images.githubusercontent.com/49317353/179060018-433d6530-33c5-4512-8419-67fdb4ca5216.png)

Formats a string with provided arguments. See [String.Format Method](https://docs.microsoft.com/en-us/dotnet/api/system.string.format?view=net-6.0).  

Clicking '+'/'-' will add/remove argument ports.

***
### Input Ports:
**Start** - execution entry.  
**Format** (*type: string*) - composite format string.  
**Arg0-ArgN** (*type: object*) - object collection.  
***
### Output Ports:
**Done** - execution exit.   
**Result** (*type: string*) - A copy of **Format** in which the format items have been replaced by the string representation of the corresponding objects in args.