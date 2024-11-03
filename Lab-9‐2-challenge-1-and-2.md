## Challenge 1:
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

## Challenge 2: Set up BGP

### Customer CO

| Device       | CLI Command                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Customer Co  | - `Router(config-if)#router bgp 5132`<br>- `Router(config-router)#neighbor 192.168.4.1 remote-as 2054`<br>- `Router(config-router)#network 10.200.24.0 mask 255.255.255.0`<br>- `Router(config-router)#exit`<br>- `Router(config)#interface Serial0/1/0`<br>- `Router(config-if)#ip address 192.168.4.2 255.255.255.252`<br>- `Router(config-if)#no shut`<br>- `Router(config-if)#exit`<br>- `Router(config)#int fa0/1`<br>- `Router(config-if)#ip address 10.200.24.1 255.255.255.0`<br>- `Router(config-if)#no shut`<br>- `Router(config-if)#exit` |

### Partner CO
| Device     | CLI Command                                                                 |
|------------|-----------------------------------------------------------------------------|
| Partner Co | - `Router(config-if)#exit`<br>- `Router(config-if)#router bgp 34908`<br>- `Router(config-router)#neighbor 192.168.3.1 remote-as 2054`<br>- `Router(config-router)#network 10.15.6.0 mask 255.255.255.0`<br>- `Router(config-router)#exit`<br>- `Router(config)#interface FastEthernet0/1`<br>- `Router(config-if)#ip address 10.15.6.1 255.255.255.0`<br>- `Router(config)#interface FastEthernet0/0`<br>- `Router(config-if)#ip address 192.168.3.2 255.255.255.252` |

### Pacific
| Device         | CLI Command                                                                 |
|----------------|-----------------------------------------------------------------------------|
| Pacific Router | - `Router(config)#router bgp 2054`<br>- `Router(config-router)#neighbor 192.168.3.2 remote-as 34908`<br>- `Router(config-router)#neighbor 192.168.4.2 remote-as 5132`<br>- `Router(config-router)#neighbor 192.168.1.1 remote-as 1010`<br>- `Router(config-router)#exit`<br>- `Router(config)#interface Serial0/1/0`<br>- `Router(config-if)#ip address 192.168.4.1 255.255.255.252`<br>- `Router(config-if)#exit`<br>- `Router(config)#interface FastEthernet0/1`<br>- `Router(config-if)#ip address 192.168.3.1 255.255.255.252`<br>- `Router(config-if)#exit`<br>- `Router(config)#interface FastEthernet0/0`<br>- `Router(config-if)#ip address

### Vermont ISP
| Device     | CLI Command                                                                 |
|------------|-----------------------------------------------------------------------------|
| Vermont ISP | - `Router(config)#interface FastEthernet0/0`<br>- `Router(config-if)#ip address 192.168.1.1 255.255.255.252`<br>- `Router(config-if)#exit`<br>- `Router(config)#interface FastEthernet0/1`<br>- `Router(config-if)#ip address 192.168.2.1 255.255.255.252`<br>- `Router(config-if)#exit`<br>- `Router(config)#router bgp 1010`<br>- `Router(config-router)#neighbor 192.168.1.2 remote-as 2054`<br>- `Router(config-router)#neighbor 192.168.2.2 remote-as 3033` |

### BTV Router
| Device     | CLI Command                                                                 |
|------------|-----------------------------------------------------------------------------|
| BTV Router | - `Router(config)#int fa0/1`<br>- `Router(config-if)#ip address 192.168.2.2 255.255.255.252`<br>- `Router(config-if)#no shut`<br>- `Router(config-if)#exit`<br>- `Router(config)#ip route 0.0.0.0 0.0.0.0 192.168.2.1`<br>- `Router(config)#exit`<br>- `Router#write memory`<br>- `Router(config)#router ospf 1`<br>- `Router(config-router)#default-information originate`<br>- `Router(config-router)#exit`<br>- `Router(config)#router bgp 3033`<br>- `Router(config-router)#network 172.16.0.0 mask 255.255.255.0`<br>- `Router(config-router)#network 172.16.10.0 mask 255


***


# Border Gateway Protocol (BGP)

BGP, or Border Gateway Protocol, is the protocol used to exchange routing information between different networks on the internet. It is classified as a path vector protocol and is crucial for making core routing decisions.

## Key Features of BGP

1. **Inter-domain Routing**: BGP is used to route data between different autonomous systems (AS), which are large networks or groups of networks under a common administration.

2. **Path Vector Protocol**: BGP maintains the path information that gets updated dynamically as the network topology changes. This helps in avoiding routing loops.

3. **Scalability**: BGP is designed to handle a large number of routes, making it suitable for the vast and complex structure of the internet.

4. **Policy-based Routing**: BGP allows network administrators to define routing policies that can influence the path selection process. This is done using attributes like AS-path, next-hop, and local preference.

5. **Reliability**: BGP uses TCP (Transmission Control Protocol) for reliable delivery of routing information.

6. **Route Aggregation**: BGP supports route aggregation, which helps in reducing the size of routing tables by summarizing multiple routes into a single route.

## How BGP Works

- **Establishing Connections**: BGP peers (routers) establish a TCP connection on port 179 to exchange routing information.
  
- **Exchange of Routes**: Once the connection is established, BGP routers exchange full routing tables initially and then only send updates as changes occur.

- **Path Selection**: BGP selects the best path based on various attributes like AS-path length, origin type, and MED (Multi-Exit Discriminator).

- **Route Advertisement**: BGP advertises routes to its peers, which can be accepted or rejected based on the policies configured.

## Use Cases

- **Internet Service Providers (ISPs)**: BGP is extensively used by ISPs to manage traffic between different networks.
  
- **Large Enterprises**: Organizations with multiple connections to the internet use BGP for redundancy and load balancing.

- **Content Delivery Networks (CDNs)**: CDNs use BGP to optimize the delivery of content by selecting the best paths.

BGP is a complex but essential protocol that ensures data can be routed efficiently and reliably across the global internet.