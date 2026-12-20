# Attack Scenarios

> **Status:** Active — SSH Brute-Force scenario completed; remaining scenarios planned.

## Overview

This directory documents controlled adversary simulations launched from the **Kali Linux** VM against authorized lab targets to test and tune detection capabilities across **Wazuh** (and planned **Suricata** and **Zeek** sensors).

## Scenarios

| Scenario | Target | Telemetry / Detection | Status |
| :--- | :--- | :--- | :--- |
| **SSH Brute-Force (Hydra → Wazuh)** | Ubuntu Client (`192.168.44.141`) | Wazuh (`/var/log/auth.log`, rules `5760`, `5715`, custom rule `100100` / MITRE `T1110`) | 🟢 **Completed** |
| Network Reconnaissance & Port Scanning | Lab Endpoints | Suricata, Zeek, pfSense | 🟡 Planned |
| Web / Service Enumeration | Lab Services | Suricata, Zeek, Wazuh | 🟡 Planned |
| Post-Exploitation & Persistence Tests | Linux / Windows Endpoints | Wazuh FIM, Sysmon | 🟡 Planned |

See the full walkthrough and evidence in the main [README.md](../README.md#-ssh-brute-force-detection-hydra--wazuh).

## Safety & Scope

All simulations are strictly confined to the isolated VMware home lab environment.
