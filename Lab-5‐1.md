Major errors:
had an error that said "Native VLAN mismatch", fixed it by doing: 
`enable
 config t
 interface vlan 1 
 no ip address`

I also had an error where DHCP wouldn't be assigned, it ended up being that VLAN ips were configured on all switches (just needs to be on the router).

Another error I had is where DHCP would be assigned, but vlans could not communicate with each other

# Hospital Network Lab - Quick Reference Notes

## Subnets & VLANs

| VLAN | Name         | Network      | Subnet Mask      | Router IP    |
|------|--------------|--------------|------------------|--------------|
| 1    | Default      | 10.17.7.0    | 255.255.255.0    | 10.17.8.1    |
| 100  | Clinic       | 10.17.0.0    | 255.255.254.0    | 10.17.0.1    |
| 200  | Visitor      | 10.17.2.0    | 255.255.254.0    | 10.17.2.1    |
| 300  | Office       | 10.17.4.0    | 255.255.254.0    | 10.17.4.1    |
| 400  | Counseling   | 10.17.6.0    | 255.255.254.0    | 10.17.6.1    |

---

## Router (Hospital Router)

1. **Enable Routing**:  
   `ip routing`

2. **VLAN Interfaces**:  
   ```bash
   interface vlan X
   ip address 10.17.X.1 255.255.254.0
   no shutdown

Assigning Access Ports:
   ```bash
   interface range FastEthernet0/1 - 6
   switchport mode access
   switchport access vlan 100
   ```

To assign DHCP:
   ```bash
   ip dhcp pool Clinic
   network 10.17.0.0 255.255.254.0
   default-router 10.17.0.1
   ```

To configure DNS:
   ```bash 
   ip address 10.17.7.3 255.255.255.0
   default gateway 10.17.7.1
   ```

Then, create A records for:
* dhcp.station13.com type A Record 
* ns.station13.com type A Record

Common Pitfalls:

* Incorrect Trunk Configuration: Ensure the trunk is allowing all VLANs.

* No Routing Between VLANs: Ensure inter-VLAN routing is enabled on the router (or multilayer switch).

* DHCP Helper Address: Without a helper address, clients may get DHCP, but routing won't work.

* Access Ports Misconfigured: Ensure edge devices are connected to the correct VLANs using access ports.
