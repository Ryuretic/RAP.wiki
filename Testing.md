## Testing 

iperf

    mininet-wifi> iperf h1 h2    
    *** Iperf: testing TCP bandwidth between h1 and h2     
    *** Results: ['5.99 Mbits/sec', '6.88 Mbits/sec']    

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

   
    

   


