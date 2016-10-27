## Log:

October 2016: Completed project. 

1. Modify /home/ubuntu/mininet-wif/Ryuretic/Ryuretic_Intf.py to send a test message to the trusted agent using format: (keyID, MAC, port, checkme, flag).            
2. Modify trusted agent listener /home/ubuntu/mininet-wif/Ryuretic/ICMP_Listener.py to receive test notifications and populate a test table (RapTestTable.txt).      
3. Modify /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to query RapTestTable.txt to extract keyID for hosts being tested.     
4. Modify /home/ubuntu/mininet-wif/Ryuretic/ICMP_Revocation.py to notify controller whether host has matching local and remote IPs. If not, then host failed and port is blocked by controller.       
5. Modify /var/www/gci-bin/process_data.py and /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to query /var/www/cgi_bin/RapTestTable.py to obtain keyID for received packets.       
6. Need to address the reset of keyID for the controller. This could be a problem if the controller resets as keyIDs could be reused.       
7. Need to add Icmp_Redirect(self,pkt) methods to Ryuretic_Intf.py      


12 Sep 16: Now adding web interface to python code for the policy transition framework. Created process.py. Once a host moves from 'test' to 'deny', the new feature allow the user to enter a passkey to regain their privileges. Removed other bugs. The process consistently moves from flagged packet, to TA test, to deny and different page rendered. The process.py file had an error in the header that wasn't showing up. Just fixed that. 


9 Sep 16: Big push and editing of Ryuretic.py, Ryuretic_Intf.py, data_process.py, ClientTable_Handler.py, ICMP_Revocation.py, ICMP_Listen.py, ICMP_Send.py. Currently, the host flagged for test is redirected to the TA. A DNS server provides DNS requests to also stir the host to the trusted agent. The changes update_TA method in Ryuretic_Intf_v5.py and changes to the ICMP_* files use additional information to indicate whether a host's status must be loaded, edited, or deleted. Using RapTable to hold test results for hosts. ClientTable is used to hold the status of each host. Committed current files to GitHub at 22:20.  

7 Sep 16: Added SSL capability to the lighttpd web server. Using instructions from https://redmine.lighttpd.net/projects/1/wiki/HowToSimpleSSL. This appears to have fixed my port 443 error; however, firefox still recognizes that the certificate being used is self-signed. However, if the user simply types in www.google.com, they will be redirected to the trusted agent. 

First create the openssl cert lighttpd.pem

    $ cd /etc/lighttpd/
    $ sudo mkdir certs
    $ sudo openssl req -new -x509 -keyout lighttpd.pem -out lighttpd.pem -days 365 -nodes

    $ Country Name (2 letter code) [AU]:us
    $ State or Province Name (full name) [Some-State]:GA
    $ Locality Name (eg, city) []:Marietta
    $ Organization Name (eg, company) [Internet Widgits Pty Ltd]:Ryuretic
    $ Organizational Unit Name (eg, section) []:'.'
    $ Common Name (e.g. server FQDN or YOUR name) []:TrustedAgent
    $ Email Address []:ryuretic1@gmail.com

    $ sudo chmod 400 lighttpd.pem

Then edit /etc/lighttpd/lighttpd.conf and add:

    $SERVER["socket"] == ":443" {
      ssl.engine = "enable" 
      ssl.pemfile = "/etc/lighttpd/certs/lighttpd.pem" 
    }


5 Sep 16: Ryuretic_Intf_v4.py is successfully forwarding designated hosts to the trusted agent and the Trusted Agent is correctly handling DNS and TCP requests. Port 443 traffic still needs work. This exposed another bug. The PHP script in index.php captures the clients IP address, but it also captures every other IP address seen by the browser. This forced me to modify the index.php script to first target the correct IP address assigned to the client and then find the MAC address associated with that IP. The new [index.php](https://github.com/Ryuretic/RAP/wiki/Index.php/_edit) file is now uploaded. 
Also, modified the [Process_data.py](https://github.com/Ryuretic/RAP/wiki/Process_data.py) file to handle new input from index.php. 

3 Sep 16: Added an additional update to Ryuretic.py to make the 'mod' more versatile. It can now modify srcmac, dstmac, srcip, dstip, srcport, and dstport. Additionally, the mod feature also allows the user to redirect the flow to another outport. I needed this to handle packets from flagged hosts. 

    elif ops['op'] == 'mod':
        print "Modifying pkt"
        actions.append(parser.OFPActionSetField(eth_src=fields['srcmac']))
        actions.append(parser.OFPActionSetField(ipv4_src=fields['srcip']))
        actions.append(parser.OFPActionSetField(eth_dst=fields['dstmac']))
        actions.append(parser.OFPActionSetField(ipv4_dst=fields['dstip']))
        if fields['srcport'] != None:
                actions.append(parser.OFPActionSetField(ipv4_dst=fields['srcport']))
        if fields['dstport'] != None:
                actions.append(parser.OFPActionSetField(ipv4_dst=fields['dstport']))
        if ops['newport'] != None:
                actions.append(parser.OFPActionOutput(ops['newport']))
        else:
                out_port = self.switch.handle_pkt(pkt)
                actions.append(parser.OFPActionOutput(out_port))
 

2 Sep 16: Added configuration for DSN server file. See [Bind9 DNS Configurations](https://github.com/Ryuretic/RAP/wiki/Bind9-DNS-Config). Modified the Ryuretic.py file to include a new feature. The feature is 'mod' for modification. Now Ryuretic supports the following features [fwd, mod, drop, redir, mir, craft]. I had been attempting to use craft to modify my packets. However, this task was daunting when all that was needed was to change a src ip address. This feature is allowing me to properly spoof packets from my TA, so that the TCP Syn-ack comes from the IP and Port that the NAT (RAP) is expecting it from.  Now traffic is properly handled for HTTP and IP traffic, but HTTPs is still unsuccessful. I may have to add HTTPS to my code. Next is to add srcport and dstport modification capability. 

    elif ops['op'] == 'mod':
        print "Modifying pkt"
        actions.append(parser.OFPActionSetField(eth_src=fields['srcmac']))
        actions.append(parser.OFPActionSetField(ipv4_src=fields['srcip']))
        actions.append(parser.OFPActionSetField(eth_dst=fields['dstmac']))
        actions.append(parser.OFPActionSetField(ipv4_dst=fields['dstip']))
        out_port = self.switch.handle_pkt(pkt)
        actions.append(parser.OFPActionOutput(out_port))

1 Sep 16: Attempting to set up a DNS server to handle the DNS queries provided by my web browser. Hoping to provide a recursive query to the redirected host. Considering [bind9](https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-a-caching-or-forwarding-dns-server-on-ubuntu-14-04). DNS server was successfully installed. Now, I plan to undo the ARP poisoning code and simply redirect traffic from my test-host to the trusted agent. One of the problems is that the NAT does not accept responses from my DNS when it requests on IP and a different IP responds. Looking to spoof that field for the DNS Reply. Commands to start, monitor, and stop the DNS server: 

* sudo service bind9 stop
* sudo tail -f /var/log/syslog
* sudo service bind9 restart

The restart and stop commands were added to the webServer.py file to start and stop the DNS server along with the web server. 

31 Aug 16: Installed geany scite and kate editors. Still struggling with DNS request and port 443 traffic. My web server isn't responding to those. Tried running a script suggested on [FakeDNS](https://zeltser.com/fake-dns-tools-for-malware-analysis/), [FakeDNS.py](http://code.activestate.com/recipes/491264-mini-fake-dns-server/) to respond to DNS queries, but still not successful with rendering web page to Firefox. I continually see an ICMP port not available error on wireshark. 

30 Aug 16: Unable to resolve the bugs created in Ryuretic_Intf_v1.py. Decided to remove a lot of content and start over with Ryuretic_Intf_v2.py. This version is currently redirecting TCP flows to the Trusted Agent, but a minute or so has to occur between accesses for the process to duplicate with another web rendering. Otherwise, the page fails to resolve. Current process for running experiment:

* Open two terminals
* In terminal one:
    * cd ryu
    * PYTHONPATH=. ./bin/ryu-manager ryu/app/Ryuretic/Ryuretic_Intf_v2.py
* In Terminal two: 
    * cd mininet-wifi/Ryuretic
    * sudo python RapTestBedTopo.py 
    * xterm h1 h1 h1 sta4 
* In xterm h1 one: sudo python webserver.py (activates the trusted agent web server)
* In xterm h1 two: sudo python ICMP_Listen.py (Prepares simple ICMP Listening server)
* In xterm h1 trhee: sudo python ICMP_Send.py (choose option 1, sends TA network details to Controller)
* In xterm sta4: firefox www.google.com (page should be rendered by Trusted Agent instead of Google)

The webserver.py script appears to be enabling port forwarding and acting as a man-in-the-middle. Need to disable this feature. 

29 Aug 16: Continued work on Ryuretic_Intf.py. Currently, the algorithm for transferring a flagged host to the Trusted Agent works on its first try, but ceases to function afterwards. Need to tweak the code. 

26 Aug 16: Modified the Ryuretic_Intf.py file to flag the NAT1 IP. One issue is that the station is able to successfully ARP for a desired web site prior to being flagged for it's TCP traffic. Curl works as expected, but attempting firefox www.google.com creates a DNS issue (repeated sends). DNS is handled through UDP, so added an additional ARP after DNS to drive the browser to our trusted agent. Just added code to force controller to flag the RAP and force all TCP traffic to the trusted agent. Somehow created an error for TCP display. 

24 Aug 16: Installed notepadqq for linux. Just followed [instructions](http://notepadqq.altervista.org/wp/download/). 
 
23 Aug 16: Currently working to implement methods in Ryuretic_Intf to flag h1 (test) and initiate redirect of its traffic to the trusted agent. 

22 Aug 16: Communication between controller and TA established. Communication test performed with ICMP_Send.py, ICMP_Listen.py and Ryuretic_Intf.py. Within Ryuretic_Intf the following methods must be added and called. First is respond_to_arp(self,pkt). This method provides an ARP response to the trusted agent when is runs ICMP_Send.py. Next is respond_to_ping(self.pkt). This method responds to the initialization request from ICMP_Send.py by appending 'a'(for acknowledged to the action and keyID values contained in the string received from the trusted agent. The method then crafts a packet and sends it to the trusted agent. Then, ICMP_Listen.py catches the arriving packet and displays its contents. 

20 Aug 16: Working with ../mininet-wifi/Ryuretic/ICMP_Listener.py and ../Ryuretic_intf.py to establish test notification. Controller IP is set to 192.168.0.40; controller MAC is ca:ca:ca:ad:ad:ad. Methods added to Ryuretic_Intf include notify_TA(self, pkt,status), update_TA(self,pkt, keyID, status), and respond_to_ping(self,pkt). I am currently using ICMP packets to communicate between the trusted agent and the controller. Together these methods craft a packet intended for the Trusted Agent. Still not sure if I want to implement separate tables: one for maintaining policies, and one for maintaining tests. TBD. Also, had to begin work with ../mininet-wifi/Ryuretic/ICMP_Send.py to ensure the controller receives an ICMP packet to annotate the Trusted Agent's packet information (ip, mac,port,proto, etc). 
  
19 Aug 16: Completed code in /var/www/cgi-bin/process_data.py and /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to take the mac, local IP, and remote IP provided by /var/www/index.php and load the keyID and match status for the client into /var/www/cgi-bin/RapTable.txt (new method called load_ip_match(self,keyID,match)). Still need to build the query for extracting the keyID from the ClientTable.text file. Created RapTable.txt file to store fields keyID and match. The process_data.py required a sudo chmod 705 process_data.py command be entered to allow its execution. RapTable.txt received a chmod 777.     

18 Aug 16: Completed code in /var/www/index.php to automatically capture user's mac, local IP, and remote IP and pass it to /var/www/cgi-bin/process_data.py via form. The process_data.py code was also adjusted to display HTML containing the user's mac, local IP, remote IP, and match status. Figured out how to save local IP to JavaScript variables using webRTC. Questions and answers are on [stackoverflow](http://stackoverflow.com/questions/39003660/how-to-save-a-users-ip-address-to-javascript-variables-when-using-webrtc/39005502#39005502). Modified /etc/lighttpd/lighttpd.conf to include cgi. Installed Brackets to make working with PHP and JavaScript files easier.   

4 Aug 16: Completed Build and test of lighttpd web server: /home/ubuntu/mininet-wifi/Ryuretic/webServer.py. Modified the /etc/lighttpd/lighttpd.conf file to display the index.php file first and to enable cgi for python scripts.     

16 Jul 16: Completed test file that runs on all hosts and base stations to generate curl requests to various web pages - /home/ubuntu/mininet-wifi/Ryuretic/tcp_curl.py.    

15 Jul 16: Completed Build of test bed topology, which utilizes the new mininet-wifi architecture: /home/ubuntu/mininet-wifi/Ryuretic/RapTestBedTopo.py

      


