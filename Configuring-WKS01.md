This will be a breakdown of how to configure the server step by step with links to other pages when more detail than bullet points are needed. 
Prerequisite: configure FW01
1. set the primary network adapter in vcenter to the Lan adapter.
2. boot up the virtual machine and log in using the default username and password. 
3. create a new local admin account using the command [net user _username Password_ /add]
4. navigate to the network connections page through the network and sharing center.
5. edit the Ipv4 settings of the active network adapter inserting the following data 
IP address: 10.0.5.100
Net Mask: 255.255.255.0
gateway and DNS 10.0.5.2
6. change the system name using the following command [WMIC computersystem where caption='_currentname_' rename _newname_] 
