# OPNsense Multi-Site Firewall & Routing Lab (Annaba – Constantine)
![Firewall](https://img.shields.io/badge/Firewall-OPNsense-D94F00?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-VMware%20Workstation-607078?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Multi--Site%20Routing%20%26%20ACL-0078D6?style=for-the-badge)

A virtualized multi-site network security lab built in **VMware** using two **OPNsense** firewalls (**Annaba** and **Constantine**) to implement inter-site routing, network segmentation, and stateful firewall policies across three subnets.

## 🎯 Lab Objectives
* Deploy and configure two OPNsense firewall VMs representing branch gateways (**Annaba** and **Constantine**).
* Connect both sites over an internal transit link (`192.168.16.0/24`) using VMware virtual networks.
* Configure static routing / gateways so end-host PCs on separate branch LANs can communicate securely.
* Enforce stateful firewall rules to control traffic between the Annaba LAN, transit network, and Constantine LAN.

## 🖥️ VMware Lab Topology & IP Plan

### Visual Architecture
```text
[PC-Annaba]              [ops1: Annaba]               [ops2: Constantine]            [PC-Constantine]
192.168.23.23 <---> .8 (VMnet3) | (VMnet2) .123 <---> .125 (VMnet2) | (VMnet0) .2 <---> 192.168.25.25
     \___ 192.168.23.0/24 ___/       \_____ 192.168.16.0/24 _____/       \___ 192.168.25.0/24 ___/
```

### Device & Interface Addressing Table

| VM / Host | Role | Interface / VMware Adapter | IP Address / Subnet | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **PC-Annaba** | Annaba LAN Host | VMnet3 | `192.168.23.23/24` | `192.168.23.8` |
| **ops1 (Annaba)** | Branch Firewall 1 | LAN: VMnet3<br>Transit/WAN: VMnet2 | `192.168.23.8/24`<br>`192.168.16.123/24` | `192.168.16.125` *(via Gateway)* |
| **ops2 (Constantine)** | Branch Firewall 2 | Transit/WAN: VMnet2<br>LAN: VMnet0 | `192.168.16.125/24`<br>`192.168.25.2/24` | `192.168.16.123` *(via Gateway)* |
| **PC-Constantine** | Constantine LAN Host | VMnet0 | `192.168.25.25/24` | `192.168.25.2` |

## ⚙️ Key Configurations Implemented
* **Interface Assignment:** Configured dedicated LAN and transit interfaces on both `ops1` (Annaba) and `ops2` (Constantine) matching their assigned VMware `VMnet` switches.
* **Inter-Site Routing:**
  * On **ops1 (Annaba)**, added a gateway pointing to `192.168.16.125` (`ops2`) and a static route to reach `192.168.25.0/24`.
  * On **ops2 (Constantine)**, added a gateway pointing to `192.168.16.123` (`ops1`) and a static route to reach `192.168.23.0/24`.
  * Disabled *"Block private networks"* on transit interfaces (`VMnet2`) so RFC 1918 traffic can pass between sites.
* **Firewall Policies:** Configured explicit pass rules on LAN and transit interfaces to allow authorized ICMP/application traffic between `192.168.23.23` and `192.168.25.25`.
* **End-to-End Verification:** Confirmed bidirectional connectivity across all hops using `ping`, `traceroute`, and OPNsense **Firewall > Log Files > Live View**.

## 📸 Screenshots & Evidence
![Annaba-Constantine OPNsense Topology](annaba-constantine-topology.drawio.png)

### OPNsense Firewall Dashboards
#### 1. ops1 (Annaba) — `192.168.23.8`
![ops1 Annaba OPNsense Dashboard](OPS_Annaba.png)

#### 2. ops2 (Constantine) — `192.168.25.2`
![ops2 Constantine OPNsense Dashboard](OPS_Constantine.png)

### End-to-End Connectivity Proof (ICMP Ping)
#### PC-Constantine (`192.168.25.25`) → PC-Annaba (`192.168.23.23`)
![Ping Constantine to Annaba](ping-constantine-to-annaba.png)

#### PC-Annaba (`192.168.23.23`) → PC-Constantine (`192.168.25.25`)
![Ping Annaba to Constantine](ping-annaba-to-constantine.png)
## 🧠 Lessons Learned & Troubleshooting
* *Learned that OPNsense blocks RFC 1918 private IP ranges by default on WAN/transit interfaces, which must be unchecked when routing private subnets across a site-to-site lab link.*
