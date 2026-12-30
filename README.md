# pfsense-suricata-homelab
Enterprise network segmentation and Intrusion Detection System (IDS) lab built with pfSense, Suricata, and Kali Linux on Hyper-V.
# Enterprise Network Segmentation & Intrusion Detection Lab (pfSense + Suricata)

## 📋 Project Overview
This project demonstrates the design, deployment, and validation of an isolated virtualized network security environment using **Hyper-V**, **pfSense Firewall**, **Suricata IDS**, and **Kali Linux**. The objective is to simulate internal network segmentation, enforce perimeter firewall rules, and detect active reconnaissance attacks in real time.

## 🏗️ Network Architecture
- **Hypervisor:** Windows 11 Pro Hyper-V
- **WAN Interface (`hn0`):** Connected via NAT (`Default Switch`) to provide controlled outbound internet access.
- **LAN Interface (`hn1`):** Isolated private virtual switch (`vSwitch-LAN` - `192.168.10.0/24`) with DHCP enabled (`192.168.10.100 - 192.168.10.200`).
- **Security Gateway:** pfSense Community Edition with hardware offloading disabled for accurate packet inspection.
- **Audit / Attack Endpoint:** Kali Linux (`192.168.10.100`) isolated inside the LAN segment.

## 🛠️ Implementation & Evidence

### 1. Firewall Deployment & System Configuration
Configured pfSense as the primary security gateway with custom DNS resolvers (`1.1.1.1`, `8.8.8.8`), NTP synchronization, and secure HTTPS web administration accessible exclusively from the internal LAN.

![pfSense System Information](pf1.jpg)

### 2. Network Interface Segmentation & Routing
Verified active full-duplex links across both `WAN` and `LAN` interfaces, ensuring all traffic from the internal Kali Linux client routes through the firewall.

![pfSense Network Interfaces](pf2.jpg)

### 3. Intrusion Detection System (Suricata IDS) & Attack Simulation
- Installed **Suricata** on pfSense and enabled the **ETOpen Emerging Threats** ruleset.
- Activated packet inspection on the `LAN (hn1)` interface.
- Executed a simulated SYN stealth and service-detection reconnaissance scan from Kali Linux (`192.168.10.100`) targeting the gateway (`192.168.10.1`):
  ```bash
  sudo nmap -sS -A -T4 192.168.10.1
  ```
- **Result:** Suricata successfully inspected the TCP/HTTP payloads and triggered Priority 1 alerts (`ET SCAN Possible Nmap User-Agent Observed`, SID `1:2024364`).

![Suricata IDS Alerts](pf3.png)
![Suricata Alert Details](pf4.png)
## 🎯 Key Skills Demonstrated
- Virtualized Network Architecture & Segmentation (Hyper-V, Private vSwitch)
- Next-Generation Firewall Administration (pfSense, DHCP, DNS, NAT)
- Intrusion Detection & Rule Management (Suricata, ETOpen Rules)
- Network Reconnaissance & Traffic Analysis (Nmap, TCP/IP)
