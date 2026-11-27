# 🌐 TechNova Solutions - Enterprise Network Design

![TechNova Topology](/TechNova-Network-Design/images/TechNova.png)

## 📖 Project Overview
This repository contains the complete design and implementation of an enterprise network for **TechNova Solutions**, built using Cisco Packet Tracer. The project connects a 3-floor Headquarters (HQ) with a remote Branch Office and an Edge Router for Internet access. 

The network features a **dual-stack (IPv4 & IPv6)** architecture, **Multi-Area OSPF**, **VLSM subnetting**, **NAT/PAT**, and centralized **DHCP**.

### 🏢 Key Topology Statistics
* **3 + 1 Architecture:** 3 HQ Floors (HR, Engineering, Sales) + 1 Branch Office.
* **5 VLANs:** HR (10), Engineering (20), Sales (30), Server Farm (40), and Management (99).
* **4 OSPF Areas:** Area 0 (Backbone), Area 1 (HQ Floors 1 & 2), Area 2 (HQ Floor 3 & Servers), Area 3 (Branch).
* **2 Address Families:** IPv4 and IPv6.
* **2 ABRs:** HQ-CORE and BRANCH-RTR.

---

## 🗺️ Network Design Details

### 1. IPv4 VLSM & Subnetting
The network uses a parent block of `192.168.0.0/22` (1,024 addresses). Variable Length Subnet Masking (VLSM) was implemented to maximize efficiency (81.6% utilization).

| Segment | VLAN | Subnet | Hosts Needed | Usable |
| :--- | :--- | :--- | :--- | :--- |
| Engineering | 20 | 192.168.0.0/26 | 50 | 62 |
| HR | 10 | 192.168.0.64/27 | 30 | 30 |
| Sales | 30 | 192.168.0.96/27 | 25 | 30 |
| Branch Office | - | 192.168.0.128/27 | 20 | 30 |
| Server Farm | 40 | 192.168.0.160/28 | 10 | 14 |
| Management | 99 | 192.168.0.176/29 | 5 | 6 |
| WAN (HQ to Branch) | - | 192.168.0.184/30 | 2 | 2 |

### 2. IPv6 Addressing
Every network segment is assigned a `/64` prefix using the `2001:DB8:ACAD::/48` block. The routers utilize SLAAC and DHCPv6 to assign addresses to end devices.

| Segment | IPv6 Prefix |
| :--- | :--- |
| HR (VLAN 10) | `2001:DB8:ACAD:10::/64` |
| Engineering (VLAN 20) | `2001:DB8:ACAD:20::/64` |
| Sales (VLAN 30) | `2001:DB8:ACAD:30::/64` |
| Server Farm (VLAN 40) | `2001:DB8:ACAD:40::/64` |
| Management (VLAN 99) | `2001:DB8:ACAD:99::/64` |
| Branch LAN | `2001:DB8:ACAD:50::/64` |
| WAN Link | `2001:DB8:ACAD:A::/64` |

### 3. Routing & Switching
* **Multi-Area OSPF:** HQ-CORE (1.1.1.1) and BRANCH-RTR (2.2.2.2) act as Area Border Routers (ABRs). Area 0 is the backbone connecting all other areas.
* **OSPF Security:** MD5 authentication is enabled on the Serial WAN link (`192.168.0.184/30`).
* **Router-on-a-Stick:** HQ-CORE uses sub-interfaces (e.g., G0/1.10, G0/1.20) to route between VLANs.
* **Default Route Origination:** HQ-CORE injects the default route to the internet for all internal OSPF routers.

### 4. Edge Services & Security
* **NAT/PAT:** Configured on EDGE-RTR to translate internal private IPs (`192.168.0.0/22`) to the public IP (`203.0.113.5`).
* **DHCP Relay:** Configured on HQ-CORE sub-interfaces (`ip helper-address 192.168.0.162`) to forward requests to the centralized DHCP server in the Server Farm.
* **DHCPv6:** Local pool configured at the Branch Office on BRANCH-RTR.

---

## ⚙️ Sample Router Configurations
Full configuration files are available in the `/configs` folder. Below are key excerpts:

### HQ-CORE (ABR & OSPF)
```cisco
router ospf 1
 router-id 1.1.1.1
 network 192.168.0.184 0.0.0.3 area 0
 network 192.168.0.64 0.0.0.31 area 0
 network 192.168.0.0 0.0.0.63 area 0
 network 192.168.0.96 0.0.0.31 area 0
 passive-interface G0/1.10
 passive-interface G0/1.20
 default-information originate
```

### EDGE-RTR (NAT/PAT Edge Configuration)
*Note: The full configuration file for the edge router was not included in the provided PDF, but the design utilizes the following NAT/PAT logic as per the project documentation:*

```cisco
access-list 1 permit 192.168.0.0 0.0.3.255
ip nat inside source list 1 interface G0/0 overload
!
interface G0/1
 description Internal Link to HQ-CORE
 ip nat inside
interface G0/0
 description External Link to Internet
 ip nat outside
