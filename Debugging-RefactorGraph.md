Before running refactor graph it's often useful to make sure that it captures the correct data. The best route to achieve this is with **Print** node.

Example of printing all function call names:  
![image](https://user-images.githubusercontent.com/49317353/179156928-a514e071-7620-45cd-9cf1-698f791462ba.png)

You can further combine **StringFormat** node with print node to get more details:  
![image](https://user-images.githubusercontent.com/49317353/179163553-a5e2efde-2bf5-41fd-980e-fe8bd912e73d.png)  
(Note usage of **Bus** node to print "******" after each function call for easier reading)