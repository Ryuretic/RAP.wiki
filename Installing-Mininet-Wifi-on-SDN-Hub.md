# Mininet-WiFi Installation

Mininet-WiFi can be installed on the SDN Hub VM, which is downloadable from http://sdnhub.org/tutorials/sdn-tutorial-vm/. Once the VM is set up on VirtualBox, cloned the Mininet-WiFi folder into my home directory as shown below. 

    git clone https://github.com/intrig-unicamp/mininet-wifi    

After the cloning is complete, I performed the following commands. Note their is some redundancy below due to certain directories needing to be removed so mininet-wifi could be installed. 

`$ cd mininet-wifi`
`mininet-wifi~$ sudo ./util/install.sh -Wnfv`

`E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?`

`$ sudo apt-get update`

`fatal: destination path 'openflow' already exists and is not an empty directory.`

`mininet-wifi~$ cd ..`
`$  sudo mv openflow old_openflow`

`E: Unable to locate package openvswitch-testcontroller`
`Failed - skipping openvswitch-testcontroller`

`mininet-wifi~$ sudo ./util/install.sh`

`E: Unable to locate package openvswitch-testcontroller`
`Failed - skipping openvswitch-testcontroller`
`Installing POX into /home/ubuntu/pox...`
`fatal: destination path 'pox' already exists and is not an empty directory.`

`mininet-wifi~$ cd ..`  
`$ sudo rm -r openflow`  
`$ mv pox old_pox`  
`$ mv oflops old_oflops`  
`$ cd mininet-wifi`  
`mininet-wifi~$ sudo ./util/install.sh`  

`Making install in doc`  
`make[1]: Entering directory /home/ubuntu/oflops/doc`  
`make[1]: Nothing to be done for install.`  
`make[1]: Leaving directory /home/ubuntu/oflops/doc`  
`Enjoy Mininet-WiFi!`  