A cover group is similar to a class, define it once and then instantiate it one or more times. It contains cover points, options, formal arguments, and an optional trigger.   
Covergroup is a user-defined type that encapsulates the specifications of coverage model. Coverage model is defined using covergroup construct.    
A cover group can be defined in a program, module, or class. If the cover group is defined in a class, it is known as an _embedded covergroup_.    

Each covergroup specification can include,

* A clocking event that synchronizes the sampling of coverage points.  
* A set of coverage points.  
* Cross coverage between coverage points.  
* Optional formal arguments.   
* Coverage option.   

Example-  
    
    class pack;
       rand bit [[2:0] abc;  

      covergroup cg;  
          ....
      endgroup  
    endclass  


Here variable abc is mentioned as coverpoint and c1 is the name given to coverpoint. Coverpoint must be declared inside the covergroup block. 


**Triggering a cover group**
 
2 major parts of the functional coverage are the sampled data values and the time when they are sampled. When new values are ready, your testbench triggers the covergroup.   
    Two ways to trigger coverage collection:-   
   1.  It can be done directly with the `sample `function.   
   2.  Mention the `event `at which the covergroup should be sampled.   
Use sample if you want to explicitly trigger coverage from procedural code. The coverage event can use a @ to block on signals or events.   


**Conditional Coverage**   
* Use `iff` keyword to add condition to the coverpoint.  
   The most common reason for doing so is to turn off coverage during reset so that stray triggers are ignored.   

* Use the `start `and `stop `functions to control individual instances of cover groups
   
      
  
                          iugdlisk
                               keihdpihnik
                           ned
                            end

