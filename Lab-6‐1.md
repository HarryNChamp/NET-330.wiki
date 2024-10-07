NAT Interface Config:
*  Define Inside and Outside Interfaces
First, you need to define which interface on the router is connected to the inside (private) network and which is connected to the outside (public) network.
On interface one: 
* Router#conf t
* R1(config)#int fa0/0
* R1(config-if)#ip address 10.0.0.1 255.0.0.0
* R1(config-if)#no shutdown
* R1(config-if)#exit
* R1(config)#interface serial 0/0/0
* R1(config-if)#ip address 20.0.0.2 255.0.0.0
* R1(config-if)#no shutdown
* R1(config-if)#exit

On interface 0:

* R0(config)#interface fa0/0
* R0(config-if)#ip address 30.0.0.1 255.0.0.0
* R0(config-if)#no shutdown
* R0(config-if)#exit
* R0(config)#interface serial 0/0/0
* R0(config-if)#ip address 20.0.0.1 255.0.0.0
* R0(config-if)#clock rate 64000
* R0(config-if)#bandwidth 64
* R0(config-if)#no shutdown
* R0(config-if)#exit

Config IP routes:
Router 1:
* R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1

Router 0:
* R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2

Configure Inside and Outside NAT interface:
* R1(config)#int fa0/0
* R1(config-if)#ip nat inside
* R1(config-if)#exit
* R1(config)#int serial 0/0/0
* R1(config-if)#ip nat outside
* R1(config-if)#exit

Create Static Rule:
* R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1

Checking to see if complete:
On a PC, open up the web browser and type in the IP, if it works you should see a webpage!

