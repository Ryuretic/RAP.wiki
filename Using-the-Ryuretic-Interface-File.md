## Ryuretic Interface

Using the Ryuretic_Intf.py file without modification will simply implement a MAC Learning protocol. By default, all handlers refer incoming packets to the default_Field_Ops(self,pkt) method. This method loads the fields and ops hashes to be passed to the Ryuretic backend (Ryuretic.py). Within the Ryuretic interface file, there are 5 locations of interest to users. 

Additionally, all packets are sent to the controller for processing. This is done so that users can view all incoming packets as they develop their applications. When a user is ready to store flow control rules to the openflow switch, this can be done my assigning a value to the idle time (idle_t) and priority keys within the ops object.  