# 02 – VLAN and Trunking

## Project Status
Completed

## Objective
To configure VLANs and trunk ports on Cisco switches and understand how VLANs separate devices into different broadcast domains.

## Technologies
- VLAN (Virtual Local Area Network)
- Access Ports
- Trunk Ports
- IEEE 802.1Q
- VLAN Segmentation
- Cisco Packet Tracer

## Network Topology
- 2 Cisco 2960 switches
- 4 PCs
- VLAN 10 – HR
- VLAN 20 – IT
- One 802.1Q trunk link between the switches

## IP Addressing

| Device | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| PC0 | 10 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 20 | 192.168.20.10 | 255.255.255.0 |
| PC2 | 10 | 192.168.10.20 | 255.255.255.0 |
| PC3 | 20 | 192.168.20.20 | 255.255.255.0 |

Default gateways were not configured because inter-VLAN routing was not part of this lab.

## Practical Tasks
- Created VLAN 10 (HR) and VLAN 20 (IT) on both switches.
- Assigned access ports to the correct VLANs.
- Configured an 802.1Q trunk between the switches.
- Verified VLAN assignments and trunk status.
- Tested communication between devices in the same VLAN.
- Tested isolation between devices in different VLANs.

## Verification Commands

```cisco
show vlan brief
show interfaces trunk
show interfaces status
```

## Test Results

| Test | Expected Result | Status |
|---|---|---|
| PC0 → PC2 (VLAN 10) | Successful | Passed |
| PC1 → PC3 (VLAN 20) | Successful | Passed |
| PC0 → PC1 (Different VLANs) | Blocked | Passed |

## Screenshots
1. 01-Topology.png
2. 02-VLAN-Configuration-Switch0.png
3. 03-VLAN-Configuration-Switch1.png
4. 04-Trunk-Configuration.png
5. 05-VLAN10-Ping-Success.png
6. 06-VLAN20-Ping-Success.png
7. 07-Inter-VLAN-Ping-Failed.png

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Learning Outcomes
- Understood VLAN segmentation and broadcast domains.
- Learned how to configure access and trunk ports.
- Understood how 802.1Q carries multiple VLANs over a trunk.
- Verified same-VLAN connectivity across switches.
- Understood why inter-VLAN routing is required for communication between different VLANs.
