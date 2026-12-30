# Attack Scenarios

> **Status:** Active — SSH Brute-Force and DNS Exfiltration scenarios completed; additional scenarios planned.

## Overview

This directory documents controlled adversary simulations launched from the **Kali Linux** VM and compromised victim host against authorized lab targets to test and tune detection capabilities across **Wazuh**, **Suricata**, and **Zeek**.

## Scenarios

| Scenario | Target | Telemetry / Detection | Status |
| :--- | :--- | :--- | :--- |
| **SSH Brute-Force (Hydra → Wazuh / Suricata / Zeek)** | Ubuntu Client (`192.168.44.141`) | Wazuh (`/var/log/auth.log`, rule `100100`), Suricata (`100200`), Zeek (`100300`) / MITRE `T1110` | 🟢 **Completed** |
| **DNS Exfiltration Simulation (Base32 → Zeek / Wazuh)** | External DNS query from Victim | Zeek `dns.log` + Wazuh custom rule `100310` / MITRE `T1048` | 🟢 **Completed** |
| Network Reconnaissance & Port Scanning | Lab Endpoints | Suricata, Zeek | 🟡 Planned |
| Web / Service Enumeration | Lab Services | Suricata, Zeek, Wazuh | 🟡 Planned |

See the full walkthroughs and evidence in [incident-reports/01-ssh-bruteforce.md](../incident-reports/01-ssh-bruteforce.md), [suricata/README.md](../suricata/README.md), and [zeek/README.md](../zeek/README.md).

## Safety & Scope

All simulations are strictly confined to the isolated VMware home lab environment.
