# Enterprise Network Design & ASA Firewall Security Lab

## 1. Network Topology & Design Logic
This lab simulates a secure corporate network utilizing a 3-tier hierarchical design (Access, Distribution, and Core) to achieve network segmentation, high availability, and perimeter security. 

### Hardware Components:
* **Core Switch:** Cisco Catalyst 3650 (Layer 3 Switch)
* **Access Switches:** Cisco Catalyst 2960
* **Firewall:** Cisco ASA 5506-X
* **Edge Router:** Cisco 2911
* **Simulation Environment:** Cisco Packet Tracer

## 2. VLAN & Subnet Architecture
Internal traffic is segmented into specific VLANs to isolate broadcast domains. Inter-VLAN routing is handled entirely by the **L3 Core Switch** using SVIs (Switch Virtual Interfaces) to process local traffic at wire-speed and prevent bottlenecking the firewall.

| Department | VLAN ID | Subnet | Gateway (SVI) |
| :--- | :--- | :--- | :--- |
| Finance | VLAN 10 | `10.10.10.0/24` | `10.10.10.1` |
| Engineering (ENG) | VLAN 20 | `10.10.20.0/24` | `10.10.20.1` |
| Sales | VLAN 30 | `10.10.30.0/24` | `10.10.30.1` |
| Server Farm | VLAN 50 | `10.10.50.0/24` | `10.10.50.1` |

### Core Services Configuration:
* **DHCP Server:** Configured directly on the L3 Core Switch to dynamically allocate IPs to internal VLANs.
* **IP Exclusions:** Reserved `10.10.X.1` to `10.10.X.10` in each pool for static network assets (printers, switches, and server interfaces).

## 3. Core Switch Topology & Server Farm Protection
All branch switches and the internal Server Farm connect directly to the central Cisco 3650 Core Switch. 

![Network Topology](./network-topology.png)

### Hardening the Server Room (VLAN 50):
To protect sensitive company data, a Standard Access Control List (ACL) was applied to the Server Farm interface:
* **Requirement:** Only the Engineering Department (`VLAN 20`) is allowed to access the servers.
* **Implementation:**
  ```cisco
  access-list 10 permit 10.10.20.0 0.0.0.255
  access-list 10 deny 10.10.10.0 0.0.0.255
  access-list 10 deny 10.10.30.0 0.0.0.255
  interface vlan 50
   ip access-group 10 out
