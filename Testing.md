## Testing 

iperf

    mininet-wifi> iperf h1 h2    
    *** Iperf: testing TCP bandwidth between h1 and h2     
    *** Results: ['5.99 Mbits/sec', '6.88 Mbits/sec']    

  Or

    mininet> xterm h1    
    mininet> xterm h2    
    Node: h1(1) (root):    

    root@ryu-vm:~# iperf -s -u -i 1 -p 5001    
    ...    
    Node: h1(2) (root):    

    root@ryu-vm:~# iperf -s -u -i 1 -p 5002    
    ...    
    Node: h2(1) (root):    

    root@ryu-vm:~# iperf -c 10.0.0.1 -p 5001 -u -b 1M    
    ...    
    Node: h2(2) (root):    

    root@ryu-vm:~# iperf -c 10.0.0.1 -p 5002 -u -b 1M    
    ...    

pingall

    mininet-wifi>pingall
    ...     
    ** Results: 10% dropped (162/182 received)    

cbench

    mininet-wifi> s0 cbench   
    20:55:57.307 16  switches: flows/sec:  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0   total = 0.000000 per ms     
    20:55:58.409 16  switches: flows/sec:  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0   total = 0.000000 per ms     
    20:55:59.509 16  switches: flows/sec:  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0   total = 0.000000 per ms     
    20:56:00.612 16  switches: flows/sec:  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0   total = 0.000000 per ms     
    RESULT: 16 switches 15 tests min/max/avg/stdev = 0.00/0.00/0.00/0.00 responses/s    
    mininet-wifi>     

   
    

   


