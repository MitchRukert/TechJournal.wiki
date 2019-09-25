1. Log into AD01 and using PUTTY remote into DHCP01-mitchell
2. enter the command 
         sudo vi /etc/ssh/sshd_config
3. find the line #PermitRootLogin yes
4. change it to   PermitRootLogin No
5. run sudo restart sshd.service
6. you should no longer be able to remote into the server as root