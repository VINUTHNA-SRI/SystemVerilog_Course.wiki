## WHAT
Semaphore is a built-in class which is provided in the built-in std package of System Verilog.

## HOW
Now we'll discuss how to use semaphores in system Verilog.
  
**Syntax:**  
`semaphore semaphore_name;`  
 
### Methods:    
There are 4 main methods that we use from semaphore class.  
**.** new()  
**.** get()  
**.** put()  
**.** try_get()  

#### new() 
This method is used to create a semaphore with particular number of keys.  
`semaphore_name=new(n);`  
Here, n is an integer.  
By default, n=0.
If a semaphore is not created properly it returns null.  
The below example is 

  




## WHEN
Semaphores are basically used when multiple threads or processes are trying to access the same resource. To avoid the conflict of actions caused by those threads or processes while working concurrently, semaphores enables only one thread/process to access the resource and keep the others in hold. And, whenever the action of one thread/process is done, the others get the access to the resource.   