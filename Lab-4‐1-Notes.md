This lab used a lot of basics, and 

In depth lab notes:
# Lab 4-1: Small Enterprise Class Lab (NET-330) - Notes

## Lab Preparation

### Group Distribution
- **Groups:** West, Central, Yonder, and East.
- Each group is responsible for configuring and managing their own Distribution Area.

### Equipment Required for Each Group
- 3 Cisco 3750 Switches.
- 3 Power Cables.
- 1 Console Cable.
- 4 Ethernet Cables.
- 3 Workstations:
  - 1 for console access and lab materials.
  - 2 booted to Kali with USB tokens (Clinic and Admin PCs).
- Each student must have note-taking materials.

### Lab Goals
- Establish and configure VLANs for different departments (Clinic and Admin) across all groups.
- Implement trunking, routing, and switch configurations for connectivity across VLANs.

## VLAN Assignments

| VLAN Name       | VLAN # | Net/Mask            | Default Gateway  |
|-----------------|--------|---------------------|------------------|
| West Clinic     | 100    | 192.168.10.0/24     | 192.168.10.1     |
| West Admin      | 110    | 192.168.11.0/24     | 192.168.11.1     |
| Central Clinic  | 200    | 192.168.20.0/24     | 192.168.20.1     |
| Central Admin   | 210    | 192.168.21.0/24     | 192.168.21.1     |
| East Clinic     | 300    | 192.168.30.0/24     | 192.168.30.1     |
| East Admin      | 310    | 192.168.31.0/24     | 192.168.31.1     |
| Yonder Clinic   | 400    | 192.168.40.0/24     | 192.168.40.1     |
| Yonder Admin    | 410    | 192.168.41.0/24     | 192.168.41.1     |
| Backbone        | 50     | 192.168.50.0/24     |                  |

## Major Steps

1. **Remove Current Configuration (if applicable):**
   - Use `write erase` to delete the current configuration.
   - Reboot with `reload`.
   - Clear the VLAN database using the appropriate VLAN commands.

2. **Configure Multilayer Switch (MLS):**
   - Set hostname (e.g., `hostname West-MLS`).
   - Enable Layer 3 routing with `ip routing`.
   - Define VLANs using CLI commands.
   - Create VLAN interfaces as default gateways for the VLANs.
   - Configure trunk ports with encapsulation (`switchport trunk encapsulation dot1q`).
   - Save configuration using `copy run start`.

3. **Configure Edge Switches:**
   - Set hostname for each switch (e.g., `hostname North-West-Wing-SW`).
   - Define and assign VLANs to access ports.
   - Configure trunk ports for VLAN communication.
   - Save configuration.

4. **Connect and Configure PCs:**
   - Attach PCs to edge switches.
   - Set proper IP addresses and subnet masks according to VLAN configurations.
   - Verify connectivity (Clinic PC on North should ping Admin PC on South).

5. **Deliverables:**
   - Screenshot/photo of successful ping between Clinic and Admin PCs.
   - Personal notes on lab experience and configurations.

## How to Console into Switch

1. **Connecting:**
   - Connect serial console cable to USB port on workstation.
   - Open Device Manager to identify COM port.
   - Connect cable to console port on switch.
   - Power on the switch and open PuTTY.

2. **PuTTY Configuration:**
   - Under **Connection**, go to **Serial**:
     - Serial Line: COM port from Device Manager.
     - Speed: 9600.
   - Under **Session**, select **Serial**, adjust COM port as needed, and click **Open**.
   - Press Enter to access the switch console.

## Cisco Configuration Tips
- Use `show run` to view the configuration.
- Use `do show run` in configuration mode.
- Delete settings with the `no` prefix (e.g., `no vlan 100`).

## Booting to Live Kali

1. Insert USB and ensure the orange light is on.
2. Reboot PC and press F10 at the Intel NUC screen.
3. Select "VendorProductCode... UEFI (Partition 2)".
4. Choose "Kali" and select "Live kali AMD64".

## Optional: Reset Switch Configuration/Password

1. Hold the **mode** button while powering on the switch.
2. Use `flash_init` to initialize the flash filesystem.
3. Delete the configuration and VLAN database:
   - `del flash:config.text`.
   - `del flash:vlan.dat`.
4. Reboot the switch with `boot`.

This comprehensive guide will help ensure successful completion of the lab objectives and configurations.