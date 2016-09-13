Welcome to the Ryuretic RAP wiki!

Ryuretic is a modular, domain specific, programming language designed to augment the RYU controller platform with additional abstraction making it easier for network operators to design and implement network applications. The primary objects used in Ryuretic consist of the packet (pkt), match fields (fields), and desired operations or actions (ops). All events in Ryuretic are converted into a pkt object. From this object, users can extract desired header fields for evaluation (e.g., pkt['srcip'], pkt['inport'], pkt['srcmac'], pkt['dstmac'], etc.). Users can then match on specific packet characteristics, which they can indicate in the fields object. Along with the fields object, users must also include what action they want to perform (e.g., drop, mirror, redirect, fwd, craft) within the ops object. Together, fields and ops provide the Ryuretic backend with the information it needs to handle current and future packets. 

In order to duplicate this research, follow these [setup procedures](https://github.com/Ryuretic/RAP/wiki/Setup). 

Once installed, follow these instructions to run the Rogue Access Point Experiments.

    Open two terminals:    
    In terminal 1:     
        $ cd ryu    
        $ PYTHONPATH=. ./bin/ryu-manager ryu/app/Ryuretic/Ryuretic_Intf_v5.py   

    In terminal 2:    
        $ cd mininet-wifi/Ryuretic    
        $ sudo python RapTestBedTopo.py    


    Once the topology completes in terminal 2,     
        $xterm h1 h1 h1 h1 sta4    

    In the new terminals, run the following programs:    
        First h1:  $ sudo webserver2.py     
                  (starts the lighttpd web server and the Bind9 DNS server)       
        Second h1: $ sudo ICMP_Listener.py     
                  (Listens for communications from the RYU controller)    
        Third h1:  $ sudo ICMP_Send.py     
                  (Choose option 1 to pass Trusted Agent information to Controller)    
        Fourth h1: $ sudo ICMP_Revocation.py 
                  (Sends Revocations and test results to the controller)    
        
        For  sta4: $ firefox choose a web site






(This page is still being developed)


