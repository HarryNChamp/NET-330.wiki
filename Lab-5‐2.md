# Tech Journal: Configuring PAT in Cisco Packet Tracer

## Date: [Insert Date]
## Author: [Your Name]

### Objective
To configure Port Address Translation (PAT) on a Cisco router using Cisco Packet Tracer and to understand the use of Simulation Mode and protocol filters for network analysis.

### Tools Required
- Cisco Packet Tracer

### Network Topology
- A simple network with:
  - One router
  - One switch
  - Two PCs (PC1 and PC2)
  - An external server to simulate the internet

### Steps to Configure PAT

1. **Configure the Router Interfaces:**
   - Assign IP addresses to the router interfaces connected to the internal network and the external network.

   ```plaintext
   Router> enable
   Router# configure terminal
   Router(config)# interface GigabitEthernet0/0
   Router(config-if)# ip address 192.168.1.1 255.255.255.0
   Router(config-if)# no shutdown
   Router(config-if)# exit
   Router(config)# interface GigabitEthernet0/1
   Router(config-if)# ip address [External_IP] [Subnet_Mask]
   Router(config-if)# no shutdown
   Router(config-if)# exit
   ```

2. **Configure NAT Overload (PAT):**
   - Define an access list to identify the internal network.
   - Configure NAT to use the external interface for translation.

   ```plaintext
   Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255
   Router(config)# ip nat inside source list 1 interface GigabitEthernet0/1 overload
   Router(config)# interface GigabitEthernet0/0
   Router(config-if)# ip nat inside
   Router(config-if)# exit
   Router(config)# interface GigabitEthernet0/1
   Router(config-if)# ip nat outside
   Router(config-if)# exit
   ```

3. **Verify PAT Configuration:**
   - Use the following command to verify the NAT translations.

   ```plaintext
   Router# show ip nat translations
   ```

### Using Simulation Mode in Packet Tracer

1. **Enable Simulation Mode:**
   - Click on the "Simulation" tab at the bottom of the Packet Tracer interface.

2. **Add Protocol Filters:**
   - Use the "Event List Filters" to select specific protocols you want to observe, such as HTTP, ICMP, etc.

3. **Capture and Analyze Packets:**
   - Click on "Capture/Forward" to step through the packet flow.
   - Observe how packets are translated by PAT as they move from the internal network to the external network.

### Conclusion
By following these steps, you can successfully configure PAT on a Cisco router using Packet Tracer. Simulation Mode and protocol filters are powerful tools for visualizing and understanding network behavior, allowing you to see how packets are processed and translated in real-time.

### Notes
- Ensure that the external IP address and subnet mask are correctly configured to match your network setup.
- PAT allows multiple devices on a local network to be mapped to a single public IP address, conserving IP addresses.