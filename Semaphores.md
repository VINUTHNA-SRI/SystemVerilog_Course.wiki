
Semaphore is a built-in class which is provided in the built-in std package of System Verilog.   
In an analogy, semaphore can be understood as a bike rentals shop from where we can use bikes(keys) and the other person(thread/process) can only use the bikes if they are available. And they(thread/process) should wait till the previous bikes are returned.


Now we'll see how to use semaphores in System Verilog.
  
**Syntax:**  

`semaphore semaphore_name;`  
 
## Methods    
There are 4 main methods that we use in semaphore class.  
**.** new()  
**.** get()  
**.** put()  
**.** try_get()  

### ->new() 
This method is used to create a semaphore with particular number of keys.  

`semaphore_name=new(n);`  
  
Here, key count(i.e., n) is an integer.  
By default, n=0.  
If a semaphore is not created properly it returns null.  

> Key count is the value that is initially given to the semaphore. If wanted, one can also increase the keys in semaphore by putting more keys (using put() method) into semaphore than the removed number of keys.  
  

### ->get()
get() is used to get specified number of keys from the semaphore.  

`semaphore_name.get(m);`  

By default, m=1.  

> If the keys are not available for a thread/process(i.e., if any other thread/process is using the keys of semaphore), it will wait till the keys get back to the semaphore and then executes it's action. 

### ->put()  
This method is used to return it's keys to the semaphore.

`semaphore_name.put(k);`

By default, k=1.  

### ->try_get()
This method is also used to get specified number of keys from the semaphore. But unlike get() method, if keys are unavailable it will not wait and returns 0 and the next step executes.

`semaphore_name.try_get(l);`  

By default, l=1. 
 

## Usage    
Semaphores are basically used when multiple threads or processes are trying to access the same resource. To avoid the conflict of actions caused by those threads or processes while working concurrently, semaphores enables only one thread/process to access the resource and keep the others in hold. And, whenever the action of one thread/process is done, the others get the access to the resource.  

## Examples

**->** Below is the example of how to create a handle of semaphore and keys in it and how to get and put keys into the semaphore using the above mentioned methods. 
 
**GitHub lab code link:** https://github.com/VINUTHNA-SRI/SV_Codes/blob/master/semaphore_trial.sv  
**GitHub lab output link:** https://github.com/VINUTHNA-SRI/SV_Codes/blob/master/semaphore_trial.log  

**->** In the below example we try to find what would happen if a process returns only some of the keys it procured and put the remaining later.

```
initial begin
  $display("@%0d ns In first initial block", $time);
  sem.get(4);
  $display("@%0d ns Block 1:Accessing 4 keys from semaphore", $time);
  #5;
  sem.put(2);
  $display("@%0d ns Block 1:Done using 2 keys", $time);
  #20;
  $display("@%0d ns Block 1:Done using the other 2 keys", $time);
end
```
`        Fig 1. Process accessing only few of the total keys created in semaphore   `

**GitHub lab code link:** https://github.com/VINUTHNA-SRI/SV_Codes/blob/master/semaphore_trial1.sv  
**GitHub lab output link:** https://github.com/VINUTHNA-SRI/SV_Codes/blob/master/semaphore_trial1.log  

**->** This example helps in understanding how to use try_get() method and what makes it different from get() method.  

**GitHub lab code link:** https://github.com/Nitish1371/IPC/blob/main/semaphore/semaphore_example2/sema_exam2.sv  
**GitHub lab output link:** https://github.com/Nitish1371/IPC/blob/main/semaphore/semaphore_example2/transcript  


 

 



  
 

  





  




  