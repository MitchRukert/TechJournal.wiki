Guide to joining a linux machine to a windows active directory login system. This is intended for use on CentOS
1. Install the linux utility using the following command format
 [sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd]
2. Then once this has been installed use the following command format. 
[realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local realm list]
[realm join --user=mitchell.rukert-adm@mitchell.local mitchell.local realm list]
3. This should allow for the domain logon to be accessed through the linux machine. 
4. if this fails make sure the machines are on the same timezone. 