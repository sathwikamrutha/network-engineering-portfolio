# 01 - Basic LAN Configuration

## Project Status
Completed

## Objective
To create a basic Local Area Network (LAN) using a Cisco switch and two PCs, configure IPv4 addresses, and verify communication between devices.

## Technologies
- Cisco Packet Tracer
- Cisco 2960 Switch
- IPv4 Addressing
- Ethernet
- MAC Addressing
- ARP (Address Resolution Protocol)

## Network Topology
- 1 Switch
- 2 PCs

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| PC0 | FastEthernet0 | 192.168.1.10/24 |
| PC1 | FastEthernet0 | 192.168.1.20/24 |

## Practical Tasks

1. Created a basic LAN topology using one switch and two PCs.
2. Connected both PCs to the switch using Ethernet cables.
3. Configured static IPv4 addresses on both PCs.
4. Tested connectivity between PCs using ping.
5. Verified ARP entries.
6. Checked the switch MAC address table.

## Verification Commands

```cisco
show mac address-table
```

```cmd
ipconfig
ping 192.168.1.20
arp -a
```

## Test Results

| Test | Expected Result | Actual Result |
|---|---|---|
| PC0 → PC1 Ping | Successful | Successful |
| Packet Loss | 0% | 0% |
| ARP Table | MAC address learned | Successful |
| Switch MAC Table | MAC addresses learned | Successful |

## Screenshots

1. 01-Topology.png
2. 02-IP-Configuration.png
3. 03-Ping-Success.png
4. 04-ARP-Table.png
5. 05-MAC-Address-Table.png

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Learning Outcomes

- Understood basic LAN communication.
- Learned static IPv4 configuration.
- Understood how switches forward Ethernet frames.
- Learned MAC address learning and forwarding.
- Understood ARP and IP-to-MAC address resolution.
- Practiced basic network connectivity troubleshooting.
