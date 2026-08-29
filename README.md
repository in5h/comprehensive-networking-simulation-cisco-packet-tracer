# Comprehensive Multi-Protocol Enterprise Network Simulation

> **Cisco Packet Tracer | IPv4 | VLSM | RIP | OSPF | EIGRP | DHCP | NAT | ACL | Route Redistribution**

A comprehensive enterprise network simulation designed and implemented in **Cisco Packet Tracer**, demonstrating multi-protocol routing, hierarchical network segmentation, efficient IPv4 addressing, network services, security controls, and interoperability between independent routing domains.

The topology consists of multiple interconnected network blocks, each operating with a designated dynamic routing protocol. **Route redistribution** is implemented at protocol boundaries to provide end-to-end connectivity across the heterogeneous routing environment.

---

## Overview

The objective of this project was to design and deploy a scalable, segmented network capable of supporting:

* Dynamic routing across multiple routing domains
* Efficient IPv4 address allocation using VLSM
* Automatic host configuration through DHCP
* Private-to-public address translation using NAT
* Access control through router-based ACLs
* Network-wide email communication
* Interoperability between RIP, OSPF, and EIGRP
* End-to-end connectivity and configuration validation

The implementation emphasizes practical **network engineering, routing, security, and troubleshooting concepts** rather than relying on a single routing protocol or flat network architecture.

---

## Network Architecture

The network is divided into four routing domains:

| Domain  | Networks | Routing Protocol | Routers |
| ------- | -------- | ---------------- | ------: |
| Block 1 | A, B, C  | RIP v2           |       5 |
| Block 2 | D, E, F  | OSPF Area 1      |       7 |
| Block 3 | G, H, I  | EIGRP            |       5 |
| Block 4 | J, K     | OSPF Area 2      |       5 |

This architecture provides a practical demonstration of operating and integrating **multiple independent routing protocols within a single network infrastructure**.

---

## Routing Implementation

### RIP v2

**Block 1 — Networks A, B and C**

RIP version 2 was implemented across the first routing domain. Router interfaces were configured according to the assigned VLSM subnets, followed by route propagation and connectivity testing between non-directly connected networks.

### OSPF Area 1

**Block 2 — Networks D, E and F**

OSPF was deployed as a dedicated routing domain using **Area 1**. The implementation provides dynamic route discovery and connectivity between the participating routers and networks.

### EIGRP

**Block 3 — Networks G, H and I**

EIGRP was configured across the third routing domain. Connectivity and route propagation were verified between participating networks.

### OSPF Area 2

**Block 4 — Networks J and K**

A separate OSPF routing domain was implemented for the final block, creating an additional routing boundary within the overall topology.

---

## Route Redistribution

Because the topology contains multiple routing protocols, redistribution was required to exchange routing information between routing domains.

Redistribution points were implemented at:

```text
Router 15
RIP ↔ OSPF Area 1

Router 21
OSPF Area 1 ↔ EIGRP

Router 29
OSPF Area 2 ↔ EIGRP
```

This enables routes learned through one protocol to become reachable through another routing domain, providing **end-to-end network connectivity across heterogeneous routing environments**.

---

## IPv4 Addressing & VLSM

**Variable Length Subnet Masking (VLSM)** was used to allocate IPv4 address space according to the host requirements of individual networks.

The addressing strategy includes:

* Subnet-specific address allocation
* Router interface addressing
* Efficient utilization of available address space
* Private addressing for selected internal networks
* DHCP-based end-device configuration

Networks **E and J** use private IP addressing and were subsequently integrated with NAT.

---

## Network Services

### DHCP

A centralized DHCP configuration was implemented to dynamically assign IP addresses to end devices.

Router interfaces were configured with DHCP helper addresses where required, allowing DHCP requests to reach the centralized server across routed network boundaries.

### NAT

NAT was implemented for **Networks E and J** to provide communication between private internal addressing and external networks.

The implementation demonstrates the use of address translation at the network edge while maintaining private addressing internally.

### Email Service

An email server was deployed within the first network block containing Networks A, B, and C.

The implementation includes:

* Email service activation
* Domain configuration
* User account creation
* Client-side email configuration
* Email transmission and reception testing

---

## Network Security

### Access Control Lists

Router-based ACLs were implemented to enforce access restrictions to the **web server located in Network H**.

The project requirements specified restrictions for:

* A selected PC/laptop from Network A
* A selected smartphone from Network E
* A selected smartphone from Network J
* All devices within Network D

ACL rules were applied at the appropriate router interface and subsequently validated through connectivity testing.

This demonstrates the practical use of **traffic filtering and access-control policies at the routing layer**.

---

## Validation & Testing

Each major implementation phase was followed by functional testing within Cisco Packet Tracer.

### Routing Validation

* RIP route propagation
* OSPF route propagation
* EIGRP route propagation
* Inter-domain connectivity
* Redistribution verification

### Services Validation

* DHCP address assignment
* NAT connectivity
* Email transmission and reception

### Security Validation

* ACL permit/deny behavior
* Restricted access to the Network H web server
* Connectivity from authorized network segments

Cisco Packet Tracer PDUs and connectivity tests were used to validate communication between directly and non-directly connected networks.

---

## Technology Stack

| Category            | Technologies                                   |
| ------------------- | ---------------------------------------------- |
| Network Simulator   | Cisco Packet Tracer                            |
| Addressing          | IPv4, VLSM                                     |
| Routing             | RIP v2, OSPF, EIGRP                            |
| Routing Integration | Route Redistribution                           |
| Network Services    | DHCP, NAT                                      |
| Security            | ACL                                            |
| Application Service | Email / SMTP                                   |
| Testing             | Cisco Packet Tracer PDU / Connectivity Testing |

---

## Repository Structure

```text
.
├── README.md
│
├── packet-tracer/
│   └── enterprise-network.pkt
│
├── documentation/
│   └── project-report.pdf
│
├── screenshots/
│   ├── topology.png
│   ├── ip-addressing.png
│   ├── rip.png
│   ├── ospf-area-1.png
│   ├── eigrp.png
│   ├── ospf-area-2.png
│   ├── redistribution.png
│   ├── nat.png
│   ├── dhcp.png
│   ├── acl.png
│   └── email.png
│
└── configurations/
    └── router-configurations.txt
```

---

## Project Outcomes

This implementation provided practical experience with:

* Enterprise network topology design
* IPv4 subnetting and VLSM
* Dynamic routing protocol configuration
* Multi-protocol routing environments
* Route redistribution
* DHCP and centralized network services
* NAT configuration
* Router-based traffic filtering
* Network segmentation
* Connectivity testing and troubleshooting
* Cisco IOS CLI configuration

---

## Project Documentation

The complete project report contains the detailed addressing calculations, topology implementation, configuration procedures, screenshots, and testing results.

**Project:** Comprehensive Multi-Protocol Networking Simulation
**Platform:** Cisco Packet Tracer
**Course:** Computer Networks

---

## Author

**Insharah Aman**

BS Cybersecurity
FAST-NUCES

---

## Disclaimer

This repository contains a **simulated network environment created in Cisco Packet Tracer for educational and portfolio purposes**. The topology and configurations are intended to demonstrate networking concepts and practical implementation techniques in a controlled environment.

---

### Skills Demonstrated

`Computer Networks` · `Cisco Packet Tracer` · `IPv4` · `VLSM` · `RIP` · `OSPF` · `EIGRP` · `DHCP` · `NAT` · `ACL` · `Route Redistribution` · `Network Security` · `Network Troubleshooting`
