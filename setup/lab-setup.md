# Lab Setup Guide

## Hypervisor

**Oracle VirtualBox** was used to host all virtual machines. All VMs run on an isolated internal network (`10.0.0.0/24`) with no direct internet access during the attack simulation.

## Network Configuration

| Setting | Value |
|---|---|
| Network Type | Internal Network (VirtualBox) |
| Subnet | 10.0.0.0/24 |
| Gateway | 10.0.0.1 |
| DNS | 10.0.0.5 (Domain Controller) |
| DHCP | Managed by DC |

## Virtual Machines

### 1. Domain Controller — `project-x-dc`
- **OS:** Windows Server 2025 Standard Evaluation
- **IP:** 10.0.0.5
- **RAM:** 4GB
- **Roles:** AD DS, DNS, DHCP, File and Storage Services
- **Wazuh Agent:** Yes (Agent 003)

### 2. Windows Client — `project-x-win-client`
- **OS:** Windows 11 Enterprise Evaluation
- **IP:** 10.0.0.100
- **RAM:** 4GB
- **Domain Joined:** Yes
- **Wazuh Agent:** Yes (Agent 001)

### 3. Linux Client — `project-x-linux-client`
- **OS:** Ubuntu 22.04.5 LTS
- **IP:** 10.0.0.101
- **RAM:** 2GB
- **Wazuh Agent:** Yes (Agent 002)

### 4. Security/SIEM Box — `project-x-sec-box`
- **OS:** Ubuntu (Wazuh host)
- **Role:** Wazuh Manager + Dashboard
- **RAM:** 4GB

### 5. Attacker Machine — `project-x-attacker`
- **OS:** Kali Linux
- **Role:** Attack machine with all offensive tools pre-installed
- **RAM:** 4GB

## Snapshots

VirtualBox snapshots were taken at key points:
- **base** — Clean install, no Wazuh
- **with Wazuh** — Wazuh agents installed and enrolled
- **Attack Done** — Post-attack state (attacker VM)

This allowed easy rollback between lab sessions.
