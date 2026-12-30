<div align="center">

# 🛡️ SOC Home Lab — SIEM & Network Threat Detection

**A hands-on Security Operations Center (SOC) home lab built on VMware for SIEM deployment, endpoint monitoring, network intrusion detection, traffic analysis, and controlled attack simulation.**

[![VMware](https://img.shields.io/badge/VMware-Virtualized%20Lab-607078?style=for-the-badge&logo=vmware&logoColor=white)](https://www.vmware.com/)
[![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%20%26%20XDR-0094D4?style=for-the-badge&logo=wazuh&logoColor=white)](https://wazuh.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-Server%20%26%20Client-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Suricata](https://img.shields.io/badge/Suricata-NIDS%20Active-EF5350?style=for-the-badge)](https://suricata.io/)
[![Zeek](https://img.shields.io/badge/Zeek-NSM%20Active-2E86C1?style=for-the-badge)](https://zeek.org/)
[![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Attacker%20VM-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)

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

- Deploy and operate a centralized open-source SIEM platform (**Wazuh**) on **Ubuntu Server 24.04.3 LTS** in an isolated VMware environment.
- Enroll Linux endpoints via the **Wazuh Agent** to collect authentication logs, system telemetry, and security alerts.
- Co-locate **Suricata IDS** and **Zeek** on the Ubuntu Server (VM 1) to monitor network traffic in promiscuous mode and ingest local logs directly into Wazuh.
- Execute controlled, authorized security tests from **Kali Linux** against a **Victim VM** to validate detections and author structured SOC incident reports.

---

## 🏗️ Architecture & VM Topology

The lab is designed around **three VMware virtual machines** separating the co-located SIEM/network sensors, the victim endpoint, and the attacker machine:

```mermaid
flowchart TB
    subgraph VM1["🖥️ VM 1 — Ubuntu Server 24.04.3 LTS (SOC / SIEM + Network Sensors)"]
        WM["Wazuh Manager"]
        WI["Wazuh Indexer"]
        WD["Wazuh Dashboard"]
        SUR["Suricata IDS"]
        ZEEK["Zeek"]
    end

    subgraph VM2["💻 VM 2 — Ubuntu Client (Victim) [Active Agent]"]
        WA2["Wazuh Agent"]
        SVC["SSH / test services"]
    end

    subgraph VM3["⚔️ VM 3 — Kali Linux (Attacker) [Active (SSH Test)]"]
        ATT["Hydra / Nmap / Security testing"]
    end

    VM2 -->|"Endpoint telemetry & alerts (Active)"| VM1
    VM3 -->|"Controlled attack simulations"| VM2
```

| VM | Role | Components | Status |
| :--- | :--- | :--- | :--- |
| **VM 1 — Ubuntu Server 24.04.3 LTS** | **SOC / SIEM + Network Sensors** | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard, Suricata IDS, Zeek | 🟢 **Completed (Wazuh, Suricata, Zeek)** |
| **VM 2 — Ubuntu Client** | **Victim / Endpoint** | Wazuh Agent, SSH / test services | 🟢 **Agent Connected** |
| **VM 3 — Kali Linux** | **Attacker** | Hydra, Nmap, Security testing tools | 🟢 **Active (SSH Test)** |

> 📖 Detailed topology, co-located NSM+SIEM notes, & VM specs: [Network Architecture](architecture/network-architecture.md) · [VM Configuration](architecture/vm-configuration.md)

---

## 📊 Current Implementation Status

| Component | Status | Verified Progress |
| :--- | :--- | :--- |
| **VM 1 — Wazuh Central Server** | 🟢 **Completed** | Installed on Ubuntu Server 24.04.3 LTS; Wazuh Dashboard accessible. |
| **VM 2 — Ubuntu Client Agent** | 🟢 **Completed** | Enrolled via Wazuh Agent; verified **Active**; security alerts visible in Dashboard. |
| **VM 3 — Kali Linux (Attacker)** | 🟢 **Completed (SSH Test)** | Executed SSH brute-force attack against VM 2 using Hydra; detected via default & custom Wazuh rules (`T1110`). |
| **SOC Expansion & Documentation** | 🔵 **In Progress** | Refining 3-VM architecture docs and preparing co-located network sensor deployment. |
| **Suricata IDS (Co-located on VM 1)** | 🟢 **Completed** | Inspects traffic between Kali and Ubuntu Victim; `eve.json` ingested into Wazuh with custom rule `100200` (`T1110`). |
| **Zeek (Co-located on VM 1)** | 🟢 **Completed** | Deep protocol analysis on VM 1; SSH brute-force (`100300`, `T1110`) and DNS exfiltration (`100310`, `T1048`) detected via Wazuh. |

---

## 🧰 Technologies & Roles

| Technology | Role in Lab | Status |
| :--- | :--- | :--- |
| ![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white) | Virtualization hypervisor hosting the 3-VM isolated lab | 🟢 Active |
| ![Wazuh](https://img.shields.io/badge/Wazuh%20SIEM-0094D4?style=flat-square&logo=wazuh&logoColor=white) | Central SIEM (Manager, Indexer, Dashboard) and endpoint agents | 🟢 Completed |
| ![Ubuntu](https://img.shields.io/badge/Ubuntu%20Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white) | OS for VM 1 (Ubuntu Server 24.04.3 LTS) and VM 2 (Ubuntu Client) | 🟢 Active |
| ![Suricata](https://img.shields.io/badge/Suricata%20IDS-EF5350?style=flat-square) | Signature-based Network Intrusion Detection (co-located on VM 1) | 🟢 Completed |
| ![Zeek](https://img.shields.io/badge/Zeek%20NSM-2E86C1?style=flat-square) | Network traffic analysis and metadata logging (co-located on VM 1) | 🟢 Completed |
| ![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) | Controlled adversary simulation (Hydra, Nmap, security testing) on VM 3 | 🟢 Active (SSH Test) |

---

## 🗺️ Implementation Roadmap

- [x] **Phase 1 — Core SIEM Deployment:** Install Wazuh on VM 1 (Ubuntu Server 24.04.3 LTS) and verify Wazuh Dashboard access.
- [x] **Phase 2 — Victim Endpoint Onboarding:** Enroll VM 2 (Ubuntu Client) with the Wazuh Agent; confirm **Active** status and alert ingestion.
- [x] **Phase 3 — Initial Attack Validation:** Execute an SSH brute-force attack from VM 3 (Kali Linux) against VM 2 and validate detection with default and custom MITRE ATT&CK rules.
- [x] **Phase 4 — Co-located Suricata NIDS (VM 1):** Deploy Suricata IDS on VM 1 with Emerging Threats Open + custom rules, ingest `eve.json` into Wazuh, and validate layered detection.
- [x] **Phase 5 — Co-located Zeek NSM (VM 1):** Deploy Zeek on VM 1 with JSON logging and Community ID, correlating SSH brute-force (`100300`) and DNS exfiltration (`100310`) in Wazuh.

---

## ⚔️ Planned Attack Scenarios

Following the completed SSH brute-force validation, additional attack scenarios from **VM 3 (Kali Linux)** against lab targets are planned and will be determined as the lab expands (such as network reconnaissance, service enumeration, and post-exploitation detection tests once Suricata, Zeek, and additional endpoints are deployed).

Details will be tracked in [attack-scenarios/README.md](attack-scenarios/README.md).

---

## 🛡️ SSH Brute-Force Detection (Hydra → Wazuh)

After validating the base Wazuh install and agent connection, I ran an SSH brute-force attack from **Kali Linux** (`192.168.44.140`) against **Ubuntu Client** (`192.168.44.141`) using **Hydra**, verifying detection across `/var/log/auth.log`, Wazuh's default SSH rules (`5760` and `5715`), and a custom correlation rule (`100100`, level 10) mapped to **MITRE ATT&CK `T1110` (Credential Access — Brute Force)**.

> 📖 Full walkthrough & screenshots: [incident-reports/01-ssh-bruteforce.md](incident-reports/01-ssh-bruteforce.md)

### Layered Network Detection (Suricata → Wazuh)

Suricata inspects traffic on VM 1 and forwards `eve.json` alerts directly to Wazuh, correlating network-level SSH connection detection (rule `100200`) with host-level authentication failures (rule `100100`).

One attack detected at two layers: network (rule 100200) and host (rule 100100).

![Wazuh host and network alerts](suricata/screenshots/13-wazuh-host-and-network-alerts.png)

> 📖 Full Suricata setup, custom rules, & screenshots: [suricata/README.md](suricata/README.md)

### Three-Layer Correlation & Protocol Visibility (Zeek → Wazuh)

Zeek provides deep protocol-level visibility on VM 1 alongside Suricata and the Wazuh host agent, detecting both SSH brute-force (`100300`, `T1110`) and DNS exfiltration (`100310`, `T1048`).

One brute-force attack detected independently by three tools: the Wazuh host agent (rule 100100), Suricata (rule 100200), and Zeek (rule 100300) — all within seconds of each other.

![Three-layer correlation across Wazuh, Suricata, and Zeek](zeek/screenshots/05-three-layer-correlation.png)

> 📖 Full Zeek setup, custom rules, & screenshots: [zeek/README.md](zeek/README.md)

---

## 📖 Documentation

| Area | Description | Link |
| :--- | :--- | :--- |
| **Architecture** | 3-VM topology & VMware configuration | [Network Architecture](architecture/network-architecture.md) · [VM Config](architecture/vm-configuration.md) |
| **Wazuh SIEM** | Overview, installation, and agent setup | [Wazuh Overview](wazuh/README.md) · [Installation](wazuh/installation.md) · [Agent Config](wazuh/agent-configuration.md) |
| **Suricata** | NIDS deployment, custom rules, & screenshots on VM 1 | [Suricata](suricata/README.md) |
| **Zeek** | NSM deployment, custom rules, & screenshots on VM 1 | [Zeek](zeek/README.md) |
| **Attack Scenarios** | Completed & planned Kali Linux simulations | [Attack Scenarios](attack-scenarios/README.md) |
| **Incident Reports** | SSH brute-force write-up & SOC reports | [SSH Brute-Force Report](incident-reports/01-ssh-bruteforce.md) · [Index](incident-reports/README.md) |

---

## ⚠️ Disclaimer

All tools, configurations, and attack simulations in this repository are strictly for **educational purposes** and are executed exclusively within an **isolated, self-hosted, authorized VMware home lab**. Never run offensive tools against systems or networks without explicit authorization.
