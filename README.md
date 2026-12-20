<div align="center">

# 🛡️ SOC Home Lab — SIEM & Network Threat Detection

**A hands-on Security Operations Center (SOC) home lab built on VMware for SIEM deployment, endpoint monitoring, network intrusion detection, traffic analysis, and controlled attack simulation.**

[![VMware](https://img.shields.io/badge/VMware-Virtualized%20Lab-607078?style=for-the-badge&logo=vmware&logoColor=white)](https://www.vmware.com/)
[![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%20%26%20XDR-0094D4?style=for-the-badge&logo=wazuh&logoColor=white)](https://wazuh.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-Server%20%26%20Client-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Suricata](https://img.shields.io/badge/Suricata-Planned%20NIDS-EF5350?style=for-the-badge)](https://suricata.io/)
[![Zeek](https://img.shields.io/badge/Zeek-Planned%20NSM-2E86C1?style=for-the-badge)](https://zeek.org/)
[![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Planned%20Attacker-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)

[Objectives](#-project-objectives) •
[Architecture](#-architecture--vm-topology) •
[Status](#-current-implementation-status) •
[Tech Stack](#-technologies--roles) •
[Roadmap](#-implementation-roadmap) •
[Detection Test](#-ssh-brute-force-detection-hydra--wazuh) •
[Docs](#-documentation)

</div>

---

## 🎯 Project Objectives

- Deploy and operate a centralized open-source SIEM platform (**Wazuh**) on **Ubuntu Server 22.04 LTS** in an isolated VMware environment.
- Enroll Linux endpoints via the **Wazuh Agent** to collect authentication logs, system telemetry, and security alerts.
- Build dedicated network visibility with a **Network Sensor VM** running **Suricata IDS** and **Zeek**, forwarding network logs to Wazuh.
- Execute controlled, authorized security tests from **Kali Linux** against a **Victim VM** to validate detections and author structured SOC incident reports.

---

## 🏗️ Architecture & VM Topology

The lab is designed around **four VMware virtual machines** separating the SIEM, network sensor, victim endpoint, and attacker roles:

```mermaid
flowchart TB
    subgraph VM1["🖥️ VM 1 — Ubuntu Server (SOC / SIEM) [Completed]"]
        WM["Wazuh Manager"]
        WI["Wazuh Indexer"]
        WD["Wazuh Dashboard"]
    end

    subgraph VM2["🛡️ VM 2 — Ubuntu Server (Network Sensor) [Planned]"]
        SUR["Suricata IDS"]
        ZEEK["Zeek"]
        WA2["Wazuh Agent"]
    end

    subgraph VM3["💻 VM 3 — Ubuntu Client (Victim) [Active Agent]"]
        WA3["Wazuh Agent"]
        SVC["SSH / Test Services"]
    end

    subgraph VM4["⚔️ VM 4 — Kali Linux (Attacker) [Planned]"]
        NMAP["Nmap"]
        TEST["Security Testing"]
    end

    VM2 -->|"Security logs forwarded to Wazuh (Planned)"| VM1
    VM3 -->|"Endpoint telemetry & alerts (Active)"| VM1
    VM4 -.->|"Controlled attack simulations (Planned)"| VM3
```

| VM | Role | Components | Status |
| :--- | :--- | :--- | :--- |
| **VM 1 — Ubuntu Server 22.04 LTS** | **SOC / SIEM** | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard | 🟢 **Completed** |
| **VM 2 — Ubuntu Server** | **Network Sensor** | Suricata IDS, Zeek, Wazuh Agent | 🟡 **Planned** |
| **VM 3 — Ubuntu Client** | **Victim / Endpoint** | Wazuh Agent, SSH / test services | 🟢 **Agent Connected** |
| **VM 4 — Kali Linux** | **Attacker** | Nmap, Hydra, Security testing tools | 🟢 **Active (SSH Test)** |

> 📖 Detailed topology & VM specs: [Network Architecture](architecture/network-architecture.md) · [VM Configuration](architecture/vm-configuration.md)

---

## 📊 Current Implementation Status

| Component | Status | Verified Progress |
| :--- | :--- | :--- |
| **VM 1 — Wazuh Central Server** | 🟢 **Completed** | Installed on Ubuntu Server 22.04 LTS; Wazuh Dashboard accessible. |
| **VM 3 — Ubuntu Client Agent** | 🟢 **Completed** | Enrolled via Wazuh Agent; verified **Active**; security alerts visible in Dashboard. |
| **SOC Expansion & Documentation** | 🔵 **In Progress** | Structuring repository, 4-VM architecture docs, and sensor deployment plans. |
| **VM 2 — Network Sensor (Suricata + Zeek)** | 🟡 **Planned** | Dedicated Ubuntu Server for NIDS/NSM log forwarding to Wazuh. |
| **VM 4 — Kali Linux (Attacker)** | 🟢 **Completed (SSH Test)** | Executed SSH brute-force attack against VM 3 using Hydra; detected via default & custom Wazuh rules (`T1110`). |
| **pfSense / Sysmon / Incident Reports** | 🟡 **Planned** | Additional firewall segmentation, Windows telemetry, and SOC write-ups. |

---

## 🧰 Technologies & Roles

| Technology | Role in Lab | Status |
| :--- | :--- | :--- |
| ![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white) | Virtualization hypervisor hosting the 4-VM isolated lab | 🟢 Active |
| ![Wazuh](https://img.shields.io/badge/Wazuh%20SIEM-0094D4?style=flat-square&logo=wazuh&logoColor=white) | Central SIEM (Manager, Indexer, Dashboard) and endpoint agents | 🟢 Completed |
| ![Ubuntu](https://img.shields.io/badge/Ubuntu%20Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white) | OS for VM 1 (SIEM), VM 2 (Sensor), and VM 3 (Victim) | 🟢 Active |
| ![Suricata](https://img.shields.io/badge/Suricata%20IDS-EF5350?style=flat-square) | Signature-based Network Intrusion Detection on VM 2 | 🟡 Planned |
| ![Zeek](https://img.shields.io/badge/Zeek%20NSM-2E86C1?style=flat-square) | Network traffic analysis and metadata logging on VM 2 | 🟡 Planned |
| ![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) | Controlled adversary simulation (Nmap, security testing) on VM 4 | 🟡 Planned |
| ![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat-square&logo=pfsense&logoColor=white) | Planned firewall & network segmentation | 🟡 Planned |
| ![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=flat-square&logo=windows&logoColor=white) | Planned Windows endpoint telemetry | 🟡 Planned |

---

## 🗺️ Implementation Roadmap

- [x] **Phase 1 — Core SIEM Deployment:** Install Wazuh on VM 1 (Ubuntu Server 22.04 LTS) and verify Wazuh Dashboard access.
- [x] **Phase 2 — Victim Endpoint Onboarding:** Enroll VM 3 (Ubuntu Client) with the Wazuh Agent; confirm **Active** status and alert ingestion.
- [ ] **Phase 3 — Network Sensor VM (VM 2):** Deploy Suricata IDS, Zeek, and Wazuh Agent on VM 2 and forward network telemetry to VM 1.
- [ ] **Phase 4 — Firewall & Windows Expansion:** Integrate pfSense segmentation and a Windows endpoint with Sysmon.
- [ ] **Phase 5 — Attack Simulation & SOC Reporting:** Run controlled Nmap and security tests from VM 4 (Kali Linux) against VM 3, tune alerts, and publish write-ups in `incident-reports/`.

---

## ⚔️ Planned Attack Scenarios

Remaining planned tests from **VM 4 (Kali Linux)** against **VM 3 (Ubuntu Client)** include:

- **Network Reconnaissance:** Nmap port & service scanning to validate Suricata/Zeek visibility on VM 2.
- **Service Enumeration:** Probing test services on VM 3 to correlate network alerts with host telemetry.

Details will be tracked in [attack-scenarios/README.md](attack-scenarios/README.md).

---

## 🛡️ SSH Brute-Force Detection (Hydra → Wazuh)

After validating the base Wazuh install and agent connection, I ran a realistic attack scenario instead of relying only on a simple failed-login test. Using Kali Linux as the attacker machine, I performed an SSH brute-force attack against the monitored Ubuntu endpoint using Hydra, then verified detection at every layer: the raw system log, Wazuh's default correlation rules, and a custom rule I wrote and mapped to MITRE ATT&CK.

Confirming all three core Wazuh services (manager, indexer, dashboard) are active on the SOC server before starting the test.

![Wazuh services running](wazuh/screenshots/01-wazuh-services-running.png)

The Wazuh agent service running on the Ubuntu client (the "victim" machine in this scenario).

![Wazuh agent active in terminal](wazuh/screenshots/02a-wazuh-agent-active-terminal.png)

The Wazuh dashboard's Endpoints view confirming the agent (UbuntuUser, 192.168.44.141) is registered and reporting as Active.

![Wazuh agent connected in dashboard](wazuh/screenshots/02b-wazuh-agent-connected-dashboard.png)

Agent detail view showing system inventory and baseline MITRE ATT&CK/compliance data before the attack, for comparison with post-attack results.

![Wazuh agent details](wazuh/screenshots/02c-wazuh-agent-details.png)

Running Hydra from Kali (192.168.44.140) against the Ubuntu client's SSH service, using a small wordlist with the correct password placed last to simulate both failed attempts and an eventual successful breach.

![Kali Hydra SSH brute-force attack](wazuh/screenshots/06-kali-hydra-attack.png)

Local evidence on the victim machine: /var/log/auth.log showing repeated "Failed password" entries from the attacker's IP, followed by an "Accepted password" entry once the correct credential was tried.

![Ubuntu auth.log brute-force evidence](wazuh/screenshots/07-ubuntu-authlog-bruteforce.png)

Wazuh's Threat Hunting dashboard for the same time window: 20 total alerts, 9 authentication failures and 5 successes, with the Top 10 MITRE ATT&CK panel automatically surfacing Password Guessing, SSH, Valid Accounts, and Remote Services, matching the attack pattern.

![Wazuh Threat Hunting brute-force alerts](wazuh/screenshots/08-wazuh-bruteforce-alerts.png)

The underlying event list showing the full attack lifecycle in sequence: repeated "sshd: authentication failed" (rule 5760), the successful "sshd: authentication success" (rule 5715), and the PAM session open/close and sudo events that followed.

![Wazuh brute-force events detail](wazuh/screenshots/08b-wazuh-bruteforce-events-detail.png)

After enabling a custom correlation rule (rule ID 100100, 5+ failed logins within 60 seconds from the same source), re-running the attack shows Wazuh firing this higher-severity rule (level 10) at the top of the event list, above the individual failure events it's built from.

![Wazuh custom rule 100100 firing](wazuh/screenshots/10-wazuh-custom-rule-firing.png)

Expanded detail of the custom rule firing, showing it correctly tagged with rule.mitre.id: T1110, rule.mitre.tactic: Credential Access, and rule.mitre.technique: Brute Force — confirming the custom rule is both functionally correct and properly mapped to the MITRE ATT&CK framework.

![Wazuh custom rule MITRE ATT&CK detail](wazuh/screenshots/10b-wazuh-custom-rule-mitre-detail.png)

This test confirms the full detection pipeline end-to-end: an attack performed on a separate attacker VM is observed by the agent, forwarded to the manager, correlated against both default and custom rules, and surfaced in the dashboard with accurate MITRE ATT&CK mapping — not just a passive log viewer, but an active detection and correlation engine.

---

## 📖 Documentation

| Area | Description | Link |
| :--- | :--- | :--- |
| **Architecture** | 4-VM topology & VMware configuration | [Network Architecture](architecture/network-architecture.md) · [VM Config](architecture/vm-configuration.md) |
| **Wazuh SIEM** | Overview, installation, and agent setup | [Wazuh Overview](wazuh/README.md) · [Installation](wazuh/installation.md) · [Agent Config](wazuh/agent-configuration.md) |
| **Suricata** | Planned NIDS deployment on VM 2 | [Suricata](suricata/README.md) |
| **Zeek** | Planned NSM deployment on VM 2 | [Zeek](zeek/README.md) |
| **pfSense** | Planned firewall & segmentation | [pfSense](pfsense/README.md) |
| **Sysmon** | Planned Windows endpoint monitoring | [Sysmon](sysmon/README.md) |
| **Attack Scenarios** | Planned Kali Linux simulations | [Attack Scenarios](attack-scenarios/README.md) |
| **Incident Reports** | Planned SOC investigation write-ups | [Incident Reports](incident-reports/README.md) |

---

## ⚠️ Disclaimer

All tools, configurations, and planned attack simulations in this repository are strictly for **educational purposes** and are executed exclusively within an **isolated, self-hosted, authorized VMware home lab**. Never run offensive tools against systems or networks without explicit authorization.
