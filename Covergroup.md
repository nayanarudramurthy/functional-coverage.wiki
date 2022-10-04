In system verilog covergroup is a user-defined type that encapsulates the specifications of coverage model. It must be instantiated for it to collect data. This is similar to a class, they can be defined once and instantiated multiple times at different places using `new` function.  

The coverage model is defined using the covergroup construct and it contains cover points, options, formal arguments, and an optional trigger.     
  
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

The functional coverage has two major parts they are data values that are sampled and the time at which they are sampled. When new values are generated, testbench triggers the cover group. This triggering can be done directly by using the pre-defined `sample` function.   
We generally use the sample function to trigger the coverage group explicitly. If we don't sample this cover group then functional coverage will term it as zero functions covered. 

Covergroup can be defined in either a package, module, program, interface, or class. It can sample any visible variables or signals in the design.    

**Covergroup defined inside a module:-**  

When we define a cover group inside a module it is easy to access data values and the covergroup. To execute cover group we need to create an object using `new` function and has to trigger it using `sample` function.  

Usual way for creating an object is instantiating cover group with instance_name generally called as handle. For a particular handle an object is created using new function and this cover group can be called as many times by using the handle.   

When we define the cover group inside module there is no need to instantiate, instead we can use the covergroup_name to execute the respective cover groups. 

**Example:**  

        module tb;  
           type var;  
   
           covergroup covergroup_name;  
                      label : coverpoint var;  
            endgroup   

           initial begin  
           covergroup_name = new();  
  
        endclass   


---------------------------------------------------------------------------------------------------------------------------------------  

**Covergroup defined inside a class:-**  

A cover group inside a class can sample variables in that class as well as data values from embedded objects. If the covergroup is defined in a class, it is known as the embedded cover group. In this case, we do not make a separate name when we construct it; instead, we just use the original cover group name 

Example :  

    class pack;  
        data_type var;  
   
       covergroup covergroup_instantiate;   
          label: coverpoint var; 
       endgroup   
 
    endclass    

Here var refers to the name of the variable and it can be of any datatype. Inside a class we areCoverpoint must be always declared inside the covergroup block.   

Covergroup outside class. 
 
    covergroup cov_grp;   
        cov_p1: coverpoint a;   
    endgroup    
--------------------------------------------------------------------------------------------------------------------------------------------------  
**Covergroup defined outside class and module :-**   

when we are defining covergroup outside module and class we need to instantiate cover group with a handle name. With the use of this handle an object can be craeted 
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
  
                          
