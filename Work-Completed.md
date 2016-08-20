## Future Plans:    
1. Modify /home/ubuntu/mininet-wif/Ryuretic/Ryuretic_Intf.py to send a test message to the trusted agent using format: (keyID, MAC, port, checkme, flag).    
2. Modify trusted agent listener /home/ubuntu/mininet-wif/Ryuretic/ICMP_Listener.py to receive test notifications and populate a test table (RapTestTable.txt).     
3. Modify /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to query RapTestTable.txt to extract keyID for hosts being tested.    
4. Modify /home/ubuntu/mininet-wif/Ryuretic/ICMP_Revocation.py to notify controller whether host has matching local and remote IPs. If not, then host failed and port is blocked by controller
5. Modify /var/www/gci-bin/process_data.py and /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to query /var/www/cgi_bin/RapTestTable.py to obtain keyID for received packets.     
6. Need to address the reset of keyID for the controller. This could be a problem if the controller resets as keyIDs could be reused. 
   

## Log: 
20 Aug 16: Working with ../mininet-wifi/Ryuretic/ICMP_Listener.py and ../Ryuretic_intf.py to establish test notification. Controller IP is set to 192.168.0.40; controller MAC is ca:ca:ca:ad:ad:ad. Methods added to Ryuretic_Intf include notify_TA(self, pkt,status), update_TA(self,pkt, keyID, status), and respond_to_ping(self,pkt). I am currently using ICMP packets to communicate between the trusted agent and the controller. Together these methods craft a packet intended for the Trusted Agent. Still not sure if I want to implement separate tables: one for maintaining policies, and one for maintaining tests. TBD. Also, had to begin work with ../mininet-wifi/Ryuretic/ICMP_Send.py to ensure the controller receives an ICMP packet to annotate the Trusted Agent's packet information (ip, mac,port,proto, etc). 
  
19 Aug 16: Completed code in /var/www/cgi-bin/process_data.py and /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to take the mac, local IP, and remote IP provided by /var/www/index.php and load the keyID and match status for the client into /var/www/cgi-bin/RapTable.txt (new method called load_ip_match(self,keyID,match)). Still need to build the query for extracting the keyID from the ClientTable.text file. Created RapTable.txt file to store fields keyID and match. The process_data.py required a sudo chmod 705 process_data.py command be entered to allow its execution. RapTable.txt received a chmod 777.     

18 Aug 16: Completed code in /var/www/index.php to automatically capture user's mac, local IP, and remote IP and pass it to /var/www/cgi-bin/process_data.py via form. The process_data.py code was also adjusted to display HTML containing the user's mac, local IP, remote IP, and match status. Figured out how to save local IP to JavaScript variables using webRTC. Questions and answers are on [stackoverflow](http://stackoverflow.com/questions/39003660/how-to-save-a-users-ip-address-to-javascript-variables-when-using-webrtc/39005502#39005502). Modified /etc/lighttpd/lighttpd.conf to include cgi. Installed Brackets to make working with PHP and JavaScript files easier.   

4 Aug 16: Completed Build and test of lighttpd web server: /home/ubuntu/mininet-wifi/Ryuretic/webServer.py. Modified the /etc/lighttpd/lighttpd.conf file to display the index.php file first and to enable cgi for python scripts.     

16 Jul 16: Completed test file that runs on all hosts and base stations to generate curl requests to various web pages - /home/ubuntu/mininet-wifi/Ryuretic/tcp_curl.py.    

15 Jul 16: Completed Build of test bed topology, which utilizes the new mininet-wifi architecture: /home/ubuntu/mininet-wifi/Ryuretic/RapTestBedTopo.py

      


