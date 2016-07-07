## Running Ryuretic

#### Note: The Ryuretic controller should be started prior to starting the Mininet-WiFi topology. 

To run the Ryuretic Program, open a new terminal and enter the following commands:  

    ~$ cd ryu
    ryu~$ PYTHONPATH=. ./bin/ryu-manager ryu/app/Ryuretic/Ryuretic_Intf.py

If the following is seen, then the program should be working properly. 

    loading app ryu/app/Ryuretic/Ryuretic_Intf.py    
    loading app ryu.controller.ofp_handler    
    instantiating app ryu/app/Ryuretic/Ryuretic_Intf.py of Ryuretic_coupler    
    instantiating app ryu.controller.ofp_handler of OFPHandler    
    Received Switch features    

Now, in the other terminal, follow the instructions for running mininet-wifi and run RapTestBedTopo.py. The following should appear in the controller terminal as the topology builds and starts. 

    Received Switch features    
    None    
    handle eth    
    default Field_Ops called    
    loading fields    
    Loading ops    
    None    
    handle eth    
    default Field_Ops called    
    loading fields    
    Loading ops    
    None    
    handle eth    
    default Field_Ops called    
    loading fields    
    Loading ops    
    ...
    ...


The controller should now be running as a simple mac-learning switch. 



