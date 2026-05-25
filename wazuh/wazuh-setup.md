# Wazuh SIEM Setup

## Overview

Wazuh was deployed on a dedicated Ubuntu VM (`project-x-sec-box`) and acts as the central SIEM for the entire lab. All Windows and Linux endpoints send logs to this server for analysis and alerting.

## Components

| Component | Description |
|---|---|
| Wazuh Manager | Central server that receives and analyzes logs |
| Wazuh Agents | Installed on each endpoint (Win11, Ubuntu, Windows Server) |
| Wazuh Dashboard | Web UI for viewing alerts, agents, and security modules |

## Agent Enrollment

Three agents were enrolled into Wazuh:

| ID | Hostname | IP | OS |
|---|---|---|---|
| 001 | project-x-win-client | 10.0.0.100 | Windows 11 Enterprise |
| 002 | project-x-linux-client | 10.0.0.101 | Ubuntu 22.04.5 LTS |
| 003 | project-x-dc | 10.0.0.5 | Windows Server 2025 |

## Custom Rules

Custom detection rules were added to `/var/ossec/etc/rules/local_rules.xml` on the Wazuh manager.

Rules cover:
- Brute force attacks (RDP/WinRM)
- Lateral movement detection
- Privilege escalation
- Persistence mechanisms (new accounts, scheduled tasks)
- Defense evasion (log clearing, AV disabling)

See the [`rules/`](rules/) folder for all rule files.

## Alert Severity Levels Used

| Wazuh Level | Severity | Used For |
|---|---|---|
| 10 | Medium | Brute force attempts, admin share access |
| 12 | High | Successful brute force, lateral movement, new accounts |
| 14 | High | Group modification, Defender disabled |
| 15 | Critical | Event log cleared |

## Wazuh Modules Enabled

- **Security Event Monitoring** — Windows Event Log collection
- **File Integrity Monitoring (FIM)** — Detects file changes on sensitive paths
- **MITRE ATT&CK** — Alerts mapped to ATT&CK techniques
- **Vulnerability Detection** — CVE scanning on enrolled agents
- **Malware Detection** — VirusTotal integration for suspicious files
