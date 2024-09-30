Major errors:
had an error that said "Native VLAN mismatch", fixed it by doing:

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


