## Ryuretic Interface

Using the Ryuretic_Intf.py file without modification will simply implement a MAC Learning protocol. By default, all handlers refer incoming packets to the default_Field_Ops(self,pkt) method. For example, consider the tcp handler shown below. If the user wishes to add an application, then the user can create a new method to assign appropriate values to the fields and ops objects (hashes).  

    def handle_tcp(self,pkt):    
        print "handle TCP"    
        #fields, ops = self.TTL_Check(pkt) #Lab 9    
        fields, ops = self.default_Field_Ops(pkt)    
        self.install_field_ops(pkt, fields, ops)     


This method loads the fields and ops hashes to be passed to the Ryuretic backend (Ryuretic.py). Within the Ryuretic interface file, there are 5 locations of interest to users. The handlers are located in location 4. 

Additionally, all packets are initially sent to the controller for processing. This is done so that users can view all incoming packets as they develop their applications. When a user is ready to store flow control rules to the OpenFlow switch, (s)he can assign assign a value to the idle time (idle_t) and priority keys within the ops object.   