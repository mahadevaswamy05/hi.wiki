uvm component configuration:  
  
we can do the configuration for the components objects and virtual interface.  
its global scope mechanical.  
UVM_config_db is a parameterized class like data base.  


uvm_component class in the build_phase() method retrieves the configuration settings for a component instance. The following 2 static functions help in setting and getting the values to any component of the hierarchy.

**set method**
uvm_config_db #(int)::set(null,"*","k",10);   
//k is set with 10 as an integer datatype value for all uvm component hierarchies; set function is of void type, doesn't return anything

**get method**
uvm_config_db #(int)::get(null,"","k",i);  
//value of "k" as 10 gets returned to the local integer type variable "i" in the particular uvm component where this get function is called.

The configuration settings in a higher scope take the precedence over the ones in the lower scope as build_phase follows the top to down approach.