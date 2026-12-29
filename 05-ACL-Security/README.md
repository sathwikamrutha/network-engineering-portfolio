# 05 - ACL Security (Standard & Extended ACL)

## Project Status
Completed

## Objective
To configure and implement Standard and Extended Access Control Lists (ACLs) on a Cisco router to control network traffic based on source IP, destination IP, and protocol.

## Technologies
- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Standard ACL
- Extended ACL
- IPv4 Addressing
- ICMP (Ping)

## Network Topology
- 1 Router
- 1 Switch
- 3 PCs

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| Router0 | G0/0 | 192.168.50.1/24 |
| Router0 | G0/1 | 192.168.60.1/24 |
| PC0 | FastEthernet0 | 192.168.50.10/24 |
| PC1 | FastEthernet0 | 192.168.50.20/24 |
| PC2 | FastEthernet0 | 192.168.60.10/24 |

## Practical Tasks

1. Created a network topology using one router, one switch, and three PCs.
2. Configured IPv4 addresses on router interfaces and PCs.
3. Configured Standard ACL 10 to block traffic from PC0.
4. Configured Extended ACL 101 to block ICMP traffic from PC1 to PC2.
5. Applied ACLs to the router interface.
6. Tested permitted and denied traffic using ping.
7. Verified ACL rules and packet match counters.

## ACL Configuration

### Standard ACL 10

```cisco
access-list 10 deny host 192.168.50.10
access-list 10 permit any

interface gigabitEthernet 0/0
ip access-group 10 in
```

### Extended ACL 101

```cisco
ip access-list extended 101
deny icmp host 192.168.50.20 host 192.168.60.10
permit ip any any

interface gigabitEthernet 0/0
ip access-group 101 in
```

## Verification Commands

```cisco
show ip interface brief
show access-lists
show ip interface gigabitEthernet 0/0
```

## Test Results

| Test | Expected Result | Actual Result |
|---|---|---|
| PC0 → PC2 using Standard ACL | Blocked | Successful |
| PC1 → PC2 using Standard ACL | Allowed | Successful |
| PC1 → PC2 using Extended ACL | Blocked | Successful |
| PC0 → PC2 using Extended ACL | Allowed | Successful |

## Screenshots

1. 01-Topology.png
2. 02-Router-IP-Configuration.png
3. 03-ACL-Configuration.png
4. 04-Extended-ACL-Blocked-Traffic.png
5. 05-Extended-ACL-Allowed-Traffic.png

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Learning Outcomes
- Understood Standard and Extended ACLs.
- Learned how to filter traffic using source and destination IP addresses.
- Learned protocol-based filtering using ICMP.
- Practiced applying and verifying ACLs on router interfaces.
- Understood how ACLs help control network access and improve security.
