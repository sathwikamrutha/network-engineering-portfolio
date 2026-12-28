# 03 - OSPF Routing

## Project Status
Completed

## Objective
To configure OSPF dynamic routing between four Cisco routers and establish communication between two different LAN networks using Cisco Packet Tracer.

## Technologies
- OSPF (Open Shortest Path First)
- Dynamic Routing
- OSPF Area 0
- Router ID
- Routing Tables
- Equal-Cost Multi-Path (ECMP)

## Practical Tasks
- Create a network topology using 4 routers, 2 switches, and 2 PCs.
- Configure IP addresses on router interfaces.
- Enable router interfaces using `no shutdown`.
- Configure OSPF on all four routers.
- Configure unique Router IDs.
- Establish OSPF neighbor relationships in Area 0.
- Verify OSPF-learned routes.
- Test end-to-end connectivity between PC0 and PC1.

## Verification Commands
- `show ip interface brief`
- `show ip ospf neighbor`
- `show ip route`
- `show ip protocols`
- `ping`

## Test Results
- Successfully established OSPF neighbor relationships.
- Verified OSPF-learned routes in the routing table.
- Observed equal-cost paths to the remote LAN.
- Successfully tested communication between PC0 and PC1.
- Ping result: 4 packets sent, 4 received, 0% packet loss.

## Screenshots
1. Network Topology
2. IP Configuration
3. OSPF Neighbor Relationships
4. Routing Table
5. Successful Ping Test

## Tools Used
Cisco Packet Tracer
