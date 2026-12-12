# Network Architecture

## Overview

This document describes the network topology of the **SOC Home Lab** hosted on **VMware**. The architecture is designed to grow progressively from a core SIEM + endpoint setup into a segmented network monitoring environment.

---

## Current Three-VM Design

Currently, the lab consists of three virtual machines:

1. **Ubuntu Server 22.04 LTS — Wazuh Central SIEM**
   - Hosts the Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard.
   - Receives endpoint telemetry and security events from connected Wazuh Agents.
2. **Ubuntu Client — Monitored Endpoint**
   - Runs the Wazuh Agent and forwards system logs, authentication events, and file integrity monitoring (FIM) data to the Wazuh Server.
3. **Kali Linux — Planned Attacker Machine**
   - Reserved for controlled, authorized attack simulations against lab targets in later phases.
   - *Status: Planned — no attack simulations have been executed yet.*

### Logical Topology (Current State)

```text
+-----------------------------------------------------------------------+
|                       VMware Virtual Network                          |
|  (Network mode e.g. NAT / Host-Only / Bridged: To be confirmed)       |
|                                                                       |
|  +-----------------------------+       +---------------------------+  |
|  |  Ubuntu Server 22.04 LTS    |       |       Ubuntu Client       |  |
|  |  Wazuh Central Server       |<------|       Wazuh Agent         |  |
|  |  IP: [To be documented]     | Agent |  IP: [To be documented]   |  |
|  +-----------------------------+ Comm. +---------------------------+  |
|                                                                       |
|  +-----------------------------+                                      |
|  |         Kali Linux          |                                      |
|  |  Planned Attacker Machine   |  [No active simulations yet]         |
|  |  IP: [To be documented]     |                                      |
|  +-----------------------------+                                      |
+-----------------------------------------------------------------------+
```

> **Note:** Specific IP addresses, subnet ranges, and VMware virtual switch/network adapter modes (NAT, Host-Only, or Bridged) are intentionally omitted until confirmed from the live VMware configuration.

---

## Network Visibility & Planned Expansion

Network-level visibility in a virtualized SOC lab depends directly on how VMware virtual networks are configured:

- **Current Visibility:** Endpoint-level telemetry is collected directly by the Wazuh Agent on the Ubuntu Client and sent over the virtual network to the Wazuh Server.
- **Planned Network Sensors (Suricata & Zeek):**
  - **Suricata** (Network Intrusion Detection System) and **Zeek** (Network Security Monitor) will be integrated progressively in upcoming phases.
  - Because standard virtual switches only forward traffic destined for a VM's own interface, full network visibility for Suricata and Zeek will require an appropriate capture/routing topology (such as promiscuous mode on a dedicated VMware virtual switch, port mirroring/SPAN, or inline routing through **pfSense**).
- **Planned Segmentation (pfSense):**
  - **pfSense** will be introduced to separate lab zones (e.g., management/SIEM subnet, monitored endpoint subnet, and isolated attacker subnet) and act as a central inspection and firewalling point.
