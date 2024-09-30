# Hospital Network Design & Configuration Notes

## Lab Overview

This lab involves designing and configuring a hospital network using VLANs and IP subnets. The configuration includes the use of a core, distribution, and edge switch model, along with centralized DHCP and DNS services.

---

### I. Design

#### 1. Subnetting & VLAN Table

| VLAN | VLAN Name    | Hosts Needed | Network      | Netmask          | Router Address |
|------|--------------|--------------|--------------|------------------|----------------|
| 1    | Default      | 150          | 10.17.7.0    | 255.255.255.0    | 10.17.8.1      |
| 100  | Clinic       | 300          | 10.17.0.0    | 255.255.254.0    | 10.17.0.1      |
| 200  | Visitor      | 300          | 10.17.2.0    | 255.255.254.0    | 10.17.2.1      |
| 300  | Office       | 300          | 10.17.4.0    | 255.255.254.0    | 10.17.4.1      |
| 400  | Counseling   | 150          | 10.17.6.0    | 255.255.254.0    | 10.17.6.1      |

---

### 2. Physical Network Design

- **Hospital Router (3560 Multilayer Switch)** serves as the core router, connecting to the core switches and acting as the distribution switch.
- **Core Switches (2960 Switches)** for North, South, and Data-Center, each connected to the Hospital Router.
- **Edge Switches (2960 Switches)** for North Wing, South Wing, and Counseling Center, connected to their respective Core Switches.
- **DHCP & DNS Servers** connected to the Data-Center-Core Switch.

---

### II. Build

#### 1. Hospital Router Configuration

- **Enable Routing**: `ip routing`
- **Create VLAN interfaces with IP Addresses**:
  ```bash
  interface vlan 1
  ip address 10.17.7.1 255.255.255.0
  no shutdown
  
  interface vlan 100
  ip address 10.17.0.1 255.255.254.0
  no shutdown
  
  interface vlan 200
  ip address 10.17.2.1 255.255.254.0
  no shutdown
  
  interface vlan 300
  ip address 10.17.4.1 255.255.254.0
  no shutdown
  
  interface vlan 400
  ip address 10.17.6.1 255.255.254.0
  no shutdown

#### Trunk Config
interface GigabitEthernet0/1
switchport mode trunk
no shutdown

