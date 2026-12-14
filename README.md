# Campus Guest, Student, Staff, and Management Access Network (Case 10)

**Computer Networks Final Project — Faculty of Computer Science (FIK), UPN Veteran Jakarta (2026)**  
**Class:** SI-A | **Group:** 6 | **Simulator:** Cisco Packet Tracer 9

---

## Project Links & Deliverables

* **Video Demonstration (YouTube):** [Watch Demo Video](https://youtu.be/HnR1w9KN-Rs)
* **Presentation Deck (Canva):** [View Presentation Slides](https://canva.link/5imteb6cujmw7gq)
* **Packet Tracer Topology:** `topology/Group6_Case10_Campus_Access_Network.pkt`
* **Final Project Report:** `docs/Group6_Case10_Final_Report.pdf`

---

## Group 6 Members

| No. | Name | Student ID (NIM) | Primary Role |
| :-: | :--- | :--- | :--- |
| 1 | Tracy Gabriella Donda Sitorus | `2510512122` | Business Context, NAT/PAT & Project Coordination |
| 2 | Ardaffa Ihsan Sulus | `2510512005` | Core Topology, VLAN/SVI Architecture & CLI Implementation |
| 3 | Kenzia Zahwa Eddyputri | `2510512121` | Collapsed-Core Design Analysis & Operational Impact |
| 4 | Khansa Khayyira Kurniawan | `2510512059` | Extended ACL Security, Negative Testing & Failure Scenarios |
| 5 | Firyal Humaira Asyaffa | `2510512082` | Centralized DHCP/DNS/Wireless Services & Functional Validation |

---

## Architecture Overview

This project implements a segmented campus access network using a **collapsed-core architecture** (`CORE-SW1` Cisco 3560-24PS + `EDGE-R1` Cisco 2911) across **five logical VLANs** and **four functional zones** (User, Core, Server, and IT Management):

* **Role-Based Segmentation (5 VLANs & VLSM):** Separates untrusted Guests, high-density Students (`/23`), Staff, isolated IT Management (`/27`), and core Servers (`/27`).
* **Inter-VLAN Routing & DHCP Relay:** `CORE-SW1` performs Layer 3 routing via Switched Virtual Interfaces (SVIs) and forwards DHCP broadcasts to `VLAN 50` using `ip helper-address 192.168.50.10`.
* **Perimeter NAT/PAT & Uplink Redundancy:** `EDGE-R1` translates internal private subnets to public IP `203.0.113.2` via PAT overload, backed by a **floating static route (AD 200)** across `10.0.13.0/30` for automatic failover.
* **Security & Observability:** Inbound Extended ACLs (`ACL-GUEST-IN`, `ACL-STUDENT-IN`, `ACL-STAFF-IN`) enforce least-privilege access at `CORE-SW1` SVIs, while device administration is restricted to **SSHv2** from `PC-IT-ADMIN` (`ACL-MGMT-ONLY`) with centralized **Syslog** logging on `MGMT-SERVER`.

---

## IP Addressing & VLAN Plan

| Zone / Segment | VLAN ID | Network / Prefix | Default Gateway | Key Hosts & Services |
| :--- | :---: | :--- | :--- | :--- |
| **Guest** | `VLAN 10` | `192.168.10.0/24` | `192.168.10.1` | `SW-GUEST`, `AP-GUEST` (`Campus-Guest`, Open, Internet-only via ACL) |
| **Student** | `VLAN 20` | `192.168.20.0/23` | `192.168.20.1` | `SW-STUDENT`, `AP-STUDENT` (`Campus-Student`, WPA2-PSK) |
| **Staff** | `VLAN 30` | `192.168.30.0/24` | `192.168.30.1` | `SW-STAFF`, `AP-STAFF` (`Campus-Staff`, WPA2-PSK) |
| **IT Management** | `VLAN 40` | `192.168.40.0/27` | `192.168.40.1` | `PC-IT-ADMIN` (`.10`), Switch Management SVIs (`.2`–`.5`) |
| **Server Zone** | `VLAN 50` | `192.168.50.0/27` | `192.168.50.1` | `DHCP-DNS` (`.10`), `MGMT-SERVER` (`.13`), `ACADEMIC` (`.20`), `STAFF-APP` (`.21`) |
| **Primary Uplink** | — | `10.0.12.0/30` | — | `EDGE-R1` `Gi0/1` (`.1`) $\leftrightarrow$ `CORE-SW1` `Gi0/1` (`.2`) |
| **Backup Uplink** | — | `10.0.13.0/30` | — | `EDGE-R1` `Gi0/2` (`.1`) $\leftrightarrow$ `CORE-SW1` `Gi0/2` (`.2`) — Floating Static AD 200 |
| **ISP WAN** | — | `203.0.113.0/30` | `203.0.113.1` | `EDGE-R1` `Gi0/0` (`.2`) $\leftrightarrow$ `ISP-ROUTER` (`.1`), `INTERNET-WEB` (`8.8.8.8`) |

---

## Validation Summary

* **Total Tests Executed:** 17 (`6 Functional` PASS, `9 Security` PASS, `2 Availability`: `T-A01` uplink failover PASS, `T-A02` single DHCP-DNS server outage FAIL)
* **Requirements Met:** **9 / 10 MUST requirements** (`Conditional Accept` — `R-10` AAA/RADIUS & Guest rate-limiting and server redundancy documented in the future roadmap)

### Simulation Credentials (Packet Tracer)
* **Device SSH Login (`admin`, Privilege 15):** `AdminPass123`
* **Wi-Fi (`Campus-Student` / `Campus-Staff`):** `StudentPass123` / `StaffPass123` (`Campus-Guest` is Open)
