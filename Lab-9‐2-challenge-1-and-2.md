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

### MultiLayer Switch

## Setting up OSPF

| Device             | CLI Command                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| MultiLayer Switch  | - `#Router ospf 1`<br>- `#network 172.16.10.0 0.0.0.255 area 0`<br>- `#network 172.16.5.0 0.0.0.255 area 0`<br>- `#network 172.16.6.0 0.0.0.255 area 0` |
| BTV-Router         | - `#router ospf 1`<br>- `#network 172.16.0.0 255.255.255.0 area 0`<br>- `#network 172.16.10.0 255.255.255.0 area 0` |
| MTL-Router         | - `#router ospf 1`<br>- `#network 172.16.20.0 255.255.255.0 area 0`<br>- `#network 172.16.0.0 255.255.255.0 area 0` |