# 04 - DHCP, DNS and NAT Configuration

## Project Status
Completed

## Objective
To configure DHCP, DNS, and NAT in a Cisco Packet Tracer network to provide automatic IP address assignment, domain name resolution, and private-to-public IP address translation.

## Technologies
- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- DHCP (Dynamic Host Configuration Protocol)
- DNS (Domain Name System)
- NAT (Network Address Translation)
- PAT (Port Address Translation)
- IPv4 Addressing

## Network Topology
- 1 Router
- 1 Switch
- 2 PCs
- 2 Servers

## IP Addressing

| Device | IP Address |
|---|---|
| Router0 LAN Interface | 192.168.10.1/24 |
| DHCP Server (Server0) | 192.168.10.2/24 |
| PC0 | DHCP Assigned |
| PC1 | DHCP Assigned |
| External Server (Server1) | 203.0.113.10/24 |
| Router0 WAN Interface | 203.0.113.1/24 |

## Practical Tasks

1. Created a network topology using one router, one switch, two PCs, and two servers.
2. Configured IPv4 addresses on router interfaces and servers.
3. Configured DHCP service on Server0.
4. Enabled automatic IP address assignment for client PCs.
5. Configured DNS service with the domain name `www.lab.com`.
6. Mapped the domain name to the external server IP address.
7. Configured NAT for private-to-public IP translation.
8. Configured Static NAT, Dynamic NAT, and PAT.
9. Verified DHCP, DNS, and NAT functionality.

## NAT Configuration

### Static NAT
Translated the internal server address `192.168.10.2` to the public address `203.0.113.2`.

### Dynamic NAT
Configured a public IP address pool from `203.0.113.3` to `203.0.113.5`.

### PAT
Configured Port Address Translation to allow multiple internal devices to share the router's public IP address.

## Verification Commands

```cisco
show ip interface brief
show ip nat translations
show ip nat statistics
show running-config
```

```cmd
ipconfig
ipconfig /all
nslookup www.lab.com
ping 203.0.113.10
```

## Test Results

| Test | Expected Result | Actual Result |
|---|---|---|
| DHCP Assignment | Automatic IP assignment | Successful |
| DNS Resolution | www.lab.com resolves to 203.0.113.10 | Successful |
| Static NAT | 192.168.10.2 translated to 203.0.113.2 | Successful |
| Dynamic NAT | Internal IP translated using NAT pool | Successful |
| PAT | Multiple internal devices share public IP | Successful |
| External Server Connectivity | Successful communication | Successful |

## Screenshots

1. 01-Topology.png
2. 02-DHCP-IP-Configuration.png
3. 03-DNS-Resolution.png
4. 04-NAT-Translations.png
5. 05-Ping-Success.png

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Learning Outcomes

- Understood automatic IP address assignment using DHCP.
- Learned DNS name resolution.
- Understood private and public IP addresses.
- Practiced Static NAT, Dynamic NAT, and PAT configuration.
- Learned how to verify NAT translations.
- Practiced network connectivity testing and troubleshooting.
