# SOC Home Lab — SIEM & Network Threat Detection

A hands-on Security Operations Center (SOC) home lab built on VMware to practice SIEM deployment, endpoint monitoring, network intrusion detection, network traffic analysis, and controlled attack simulation using open-source security technologies.

> **Project Status:** Active Development — Core SIEM (Wazuh) deployed and Ubuntu endpoint agent connected; network security sensors and attack simulations are planned.

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Current Implementation Status](#current-implementation-status)
- [Technologies & Roles](#technologies--roles)
- [Virtual Machine Architecture](#virtual-machine-architecture)
- [Implementation Roadmap](#implementation-roadmap)
- [Planned Attack Scenarios](#planned-attack-scenarios)
- [Screenshots](#screenshots)
- [Documentation](#documentation)
- [Disclaimer](#disclaimer)

---

## Project Objectives

- Deploy and operate a centralized open-source SIEM platform (**Wazuh**) in an isolated virtualized environment.
- Practice endpoint agent enrollment, log collection, and security alert triage.
- Build layered network visibility by integrating **Suricata** (IDS) and **Zeek** (network traffic analysis) with **pfSense** (firewall/routing).
- Extend endpoint telemetry to Windows systems using **Sysmon**.
- Execute controlled, documented attack simulations from **Kali Linux** to validate detection rules and author structured incident reports.

---

## Current Implementation Status

| Component | Status | Notes |
| :--- | :--- | :--- |
| **Wazuh Central Server** | Completed | Installed on Ubuntu Server 22.04 LTS; Wazuh Dashboard accessible. |
| **Ubuntu Client Agent** | Completed | Enrolled via Wazuh Agent; verified as active and sending security alerts. |
| **SOC Expansion & Documentation** | In Progress | Structuring repository, architecture docs, and preparing network/sensor phases. |
| **Kali Linux (Attacker VM)** | Planned | Provisioned/planned for controlled adversary simulation. |
| **Suricata (NIDS)** | Planned | Network intrusion detection integration. |
| **Zeek (NSM)** | Planned | Network traffic analysis and metadata logging. |
| **pfSense (Firewall)** | Planned | Network segmentation and perimeter/internal routing. |
| **Sysmon (Windows Telemetry)** | Planned | Granular Windows endpoint event logging. |
| **Attack Simulations & Incident Reports** | Planned | Controlled testing and SOC triage documentation. |

---

## Technologies & Roles

| Technology | Category | Role in Lab | Status |
| :--- | :--- | :--- | :--- |
| **VMware** | Virtualization | Hosts isolated lab VMs and virtual network segments. | Active |
| **Ubuntu Server 22.04 LTS** | Operating System | Hosts the Wazuh central SIEM server. | Active |
| **Wazuh** | SIEM / XDR | Central log aggregation, alerting, FIM, and endpoint monitoring. | Completed |
| **Ubuntu Client** | Endpoint | Monitored Linux endpoint running the Wazuh Agent. | Completed |
| **Kali Linux** | Adversary Simulation | Planned attacker machine for controlled security testing. | Planned |
| **Suricata** | NIDS | Signature-based network intrusion detection. | Planned |
| **Zeek** | Network Security Monitor | Protocol analysis and rich network metadata generation. | Planned |
| **pfSense** | Firewall / Router | Network segmentation, firewalling, and traffic inspection point. | Planned |
| **Sysmon** | Endpoint Telemetry | Detailed Windows process, network, and registry monitoring. | Planned |

---

## Virtual Machine Architecture

The current lab consists of three primary virtual machines running on VMware:

```text
+-------------------------------------------------------------------+
|                        VMware Hypervisor                          |
|                                                                   |
|  +---------------------------+      +--------------------------+  |
|  |   Ubuntu Server 22.04     |      |      Ubuntu Client       |  |
|  |   Wazuh Central Server    |<-----|      Wazuh Agent         |  |
|  |   (SIEM + Dashboard)      | Logs |      (Monitored Host)    |  |
|  +---------------------------+      +--------------------------+  |
|                                                                   |
|  +---------------------------+                                    |
|  |        Kali Linux         |  [Planned: Controlled Attacker]    |
|  +---------------------------+                                    |
+-------------------------------------------------------------------+
```

For detailed topology and VM specifications, see:
- [Network Architecture](architecture/network-architecture.md)
- [VM Configuration](architecture/vm-configuration.md)

---

## Implementation Roadmap

- [x] **Phase 1 — Core SIEM Deployment:** Install Wazuh on Ubuntu Server 22.04 LTS and verify Wazuh Dashboard access.
- [x] **Phase 2 — Linux Endpoint Onboarding:** Install and enroll the Wazuh Agent on Ubuntu Client; confirm active status and alert ingestion.
- [ ] **Phase 3 — Network Segmentation & Firewall:** Deploy pfSense to segment lab traffic and centralize routing.
- [ ] **Phase 4 — Network Visibility (NIDS / NSM):** Deploy Suricata and Zeek and forward network telemetry to Wazuh.
- [ ] **Phase 5 — Windows Endpoint Telemetry:** Add a Windows endpoint configured with Sysmon and Wazuh Agent.
- [ ] **Phase 6 — Attack Simulation & Detection Engineering:** Run controlled tests from Kali Linux, tune detection rules, and document findings in `incident-reports/`.

---

## Planned Attack Scenarios

Attack simulations have **not yet been executed**. Planned scenarios include:

- Reconnaissance and port scanning against lab endpoints.
- SSH brute-force / credential-stuffing attempts to validate authentication alerting.
- Web or service enumeration to test NIDS (Suricata) and SIEM correlation once deployed.
- Post-exploitation / persistence detection exercises mapped to MITRE ATT&CK.

Details will be tracked in [attack-scenarios/README.md](attack-scenarios/README.md).

---

## Screenshots

Screenshots from the live Wazuh deployment are organized under [`wazuh/screenshots/`](wazuh/screenshots/README.md) and [`screenshots/`](screenshots/README.md):

- `wazuh/screenshots/wazuh-dashboard-overview.png` *(Pending upload)*
- `wazuh/screenshots/wazuh-agent-connected.png` *(Pending upload)*
- `wazuh/screenshots/wazuh-security-events.png` *(Pending upload)*

---

## Documentation

| Area | Description | Link |
| :--- | :--- | :--- |
| **Architecture** | Network topology and VM configuration | [Network Architecture](architecture/network-architecture.md) / [VM Config](architecture/vm-configuration.md) |
| **Wazuh SIEM** | Overview, installation, and agent setup | [Wazuh Overview](wazuh/README.md) |
| **Suricata** | Planned NIDS integration | [Suricata](suricata/README.md) |
| **Zeek** | Planned network traffic analysis | [Zeek](zeek/README.md) |
| **pfSense** | Planned firewall & segmentation | [pfSense](pfsense/README.md) |
| **Sysmon** | Planned Windows endpoint monitoring | [Sysmon](sysmon/README.md) |
| **Attack Scenarios** | Planned adversary simulations | [Attack Scenarios](attack-scenarios/README.md) |
| **Incident Reports** | Planned SOC investigation write-ups | [Incident Reports](incident-reports/README.md) |

---

## Disclaimer

All tools, configurations, and planned attack simulations in this repository are strictly for **educational purposes** and are executed exclusively within an **isolated, self-hosted, authorized virtual home lab**. Do not apply offensive techniques against systems or networks without explicit authorization.
