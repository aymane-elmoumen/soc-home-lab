# pfSense — Firewall & Network Segmentation (Planned)

> **Status:** Planned (Not yet implemented)

## Planned Role in the SOC Lab

**pfSense** will serve as the virtual firewall and router for the SOC home lab, segmenting the environment into dedicated security zones (e.g., SIEM/management, monitored endpoints, and isolated attacker network).

## Planned Objectives

- Implement firewall rules to control traffic between lab subnets.
- Enable syslog forwarding from pfSense to the **Wazuh Server**.
- Provide a centralized traffic choke point for **Suricata** and **Zeek** monitoring.
