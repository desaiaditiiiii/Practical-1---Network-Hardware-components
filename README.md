
# Computer Networks – Practical 1

## Identification of Network Hardware Components and Troubleshooting Connectivity Issues in a Small Office Network

## Overview

This practical focuses on understanding computer network hardware components, network configuration, diagnostic commands, and troubleshooting common connectivity issues in a small office network.

It covers the basic concepts required to understand how devices communicate and how network-related problems can be identified and resolved.

## Objectives

- Understand the basic working of a computer network.
- Identify network hardware components such as NICs, switches, routers, and cables.
- Understand basic network configuration.
- Learn important network diagnostic commands.
- Identify and troubleshoot common network connectivity problems.
- Understand how a small office network operates.

## Topics Covered

### 1. Basic Network Concepts
- Local Area Network (LAN)
- Wide Area Network (WAN)
- Network Topologies:
  - Star Topology
  - Bus Topology
  - Ring Topology
  - Mesh Topology

### 2. Network Hardware Components
- Network Interface Card (NIC)
- Network Switch
- Router
- Network Cables:
  - Twisted Pair Cable
  - Coaxial Cable
  - Fiber Optic Cable
- MAC Address

### 3. Network Configuration
- IP Address (IPv4 and IPv6)
- Private and Public IP Addresses
- Subnet Mask
- Default Gateway
- DNS (Domain Name System)
- DHCP (Dynamic Host Configuration Protocol)
- DORA Process
- Static IP and Dynamic IP

### 4. Network Diagnostic Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration |
| `ipconfig /all` | Displays detailed network information |
| `ipconfig /release` | Releases DHCP-assigned IPv4 configuration |
| `ipconfig /renew` | Requests a new IPv4 configuration |
| `ipconfig /flushdns` | Clears DNS cache |
| `ping` | Tests network reachability |
| `tracert` | Displays the route to a destination |
| `nslookup` | Checks DNS resolution |
| `getmac` | Displays MAC addresses |
| `arp -a` | Displays the ARP cache |
| `netstat -an` | Displays network connections and listening ports |
| `route print` | Displays the IP routing table |

### 5. Network Troubleshooting

Common network problems covered:

- No Internet Connection
- DNS Resolution Failure
- Incorrect IP Address
- Communication Failure Between Computers
- Slow Network Connection

The practical also explains a systematic troubleshooting process, from identifying the problem to verifying the solution.

### 6. Small Office Network Implementation

The practical explores a small office network containing:

- Five Computers
- One Network Printer
- One Network Switch
- One Router
- Ethernet Cables
- Internet Connection

It explains network architecture, sample IP configuration, network setup, and connectivity testing.

## Network Testing

The following commands are used to test network connectivity:

```bash
ipconfig
ping 127.0.0.1
ping 192.168.1.1
ping 192.168.1.11
ping 8.8.8.8
nslookup google.com
```

## Learning Outcomes

After completing this practical, we understand:

- How computer networks operate.
- The functions of different networking hardware components.
- How IP addresses and network configuration work.
- How to use Windows network diagnostic commands.
- How to identify and troubleshoot common network problems.
- How a small office network is structured and implemented.

## Applications of Computer Networks

- Offices and businesses
- Educational institutions
- Hospitals
- Banks
- Resource and information sharing

## Conclusion

This practical provides an understanding of computer networking, hardware components, network configuration, and diagnostic commands. It also introduces common connectivity problems and systematic troubleshooting methods used in small office networks.

---

**Subject:** Computer Networks  
**Practical:** 01  
**Domain:** Computer Networking
