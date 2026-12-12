# NetResilience – Enterprise Multi-Area OSPF Network Design & Failure Recovery

A hands-on enterprise network simulation project built using **Cisco Packet Tracer**, demonstrating multi-area OSPF routing, MD5 authentication, network connectivity, and link failure recovery.

## Project Overview

NetResilience simulates an enterprise network connecting a Head Office, Data Center, and Branch network through a five-router topology.

The project focuses on dynamic routing, OSPF area design, route verification, authentication, and alternate-path selection during link failures.

## Network Topology

![NetResilience Network Topology](Topology/network-topology.png)

**Network Components:**
- 5 Cisco 2911 Routers
- 3 End Devices (PCs)
- OSPF Areas 0, 1, and 2
- Multi-Area OSPF with two Area Border Routers (ABRs)

## Technologies & Features

- Cisco Packet Tracer
- Multi-Area OSPF Configuration
- OSPF Router ID Configuration
- OSPF MD5 Authentication
- OSPF Neighbor Adjacency Verification
- Routing Table Analysis
- End-to-End Connectivity Testing
- Link Failure and Alternate-Path Testing

## IP Addressing Plan

| Device | Interface / Network | IP Address |
|---|---|---|
| HO-R1 | G0/0 | 192.168.10.1/24 |
| HO-R1 | G0/1 | 10.0.12.1/30 |
| HO-R1 | G0/2 | 10.0.13.1/30 |
| DC-R2 | G0/0 | 10.0.24.1/30 |
| DC-R2 | G0/1 | 10.0.12.2/30 |
| DC-R2 | G0/2 | 192.168.20.1/24 |
| DC-R3 | G0/2 | 10.0.13.2/30 |
| DC-R3 | G0/1 | 10.0.35.1/30 |
| BR1-R4 | G0/0 | 192.168.30.1/24 |
| BR1-R4 | G0/1 | 10.0.24.2/30 |
| BR1-R4 | G0/2 | 10.0.45.1/30 |
| BR1-R5 | G0/1 | 10.0.35.2/30 |
| BR1-R5 | G0/2 | 10.0.45.2/30 |

## OSPF Design

| Router | Router ID | Role |
|---|---|---|
| HO-R1 | 1.1.1.1 | Internal Router |
| DC-R2 | 2.2.2.2 | ABR |
| DC-R3 | 3.3.3.3 | Internal Router |
| BR1-R4 | 4.4.4.4 | ABR |
| BR1-R5 | 5.5.5.5 | Internal Router |

- Area 0: Backbone network
- Area 1: Data Center LAN – 192.168.20.0/24
- Area 2: Branch LAN – 192.168.30.0/24

## Verification & Testing

The following tests were performed in Cisco Packet Tracer:

1. OSPF neighbor adjacency verification.
2. OSPF routing table verification.
3. MD5 authentication verification.
4. End-to-end PC connectivity testing.
5. Two router-link failure scenarios.
6. Traceroute verification of alternate paths.
7. Connectivity and OSPF adjacency checks after recovery.

## Repository Structure

```text
NetResilience/
├── README.md
├── Topology/
├── Packet-Tracer/
├── Configurations/
├── Verification/
└── Failure-Testing/
```

## Project Files

- **Packet-Tracer:** Complete `.pkt` simulation file.
- **Configurations:** Router configuration files.
- **Verification:** OSPF, routing, authentication, and connectivity evidence.
- **Failure-Testing:** Link failure screenshots and recovery documentation.

## Learning Outcomes

Through this project, I strengthened my practical understanding of multi-area OSPF, dynamic routing, network troubleshooting, authentication, and routing convergence.

## Tools Used

**Cisco Packet Tracer | Cisco IOS | OSPF | Networking Fundamentals**

---

*This project is an educational network simulation developed using Cisco Packet Tracer.*