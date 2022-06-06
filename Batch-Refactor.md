You can run multiple refactor graphs synchronously in the order that they are located in Refactor Graphs panel:  
![image](https://user-images.githubusercontent.com/49317353/172227232-afc20e19-0d2c-42e1-a5c7-d416b535279c.png)

You can exclude/include individual graphs by clicking the power icon within each graph entry, it's title will display as [Disabled] if it's excluded from batch refactor:  
![image](https://user-images.githubusercontent.com/49317353/172227626-1abbd34c-930e-40e1-bb52-a6600ae8c229.png)

You can change order of graph entries by dragging and dropping each entry within Refactor Graphs panel.  
![image](https://user-images.githubusercontent.com/49317353/172229537-55668a4a-599d-4e5c-b470-94bebe692918.png)

## Modifying [Simple Replace Tutorial](https://github.com/cpgames/RefactorGraph/wiki/Simple-Replace-Tutorial) to use Batch Refactor

You can break up the original graph from the tutorial into two separate smaller graphs instead:  
1. Graph1 (replaces "dog" with "cat")  
![image](https://user-images.githubusercontent.com/49317353/172248422-c3bd2c32-0338-48e2-bc64-880b484317ff.png)  
2. Graph2 (replaces "Dog" with "Cat")  
![image](https://user-images.githubusercontent.com/49317353/172248591-fde1fd48-74c3-439e-99de-0ee29af8d31a.png)  
3. Now running Batch Refactor on these two graphs will perform identical changes as with more complex graph from the tutorial.  
![image](https://user-images.githubusercontent.com/49317353/172226347-550d6ead-68d6-4c66-a34a-6f66a627129e.png)