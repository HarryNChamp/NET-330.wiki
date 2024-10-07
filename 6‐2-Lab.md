# Tech Journal for Lab 6-2

# Defining Inside and Outside Interfaces for NAT
Commands:

The inside interface represents the internal network (e.g., LAN), and the outside interface represents the external network (e.g., WAN)

R1(config)#interface FastEthernet0/0

R1(config-if)#ip nat inside

R1(config-if)#exit


R1(config)#interface Serial0/0/0

R1(config-if)#ip nat outside

R1(config-if)#exit


ip nat inside: Marks the FastEthernet0/0 interface as the internal network interface where internal clients are located.

ip nat outside: Marks the Serial0/0/0 interface as the external network interface connected to the public network or internet.

***


## Creating a Nat Pool for Public IP Address

` R1(config)#ip nat pool test 0.0.0.0 0.0.0.0 255.0.0.0 `

This creates a Nat pool with one IP address with a subnet of 255.0.0.0


***

## Creating an Access Control List
We can do this by running this command?
`R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`
This allows all IP addresses in the defined range to access external resources using NAT

***

## Configuring PAT with Overload
`R1(config)#ip nat inside source list 1 pool test overload`
This command links the acces list to the NAT pool

***

## Verification
`R1#show ip nat translations`
This displays the current NAT translation table.
