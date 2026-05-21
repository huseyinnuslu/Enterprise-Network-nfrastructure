

This repository contains the design, simulation, and configuration of a comprehensive corporate network infrastructure for an enterprise consisting of a **Headquarters (HQ)** and **two remote branches**, simulated entirely on **Cisco Packet Tracer**.

## 🛠️ Key Architectural Features & Protocols

- **Segmentation & Switching:** Designed multi-department VLANs (IT, Finance, HR) at HQ using Inter-VLAN routing (Router-on-a-Stick).
- **Routing:** Implemented **Dynamic OSPF Routing** across all WAN linkages to ensure full mesh connectivity and optimal path selection between the HQ and branches.
- **Core Network Services:** Centralized **DHCP** and **DNS/Web Server** deployment at HQ to dynamically manage IP allocations and local domain resolutions.
- **Security & Access Control (ACLs):** - Restructured traffic flow using **Access Control Lists (ACLs)** to isolate the HR department from sensitive Finance servers.
  - Restricted critical infrastructure management (Router/Switch SSH/Telnet access) exclusively to the IT VLAN.
- **Edge Security:** Configured **NAT (Network Address Translation)** at the internet gateway for secure enterprise-wide web access.
- **Wireless Mobility:** Configured enterprise wireless access points secured with **WPA2** encryption for internal laptop users.

## 📁 Repository Structure
- `/Topology/` : Cisco Packet Tracer `.pkt` source file and network topology diagrams.
- `/Configurations/` : Raw Cisco IOS startup-configs for all Routers and Switches.
- `/Documentation/` : Complete IP addressing schema and connectivity test (Ping/Traceroute) results.
