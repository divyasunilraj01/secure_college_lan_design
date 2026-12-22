# Secure LAN Design for a Three-Level College Building

A group design project for a secure, redundant campus LAN: collapsed-core topology, 14 VLANs, a next-generation firewall with ACL policy, 802.1X network access control, and a virtualised server environment.

![Focus](https://img.shields.io/badge/focus-Secure%20Network%20Design-blue) ![Type](https://img.shields.io/badge/type-Group%20project-lightgrey) ![Status](https://img.shields.io/badge/status-design%20complete-green)

## My Contribution

This was a group project. I was responsible for:

- **Firewall design:** platform selection, placement, high availability, DMZ, security features, NAT, rule and ACL policy, and monitoring
- **Server infrastructure:** service planning, virtualisation, capacity and storage sizing, backup and resilience, print services, and patch panels

The switching, routing, wireless and cabling sections were completed by other group members, so they are summarised here for context only.

## Overview

A college network serves students, staff, guests, servers, CCTV, door access and building systems on the same infrastructure. A flat network would let one compromised student device reach sensitive systems. This design separates those groups logically and enforces who may communicate with whom.

The design covers Layers 1 to 3 and combines brownfield (reusing existing equipment where suitable) and greenfield (new equipment where needed) requirements, informed by a visit to the college data centre.

## Architecture

![Topology](docs/topology.png)
<!-- TODO: add a sanitised topology diagram to docs/topology.png, or delete this image line -->

**Extended star with a collapsed backbone**

- **Core and distribution (merged):** two Cisco Catalyst switches joined by a 100 Gbps fibre link, performing inter-VLAN routing and enforcing internal ACLs
- **Access layer:** an identical pair of edge switches in each of 14 wiring closets (one PoE, one non-PoE), with two 10 Gbps uplinks to the core
- **Perimeter:** WAN router, then firewall pair, then core
- **Server room:** virtualised hosts and shared storage on dedicated VLANs

## VLAN Segmentation

14 VLANs, each a /24 within a private range, routed on the core switches:

| VLAN | Purpose | VLAN | Purpose |
|---|---|---|---|
| 10 | Network management | 80 | Fire and building systems |
| 20 | Staff | 90 | Access control and swipe cards |
| 30 | Students | 100 | Guest Wi-Fi |
| 40 | Computing labs | 110 | Wireless AP management |
| 50 | Servers | 120 | Backup infrastructure |
| 60 | Printers | 130 | AV and projectors |
| 70 | CCTV | 140 | IT administration |

---

# Firewall Design (my section)

## Platform choice

Three firewall types were compared: packet filtering (Layers 3 and 4 only), stateful inspection (tracks connection state), and next-generation (adds application control, IPS, malware protection and web filtering). A **next-generation firewall** was chosen because a university network needs more than port-based filtering.

The design reuses a **Fortinet FortiGate** appliance already available in the college, which cuts cost and keeps compatibility with the existing log analyser. The datasheet shows a large gap between raw firewall throughput (up to 80 Gbps) and threat-protection throughput (about 5 Gbps), so the design does not assume full inspection at line rate. Suitability must be confirmed against measured traffic. Because the platform is nearing the end of vendor support, it is treated as a **transitional** choice with migration planned.

## Placement and traffic flow

```
Internet -> ISP handoff -> Router -> Firewall -> Core switches -> Access switches -> Devices
```

- The firewall inspects traffic entering and leaving the campus
- Inter-VLAN traffic is routed on the core and controlled by extended ACLs, so a 100 Gbps core is not forced through the firewall
- Where stateful inspection is needed between sensitive internal networks, routing is designed to send that traffic through the firewall

## High availability and DMZ

- **Active-passive HA pair** with dedicated heartbeat links, configuration and session synchronisation, redundant connections and separate UPS-backed power. HA improves reliability but does not double throughput.
- **DMZ:** public-facing services such as the college web server sit in a separate firewall-controlled segment, reachable over HTTPS without direct access to internal databases. This required adding a DMZ VLAN beyond the original 14.

## Security features

| Feature | Purpose |
|---|---|
| Stateful inspection | Permits legitimate return traffic for established connections |
| Intrusion prevention (IPS) | Blocks traffic matching known attack signatures |
| Application control | Identifies applications rather than relying on port numbers |
| Web filtering and malware protection | Blocks malicious sites and files |
| TLS inspection | Inspects encrypted traffic, on authorised university devices only, with user privacy in mind |
| IPsec VPN with MFA | Encrypted remote access for authorised staff |
| Identity-based policy | Rules based on authenticated users or groups |
| NAT / PAT | Private addressing translated at the perimeter |

## Rule and ACL policy

Rules are built from five components: source, destination, protocol, port and action. Policies are processed in order with the first match winning, and the final rule is **default deny**, following least privilege. Representative policy:

| Source | Destination | Port | Action | Enforced on |
|---|---|---|---|---|
| Student VLAN | Management, access control and IT admin VLANs | Any | Deny | Core |
| Students and labs | Approved academic servers | TCP 443 | Allow | Core |
| Guest VLAN | Approved DNS server | TCP/UDP 53 | Allow | Core |
| Guest VLAN | Other internal networks | Any | Deny | Core |
| IT admin VLAN | Management VLAN | TCP 22, 443 | Allow | Core |
| Swipe-card VLAN | Unauthorised destinations | Any | Deny | Core |
| Internet | DMZ web server | TCP 443 | Allow | Firewall |
| Internet | Internal LAN (unsolicited) | Any | Deny | Firewall |
| Any | Unmatched destinations | Any | Deny | Both |

Supporting services (DNS, DHCP relay, RADIUS, NTP) must also be permitted, and return traffic considered because standard ACLs are stateless.

## Monitoring and management

- Logs, IPS alerts, malware detections, VPN activity and configuration changes collected centrally by the existing log analyser
- Firewall management interface in the management VLAN, with administration limited to the IT admin VLAN
- Individual admin accounts, MFA, NTP, supported firmware, encrypted configuration backups
- **Pre-deployment testing:** rule behaviour, HA failover, logging, and inspected-traffic performance

---

# Server Infrastructure (my section)

## Services planned

Directory and sign-in (2), DHCP and DNS (2), network access control (2), learning platform and student records (application servers plus duplicate database), file servers (2) and print server (1), library and examinations, CCTV recording, public web server (in the DMZ), door access control, firewall log analyser (existing), and monitoring and backup. Email is bought as a cloud service, so no on-site mail server is needed.

## Deployment options compared

Three options were scored against weighted criteria (cost, reliability, control of student data, room to grow, skills needed):

| Option | Weighted score (out of 5) |
|---|---|
| A. One physical server per service | 3.05 |
| **B. Virtual servers on site** | **4.10** |
| C. Mostly cloud | 3.20 |

Option B scored highest and stayed highest when the weights were shifted by ten percentage points. A hybrid of B and C is recommended: student records stay on premises for data-protection reasons, while email and encrypted off-site backups use the cloud. The scores are judgement-based, not measured data.

## Capacity and storage

- Planning assumptions: about 3,750 users, 8,000 to 10,000 devices
- Three-host virtualisation cluster, sized so any one host can fail without stopping services
- Storage estimate of about 130 to 160 TB for production, and 200 TB or more for backup
- Fast storage for databases and virtual servers, cheaper storage for files and CCTV footage

## Resilience and backup

- Core services deployed in redundant pairs across the cluster
- **3-2-1 backup:** three copies, two media types, one encrypted off-site or cloud copy
- Proposed recovery objectives: RTO 4 hours, RPO 1 hour (subject to management sign-off)
- A second room holds backup equipment and spare switching to survive a fire or flood in the main room
- Dual power supplies on UPS-backed circuits
- Older hardware reassigned to an isolated teaching-lab VLAN, away from production

## Print services and patching

- About 25 network printers on a dedicated VLAN, with a central print server, student quotas, usage logging and card-based secure release
- Labelled copper and fibre patch panels in each server rack, so faults can be isolated without disturbing permanent cabling

## Risks identified

| Risk | Mitigation |
|---|---|
| Counts are estimates, with no full survey | Physical survey and full inventory before procurement |
| Room power, cooling or space limits | Audit first, move backup racks to the second room or use more cloud |
| Legacy hardware failure | Isolate in the lab VLAN, keep out of production |
| Firewall platform end of support | Schedule replacement before support ends |
| Student data privacy in the cloud | Keep live records on premises, cloud only for email and encrypted backups |
| Single primary server room | Secondary equipment in another room plus off-site replication |

---

## Level 3 Floor Plan

![Level 3 LAN design](docs/level3-floor-plan.png)

Proposed wiring closets (green), fibre risers to the main distribution frame on Level 2, and 70 m horizontal cabling limits on Level 3. Positions are approximate and would be confirmed by a site survey.

## Limitations

- Desk study and one site visit. Quantities, cable lengths and storage needs must be confirmed by a physical survey
- Design only. Nothing was deployed or tested on live equipment

## Skills Demonstrated

Firewall architecture and policy design, ACL design with least privilege, high availability, DMZ design, server virtualisation and capacity planning, backup and disaster recovery planning (RTO and RPO), risk assessment, option appraisal, and technical documentation within a team.

## Repository Contents

```
.
├── README.md
└── docs/
    ├── topology.png
    └── level3-floor-plan.png
```

## Disclaimer

Educational design project produced as part of a group assignment. Details have been generalised and do not describe any real organisation's current network or security posture.

## License

CC BY 4.0
