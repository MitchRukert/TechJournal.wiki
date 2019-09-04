Wks01 is a Windows 10 Virtual Machine
Fw01 is for OPNSense configuration

Fw01 configuration
1. Reach the settings menu in vsphere and set the network adapter 1 to be WAN and the network adapter2 to be LAN.
2. assign WAN to em0 and LAN to em1
3. remote into the virtual machine for fw01
4. modify the interface ip adresses by selecting option 2
5. select 2 again to modify the WAN interface
6. dont use the DHCP to configure WAN IPv4 
7. set ip address to 10.0.17.156
8. use upstream gateway 10.0.17.2 for WAN and name server
9. use this gateway for name server as well
10. respond no to IPv6 DHCP Config
11. press enter to bypass IPv6 config
12. when asked about HTTP respond no(using HTTPS)
13. select 2 again then 1 for LAN interface
14. decline to use DHCP
15. LAN IP adress is 10.0.5.2 
16. 24 bit subnet mask
17.do not use an upstream gateway(HIT ENTER)
18. No DHCP
19.press enter bypassing IPv6
20. do not enable LAN server
21. do not revert to HTTP