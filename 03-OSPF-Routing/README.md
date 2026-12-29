# 03 - OSPF Routing (Multi-Router Network)

## Project Status
Completed

## Objective
To configure OSPF dynamic routing between four Cisco routers and establish communication between two different LAN networks.

## Technologies
- Cisco Packet Tracer
- Cisco Routers (2911)
- Cisco 2960 Switches
- OSPF (Open Shortest Path First)
- IPv4 Addressing
- Dynamic Routing
- OSPF Area 0

## Network Topology
- 4 Routers
- 2 Switches
- 2 PCs

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| Router0 | G0/2 | 192.168.10.1/24 |
| Router0 | G0/0 | 10.0.12.1/30 |
| Router0 | G0/1 | 10.0.13.1/30 |
| Router1 | G0/0 | 10.0.12.2/30 |
| Router1 | G0/1 | 10.0.23.1/30 |
| Router2 | G0/0 | 10.0.23.2/30 |
| Router2 | G0/1 | 10.0.32.1/30 |
| Router2 | G0/2 | 192.168.20.1/24 |
| Router3 | G0/0 | 10.0.32.2/30 |
| Router3 | G0/1 | 10.0.13.2/30 |
| PC0 | FastEthernet0 | 192.168.10.10/24 |
| PC1 | FastEthernet0 | 192.168.20.10/24 |

## Practical Tasks

1. Created a network topology using four routers, two switches, and two PCs.
2. Configured IPv4 addresses on router interfaces and PCs.
3. Configured OSPF dynamic routing on all four routers.
4. Assigned unique OSPF router IDs.
5. Configured all routers in OSPF Area 0.
6. Established OSPF neighbor relationships.
7. Verified OSPF routes in the routing table.
8. Tested end-to-end connectivity between both LAN networks.

## OSPF Configuration

Example OSPF configuration:

```cisco
router ospf 1
router-id 1.1.1.1
network <network-address> <wildcard-mask> area 0
```

Each router was configured with its own unique router ID and appropriate network statements.

## Verification Commands

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
show ip protocols
ping 192.168.20.10
```

## Test Results

| Test | Expected Result | Actual Result |
|---|---|---|
| OSPF Neighbor Adjacency | FULL | Successful |
| OSPF Route Learning | OSPF routes available | Successful |
| PC0 → PC1 Ping | Successful | 4/4 replies |
| Packet Loss | 0% | 0% |

## Screenshots

1. 01-Topology.png
2. 02-IP-Configuration.png
3. 03-OSPF-Neighbors.png
4. 04-Routing-Table.png
5. 05-Ping-Success.png

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Learning Outcomes

- Understood dynamic routing using OSPF.
- Learned OSPF neighbor discovery and adjacency formation.
- Understood OSPF Router IDs and Area 0.
- Learned how routers exchange routing information.
- Verified OSPF routes using routing tables.
- Practiced end-to-end connectivity testing across multiple routers.
