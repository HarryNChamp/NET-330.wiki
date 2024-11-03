VLAN setup:
## Setting up VLANs

| Router Section       | CLI Command                        |
|----------------------|------------------------------------|
| `router(config)#`    | `int vlan 5`                       |
| `router(config-if)#` | `Ip address 172.16.5.1 255.255.255.0` |
| `router(config)#`    | `int vlan 6`                       |
| `router(config-if)#` | `Ip address 172.16.6.1 255.255.255.0` |
| `router(config)#`    | `int vlan 10`                      |
| `router(config-if)#` | `Ip address 172.16.10.2 255.255.255.0` |




## Setting up OSPF 

| Device             | CLI Command                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| MultiLayer Switch  | - `#Router ospf 1`<br>- `#network 172.16.10.0 0.0.0.255 area 0`<br>- `#network 172.16.5.0 0.0.0.255 area 0`<br>- `#network 172.16.6.0 0.0.0.255 area 0` |
| BTV-Router         | - `#router ospf 1`<br>- `#network 172.16.0.0 255.255.255.0 area 0`<br>- `#network 172.16.10.0 255.255.255.0 area 0` |
| MTL-Router         | - `#router ospf 1`<br>- `#network 172.16.20.0 255.255.255.0 area 0`<br>- `#network 172.16.0.0 255.255.255.0 area 0` |

## BGP

# Customer CO
## Challenge 2: Set up BGP

| Device       | CLI Command                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Customer Co  | - `Router(config-if)#router bgp 5132`<br>- `Router(config-router)#neighbor 192.168.4.1 remote-as 2054`<br>- `Router(config-router)#network 10.200.24.0 mask 255.255.255.0`<br>- `Router(config-router)#exit`<br>- `Router(config)#interface Serial0/1/0`<br>- `Router(config-if)#ip address 192.168.4.2 255.255.255.252`<br>- `Router(config-if)#no shut`<br>- `Router(config-if)#exit`<br>- `Router(config)#int fa0/1`<br>- `Router(config-if)#ip address 10.200.24.1 255.255.255.0`<br>- `Router(config-if)#no shut`<br>- `Router(config-if)#exit` |