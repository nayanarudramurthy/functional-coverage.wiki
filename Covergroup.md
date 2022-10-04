In system verilog covergroup is a user-defined type that encapsulates the specifications of coverage model. It must be instantiated for it to collect data. This is similar to class, they can be defined once and instantiated multiple times at different places using `new` function.  

Coverage model is defined using covergroup construct and it contains cover points, options, formal arguments, and an optional trigger.     
  
* **Syntax:-**  

      covergroup covergroup_name;    
           label 1: coverpoint var1;  
            ....    
           label n: coverpoint var n;  
       endgroup      
     

Each covergroup specification can include,

* A clocking event that synchronizes the sampling of coverage points.  
* A set of coverage points.  
* Cross coverage between coverage points.  
* Optional formal arguments.   
* Coverage option.   

Example-  
    
Covergroup inside class.   
A cover group can be defined in a program, module, or class. If the cover group is defined in a class, it is known as an _embedded covergroup_.
   
    class pack;  
       rand bit [[2:0] abc;   
       covergroup CG;   
           c1: coverpoint abc; 
       endgroup  
    endclass    

Here variable abc is mentioned as coverpoint and c1 is the name given to coverpoint. Coverpoint must be declared inside the covergroup block.   

Covergroup outside class. 
 
    covergroup cov_grp;   
        cov_p1: coverpoint a;   
    endgroup    




**Triggering a cover group**
 
2 major parts of the functional coverage are the sampled data values and the time when they are sampled. When new values are ready, your testbench triggers the covergroup.   
    Two ways to trigger coverage collection:-   
   1.  It can be done directly with the `sample` function.   

      covergroup cg @(posedge clk)
         coverpoint mode;  
      endgroup

   2.  Mention the `event `at which the covergroup should be sampled.   
Use sample if you want to explicitly trigger coverage from procedural code. The coverage event can use a @ to block on signals or events.  

      covergroup cgrp @ e; // e is an event name
        c1: coverpoint a;
      endgroup    


**Conditional Coverage**   
* Use `iff` keyword to add condition to the coverpoint.  
   The most common reason for doing so is to turn off coverage during reset so that stray triggers are ignored.   
       
      covergroup c1;  
          coverpoint mode iff (!_if.reset){ //bins for mode}  
      endgroup

* Use the `start `and `stop `functions to control individual instances of cover groups
 
      Covgrp cg = new;   
      initial begin  
          #1_if.reset = 0;    
          cg.stop();   
          #10_if.reset = 1;    
          cg.start();  
      end  
  
                          
