1. Set the network config in VSPHERE to use sys255 LAN as the default network adapter. (this is done through the edit settings option)
2. change the IP address to 10.0.5.100 the subnet mask to 255.255.255.0 the default gateway should be 10.0.5.2 and the preferred dns server to 10.0.5.2
3. open chrome and navigate to 10.0.5.2
4. login using the username:root and the password:Cha@mpl@1n!19
5. use the system wizard then general info to change the hostname to fw1-mitchellrukert and the domain to mitchellrukert.local
6. configure the wan interface by unchecking the box blocking RFC1918 networks from entering via WAN
7. set root password if desired