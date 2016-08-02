Welcome to the Ryuretic RAP wiki!

Ryuretic is a modular, domain specific, programming language designed to augment the RYU controller platform with additional abstraction making it easier for network operators to design and implement network applications. The primary objects used in Ryuretic consist of the packet (pkt), match fields (fields), and desired operations or actions (ops). All events in Ryuretic are converted into a pkt object. From this object, users can extract desired header fields for evaluation (e.g., pkt['srcip'], pkt['inport'], pkt['srcmac'], pkt['dstmac'], etc.). Users can then match on specific packet characteristics, which they can indicate in the fields object. Along with the fields object, users must also include what action they want to perform (e.g., drop, mirror, redirect, fwd, craft) within the ops object. Together, fields and ops provide the Ryuretic backend with the information it needs to handle current and future packets. 

In order to duplicate this research, the following applications must be installed to the SDN Hub VM: 

**Install**: gedit, idle, lighttpd, nmap, python_scapy, netifaces, php5-cgi
Install: netifaces (sudo pip install netifaces)

sudo apt-get install lighttpd 

(This page is still being developed)


