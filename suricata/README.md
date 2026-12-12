# Suricata — Network Intrusion Detection System (Planned)

> **Status:** Planned (Not yet implemented)

## Planned Role in the SOC Lab

**Suricata** will be deployed as a Network Intrusion Detection System (NIDS) to inspect network traffic across the lab and generate signature-based intrusion alerts (`eve.json`).

## Planned Objectives

- Configure Suricata on a network visibility point (e.g., mirrored/promiscuous VMware interface or pfSense integration).
- Enable Emerging Threats / community rulesets for detecting reconnaissance, brute-force, and exploitation traffic.
- Forward Suricata `eve.json` alerts into the **Wazuh SIEM** for centralized correlation and dashboard visualization.
