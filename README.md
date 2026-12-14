# Multi-Site Enterprise Network & Spine-Leaf Data Center (Cisco Packet Tracer)

A resilient, security-hardened enterprise network simulation built in **Cisco Packet Tracer**. This topology connects two multi-tier branch campuses (**Office A** and **Office B**) to a **2-Spine / 3-Leaf Data Center** over a **Dual-ISP GRE over IPsec WAN**, featuring dual-stack IPv4/IPv6 routing, centralized enterprise services, WLC wireless segmentation, and end-to-end Layer 2/Layer 3 security hardening.

---

## 1. Architecture Overview

* **Campus Layer (Office A & Office B):** Three-tier hierarchical design (**ASW1–5** Access, **DSW1–4** Distribution, **CSW1–2** Core) with **LACP EtherChannel**, **Rapid-PVST+**, and **HSRP** active/standby gateway load balancing.
* **WAN Edge:** Dual-ISP redundancy (R1/R2 to DC-R1/DC-R2) with **GRE over IPsec** encrypted tunnels and NAT/PAT breakout.
* **Data Center Fabric:** **2-Spine / 3-Leaf** ECMP fabric running **OSPF Area 30** with route summarization (**10.30.0.0/16**) into Area 0.
* **Wireless:** Centralized **WLC/CAPWAP** architecture (**WLC1–2**, **AP1–2**) using DHCP Option 43 discovery and WPA2-PSK (AES) on dedicated **VLAN 30**.

---

## 2. IP Addressing & VLAN Plan

| Location / Tier | VLAN / Role | Subnet (IPv4) | Gateway / HSRP VIP |
| :--- | :--- | :--- | :--- |
| **Office A** | VLAN 10 (Data) | **10.10.10.0/24** | **10.10.10.254** (HSRP) |
| **Office A** | VLAN 20 (Voice) | **10.10.20.0/24** | **10.10.20.254** (HSRP) |
| **Office A** | VLAN 30 (Wireless) | **10.10.30.0/24** | **10.10.30.254** (HSRP) |
| **Office A** | VLAN 99 (Management) | **10.10.99.0/24** | **10.10.99.254** (HSRP) |
| **Office B** | VLAN 10 / 20 / 30 / 99 | **10.20.{10,20,30,99}.0/24** | **10.20.x.254** (HSRP) |
| **Campus Unused** | VLAN 999 (Unused Ports) | Unrouted | Shutdown ports |
| **Data Center (Leaf1)** | VLAN 100 (Core Services) | **10.30.100.0/24** | **10.30.100.1** |
| **Data Center (Leaf2)** | VLAN 200 (Monitoring) | **10.30.200.0/24** | **10.30.200.1** |
| **Data Center (Leaf3)** | VLAN 250 (Applications) | **10.30.250.0/24** | **10.30.250.1** |
| **Dual-Stack IPv6** | Office A → Core → WAN | **2001:db8:10:10::/64** → **2001:db8:99::/64** | **fe80::1** (**DSW2**) |

### Centralized Data Center Servers

| Server | IP Address | Function |
| :--- | :--- | :--- |
| **DHCP-Server** | **10.30.100.11** | Centralized pools & Option 43 via **ip helper-address** |
| **DNS-Server** | **10.30.100.12** | Internal **corp.local** resolution (**portal.corp.local**, **ftp.corp.local**) |
| **Syslog / NTP** | **10.30.200.11** | Centralized event logging (UDP 514) & time sync (UDP 123) |
| **SNMP-Server** | **10.30.200.12** | SNMPv2c polling & MIB monitoring (**CorpRO**) |
| **Web-Server** | **10.30.250.11** | Corporate portal (**http://portal.corp.local**) |
| **FTP-Server** | **10.30.250.12** | Authenticated file server (**ftp.corp.local**) |

---

## 3. Key Technologies & Security Hardening

* **Routing & Switching:** Multi-Area OSPF (**Area 0, 10, 20, 30**), OSPF ECMP, route summarization, HSRP with preemption, LACP EtherChannel (**Po1**), Rapid-PVST+, and dual-stack IPv6 static/default routing.
* **Management Plane Security:** SSHv2 (2048-bit RSA), Telnet disabled, Standard VTY ACL (**MGMT-SSH-ONLY**), **enable secret**, **service password-encryption**, MOTD banners, and **exec-timeout**.
* **Layer 2 Access Hardening (ASW1–5):** DHCP Snooping (rate limiting + Option 82 disabled), Dynamic ARP Inspection (DAI), Port Security (**maximum 2**, **sticky**, **violation restrict**), and unused ports shut down in VLAN 999.
* **Data Center Segmentation (Leaf1–3):** Outbound Extended ACLs (**DC-LEAF1-SERVICES**, **DC-LEAF2-MGMT**, **DC-LEAF3-APPS**) enforcing least-privilege access per server tier (e.g., blocking wireless VLAN 30 from FTP and blocking user subnets from Syslog/SNMP).

---

## 4. Verification Highlights

* **IPsec WAN Encryption:** Verified active SAs and incrementing **pkts encaps** / **pkts decaps** via **show crypto ipsec sa**.
* **Redundancy & Failover:** Verified HSRP active/standby split (**show standby brief**), LACP bundle **Po1(SU)** (**show etherchannel summary**), and dual equal-cost OSPF paths.
* **End-to-End Services:** Verified wireless **PC1** (**VLAN 30**) resolving and loading **http://portal.corp.local**, **PC4** (**VLAN 10**) accessing **ftp.corp.local** and pinging IPv6 **2001:db8:99::1**, and live logs populating on **Syslog-Server**.

---

## 5. Repository Structure

```text
├── README.md
├── topology/
│   ├── project1.pkt
│   └── topology_diagram.png
└── screenshots/
    ├── 01_hsrp_lacp_verification.png
    ├── 02_ipsec_verification.png
    ├── 03_dhcp_security_acl.png
    ├── 04_wireless_portal_syslog.png
    └── 05_ospf_verification.png
```
