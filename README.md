# 🛡️ Home SOC Lab — Attack Simulation & Threat Detection

A fully functional home Security Operations Center (SOC) lab built from scratch, simulating a real enterprise environment. This project covers both offensive and defensive security — executing a complete attack chain while monitoring and detecting every stage using Wazuh as the SIEM.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Virtual Machines](#virtual-machines)
- [Attack Chain](#attack-chain)
- [Wazuh SIEM Setup](#wazuh-siem-setup)
- [Custom Detection Rules](#custom-detection-rules)
- [Screenshots](#screenshots)
- [Tools & Technologies](#tools--technologies)
- [Credits](#credits)

---

## Overview

This lab simulates a vulnerable enterprise environment where I performed a full attack lifecycle — from initial reconnaissance all the way through to persistence and defense evasion — while simultaneously building custom Wazuh detection rules to catch each stage.

The goal was to understand both sides of the equation:
- **As an attacker:** how enterprise environments are compromised step by step
- **As a defender:** what logs, alerts, and indicators of compromise (IOCs) to look for in a SIEM

---

## Lab Architecture

### Network Topology

![Network Topology](architecture/network-topology.png)

The lab runs entirely on **Oracle VirtualBox** using an isolated internal network. All machines communicate over a private subnet (`10.0.0.0/24`).

### Attack Path Diagram

![Attack Path](architecture/attack-path-diagram.png)

The red arrows show the attacker's path through the environment — from initial access on a workstation, lateral movement to a second workstation, and privilege escalation up to the Domain Controller.

---

## Virtual Machines

![VirtualBox VMs](setup/virtualbox-vms.png)

| VM Name | Role | OS | IP Address |
|---|---|---|---|
| project-x-dc | Domain Controller (AD DS, DNS, DHCP) | Windows Server 2025 | 10.0.0.5 |
| project-x-win-client | Enterprise Workstation | Windows 11 Enterprise | 10.0.0.100 |
| project-x-linux-client | Enterprise Workstation | Ubuntu 22.04.5 LTS | 10.0.0.101 |
| project-x-sec-box | Security/SIEM Server | Ubuntu (Wazuh) | 10.0.0.x |
| project-x-attacker | Attack Machine | Kali Linux | 10.0.0.x |

### Domain Controller

![Windows Server DC](setup/windows-server-dc.png)

The Domain Controller runs the following roles:
- **AD DS** — Active Directory Domain Services
- **DHCP** — Dynamic Host Configuration Protocol
- **DNS** — Domain Name System
- **File and Storage Services**

---

## Attack Chain

![Attack Chain Overview](attack-chain/attack-chain-overview.png)

The full attack was executed in the following stages:

### 1. 🔍 Reconnaissance
- Tool: `nmap`
- Scanned the internal subnet to discover live hosts, open ports, and running services
- Identified the Domain Controller, Windows workstation, and Linux client

```bash
nmap -sV -sC -O 10.0.0.0/24
```

### 2. 🔓 Initial Access
- Tool: `Hydra`
- Brute-forced RDP and WinRM credentials on the Windows workstation
- Gained remote access using `xfreerdp` and `Evil-WinRM`

```bash
hydra -l administrator -P /usr/share/wordlists/rockyou.txt rdp://10.0.0.100
evil-winrm -i 10.0.0.100 -u administrator -p <password>
```

### 3. 🔀 Lateral Movement
- Moved from the initial compromised workstation to a second workstation
- Used compromised credentials and pass-the-hash techniques

### 4. ⬆️ Privilege Escalation
- Escalated privileges on the Domain Controller
- Exploited misconfigured Active Directory permissions to gain Domain Admin access

### 5. 📂 Data Exfiltration
- Accessed and exfiltrated sensitive files from the Domain Controller
- Simulated copying data to the attacker machine

### 6. 🔑 Persistence
- Created a backdoor local admin account on the Domain Controller
- Added a scheduled task to maintain access after reboot

### 7. 🛡️ Defense Evasion
- Cleared Windows Event Logs to cover tracks
- Disabled Windows Defender on compromised hosts

For a detailed step-by-step walkthrough, see [attack-chain/walkthrough.md](attack-chain/walkthrough.md).

---

## Wazuh SIEM Setup

### Dashboard Overview

![Wazuh Dashboard](wazuh/dashboard-overview.png)

Wazuh was deployed on a dedicated Ubuntu VM and configured to receive logs from all Windows and Linux agents in the environment.

### Enrolled Agents

![Wazuh Endpoints](wazuh/endpoints.png)

Three agents were enrolled and monitored:

| Agent ID | Name | IP | OS | Status |
|---|---|---|---|---|
| 001 | project-x-win-client | 10.0.0.100 | Windows 11 Enterprise | Active |
| 002 | project-x-linux-client | 10.0.0.101 | Ubuntu 22.04.5 LTS | Active |
| 003 | project-x-dc | 10.0.0.5 | Windows Server 2025 | Active |

Wazuh collected and analyzed:
- Windows Security Event Logs (Event IDs 4624, 4625, 4648, 4720, 4732, etc.)
- Sysmon logs for process creation, network connections, file changes
- Linux audit logs from the Ubuntu client

---

## Custom Detection Rules

Custom rules were written in Wazuh's XML rule format to detect each stage of the attack chain. See the full rule files here:

- [`wazuh/rules/brute-force-detection.xml`](wazuh/rules/brute-force-detection.xml)
- [`wazuh/rules/lateral-movement-detection.xml`](wazuh/rules/lateral-movement-detection.xml)
- [`wazuh/rules/persistence-detection.xml`](wazuh/rules/persistence-detection.xml)

---

## Screenshots

| Screenshot | Description |
|---|---|
| [VirtualBox VMs](setup/virtualbox-vms.png) | All VMs in the lab with snapshots |
| [Domain Controller](setup/windows-server-dc.png) | Windows Server 2025 with AD DS, DHCP, DNS roles |
| [Attack Chain Diagram](attack-chain/attack-chain-overview.png) | Visual overview of the full attack path |
| [Wazuh Dashboard](wazuh/dashboard-overview.png) | SIEM overview with live alert counts |
| [Wazuh Endpoints](wazuh/endpoints.png) | Enrolled agents across the environment |
| [Network Topology](architecture/network-topology.png) | Clean lab network diagram |
| [Attack Path Diagram](architecture/attack-path-diagram.png) | Attack path overlaid on network topology |

---

## Tools & Technologies

| Category | Tool |
|---|---|
| Hypervisor | Oracle VirtualBox |
| SIEM | Wazuh v4.9.2 |
| Attack Machine | Kali Linux |
| Reconnaissance | Nmap |
| Brute Force | Hydra |
| Remote Access | Evil-WinRM, xfreerdp |
| Domain Services | Active Directory, DNS, DHCP |
| OS (Server) | Windows Server 2025 |
| OS (Client) | Windows 11 Enterprise, Ubuntu 22.04.5 LTS |

---

## Credits

This lab was built following the course **"Build a Cybersecurity Homelab - A Practical Guide to Offense & Defense"** by [Grant Collins](https://www.linkedin.com/in/collinsinfosec/). Highly recommended for anyone looking to get hands-on experience in both offensive and defensive security.
