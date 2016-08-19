## Future Plans:    
1. Modify /home/ubuntu/mininet-wif/Ryuretic/Ryuretic_Intf.py to send a test message to the trusted agent using format: (keyID, MAC, port, checkme, flag).    
2. Modify trusted agent listener /home/ubuntu/mininet-wif/Ryuretic/ICMP_Listener.py to receive test notifications and populate a test table (RapTestTable.txt).     
3. Modify /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to query RapTestTable.txt to extract keyID for hosts being tested.    
4. Modify /home/ubuntu/mininet-wif/Ryuretic/ICMP_Revocation.py to notify controller whether host has matching local and remote IPs. If not, then host failed and port is blocked by controller
5.        

## Log:   
19 Aug 16: Completed code in /var/www/cgi-bin/process_data.py and /home/ubuntu/mininet-wif/Ryuretic/ClientTable_Handler.py to take the mac, local IP, and remote IP provided by /var/www/index.php and load the keyID and match status for the client into /var/www/cgi-bin/RapTable.txt (new method called load_ip_match(self,keyID,match)). Still need to build the query for extracting the keyID from the ClientTable.text file. Created RapTable.txt file to store fields keyID and match.     

18 Aug 16: Completed code in /var/www/index.php to automatically capture user's mac, local IP, and remote IP and pass it to /var/www/cgi-bin/process_data.py via form. The process_data.py code was also adjusted to display HTML containing the user's mac, local IP, remote IP, and match status. Figured out how to save local IP to JavaScript variables using webRTC. Questions and answers are on [stackoverflow](http://stackoverflow.com/questions/39003660/how-to-save-a-users-ip-address-to-javascript-variables-when-using-webrtc/39005502#39005502).   

      


