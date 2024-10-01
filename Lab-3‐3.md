### To create DHCP pools:

***

* Go to DHCP server, enter the "Services" tab, and enable DHCP service

Once you're there, you will be greeted with a menu that has a few options

![image](https://github.com/user-attachments/assets/f6c79f61-8a19-4d83-a52e-c440900494c2)

You will need to enter the DHCP pool name, default gateway, starting ip, subnet, the works.

(Tip: When you are prompted with starting IP, have the last octet be either .20, .50, or .100.)

When all is said and done, just click add.
(Note: Make sure to not accidentally save over existing pools, pay attention to the "add" and "save" functions before clicking one of them)

### IP Helper

***


**An IP helper address is a command used on network routers or Layer 3 switches to forward DHCP broadcast requests from one subnet (or VLAN) to a DHCP server located in a different subnet.**

* Use the ip helper-address command to assign the IP of DHCP-01 for each VLAN.
* ip helper-address <DHCP-Server-IP> for FacStaff VLAN 100.
* Repeat for Student VLAN 110, Lab1 VLAN 130, and Lab2 VLAN 140.

### Testing

***

Connect a workstation to the core switch being tested and enable DHCP on them, and check to see if DHCP got them an IP and Subnet.





