# Tech Journal for Lab 6-2

Objective: PAT (Port Address Translation) allows multiple internal IP addresses to share a single public IP for external access. The first step in configuring PAT is to define the "inside" (internal network) and "outside" (external network) interfaces on the router.

Commands:

The inside interface represents the internal network (e.g., LAN), and the outside interface represents the external network (e.g., WAN)

R1(config)#interface FastEthernet0/0

R1(config-if)#ip nat inside

R1(config-if)#exit


R1(config)#interface Serial0/0/0

R1(config-if)#ip nat outside

R1(config-if)#exit


