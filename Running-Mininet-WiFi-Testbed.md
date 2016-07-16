# Running Testbed

    ~$ cd mininet-wifi    
    mininet-wifi~$ sudo python Ryuretic/RapTestBedTopo.py    
        
    *** Creating nodes
    *** Adding Link
    Associating sta1 to ap1   
    Associating sta2 to ap1    
    Associating sta3 to ap1    
    Associating sta4 to ap3    
    Associating sta5 to ap3    
    Associating sta6 to ap3    
    *** Running CLI    
    *** Starting CLI:    
    mininet-wifi> nodes    
    available nodes are: 
    ap1 ap3 c0 c1 h1 h2 h3 h4 h5 h6 nat nat1 s0 sta1 sta2 sta3 sta4 sta5 sta6    
    mininet-wifi> net    
    sta1 sta1-wlan0:None    
    sta2 sta2-wlan0:None    
    sta3 sta3-wlan0:None    
    sta4 sta4-wlan0:None    
    sta5 sta5-wlan0:None    
    sta6 sta6-wlan0:None    
    h1 h1-eth0:s0-eth2    
    h2 h2-eth0:s0-eth3 h2-eth1:s0-eth4    
    h3 h3-eth0:s0-eth5    
    h4 h4-eth0:s0-eth6    
    h5 h5-eth0:s0-eth7    
    h6 h6-eth0:s0-eth8    
    nat nat-eth0:s0-eth9    
    nat1 nat1-eth0:s0-eth10 nat1-eth1:ap3-eth1    
    s0 lo:  s0-eth1:ap1-eth1 s0-eth2:h1-eth0 s0-eth3:h2-eth0 s0-eth4:h2-eth1 s0-eth5:h3-eth0 s0-eth6:h4-eth0 s0-eth7:h5-eth0 s0-eth8:h6-eth0 s0-eth9:nat-eth0 s0-eth10:nat1-eth0    
    ap1 ap1-wlan0:None ap1-eth1:s0-eth1    
    ap3 ap3-wlan0:None ap3-eth1:nat1-eth1    
    c0    
    c1    
    mininet-wifi>    


To verify link parameters try:     
    sta1 tc qdisc    
