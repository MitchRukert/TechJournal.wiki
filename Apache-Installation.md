How to install apache on a CentOS Machine
1. install the httpd package which includes apache using the command
[yum install httpd]
2. set the httpd service to start using the following command
[systemctl start httpd]
2. set firewall exceptions for the ports 80/tcp and 443/tcp
3. This can be done through using the following Command
[sudo firewall-cmd --zone=public --add-port=80/tcp --permanent]
[sudo firewall-cmd --zone=public --add-port=443/tcp --permanent]
3. This can be checked by using the following command
[firewall-cmd --list-all]