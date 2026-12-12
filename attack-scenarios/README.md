# Attack Scenarios (Planned)

> **Status:** Planned (No attack simulations have been executed yet)

## Overview

This directory will document controlled adversary simulations launched from the **Kali Linux** VM against authorized lab targets to test and tune detection capabilities across **Wazuh**, **Suricata**, and **Zeek**.

## Planned Scenarios

| Scenario | Target | Planned Telemetry | Status |
| :--- | :--- | :--- | :--- |
| Network Reconnaissance & Port Scanning | Lab Endpoints | Suricata, Zeek, pfSense | Planned |
| SSH Brute-Force / Authentication Attacks | Ubuntu Client | Wazuh (`auth.log`), Suricata | Planned |
| Web / Service Enumeration | Lab Services | Suricata, Zeek, Wazuh | Planned |
| Post-Exploitation & Persistence Tests | Linux / Windows Endpoints | Wazuh FIM, Sysmon | Planned |

## Safety & Scope

All simulations will be strictly confined to the isolated VMware home lab environment.
