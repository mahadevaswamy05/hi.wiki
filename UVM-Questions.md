1. How to get the values inside the interface and module file by using the config_db get method.
- So it's difficult to config_db the db get method inside the Interface/Module files So using the below method you can get the config_db values inside the interface files.
- One important point here is that when you are writing the config_db set method you should set the null or root 

```systemverilog
  uvm_config_db#(Axi4LiteMasterWriteAgentConfig)::set(uvm_root::get(), "*", "Axi4LiteMasterWriteAgentConfig",axi4LiteMasterWriteAgentConfig);
    `uvm_info(get_type_name(), $sformatf("\nAXI4LITE_MASTER_WRITE_AGENT_CONFIG\n%s",
                 axi4LiteMasterWriteAgentConfig.sprint()),UVM_LOW);  
```
Config_db get method. 

```systemverilog
 initial begin
    start_of_simulation_ph.wait_for_state(UVM_PHASE_STARTED);

    if(!uvm_config_db#(Axi4LiteMasterWriteAgentConfig)::get(null, "*", "Axi4LiteMasterWriteAgentConfig",axi4LiteMasterWriteAgentConfig)) begin
    `uvm_fatal("FATAL_WRITEMASTER_ASSERTION_CANNOT_GET","cannot get() axi4LiteMasterWriteAgentConfig");

    end
```
And also see the picture below for more methods. 
![image](https://github.com/user-attachments/assets/db0c7259-381d-4801-9f56-4f36fc793e22)  
---  
2. 
