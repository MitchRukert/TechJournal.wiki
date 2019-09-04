Before attempting to do any of the following steps ensure that virtual machine FW01 can ping champlain.edu

1. enter the virtual machine properties for ad01 and set the netwrok adpater to be SYS255-B-Lan-mitchell.rukert

Boot into ad01 and modify the server manager by going first to local server and clicking on the ethernet option
1. Navigate to the ip adress and set it to 10.0.5.5
2. Set the netmask to 255.255.255.0
3. Set the gateway to 10.0.5.2
4. Set dns to 10.0.5.2
5. Set yes to be discoverable on LAN
6. Time set to utc-5
7. Computer name should be ad01-mitchellrukert restart the computer as prompted 

POst reboot still in ad01
1. Navigate to server managaer and click manage in the top left selecting add roles and features. 
2. Click next till i reach the server roles tab and click active directory domain services enabling it and all required features with it.
3. Click through until given the option for automatic restart of destination server and click yes to confirm the restart this may take a while have other tasks lined up to do during this time. 
