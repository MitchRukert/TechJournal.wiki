FW01
1. Login using Root and default champlain password
2. use the command nmtui to edit the network connection with the following data
IP 10.0.5.200
3. set the system hostname.
Go to mgmt01
1. add a dns and pointer record for web01 and make sure each server has one associated with it. 
2. using chrome connect to the pfsense server using ip 10.0.5.2
3. login using the username admin and the password pfsense
3. go to services and using the dropdown menu select SNMP
4. Check enable SNMP 
5. use your name as the system contact
6. set the community string