# Network Architecture

## Overview

This document describes the **four-VM architecture** of the **SOC Home Lab** hosted on **VMware**. It separates the central SIEM, the dedicated network sensor, the victim endpoint, and the attacker machine.

---

## Four-VM Design

1. **VM 1 — Ubuntu Server 22.04 LTS (`SOC / SIEM`) — *Completed***
   - Runs **Wazuh Manager**, **Wazuh Indexer**, and **Wazuh Dashboard**.
   - Receives endpoint telemetry from VM 3 (and will receive network sensor logs from VM 2 once deployed).
2. **VM 2 — Ubuntu Server (`Network Sensor`) — *Planned***
   - Will run **Suricata IDS**, **Zeek**, and a **Wazuh Agent**.
   - Inspects network traffic and forwards Suricata/Zeek security logs to VM 1.
3. **VM 3 — Ubuntu Client (`Victim`) — *Wazuh Agent Connected***
   - Monitored endpoint running the **Wazuh Agent** and **SSH / test services**.
   - Actively sends host telemetry and security alerts to VM 1.
4. **VM 4 — Kali Linux (`Attacker`) — *Planned***
   - Runs **Nmap** and security testing tools for controlled attack simulations against VM 3.
   - *Status: Planned — no attack simulations have been executed yet.*

### Logical Topology

```mermaid
flowchart TB
    subgraph VM1["VM 1 — Ubuntu Server (SOC / SIEM)"]
        WM["Wazuh Manager"]
        WI["Wazuh Indexer"]
        WD["Wazuh Dashboard"]
    end

    subgraph VM2["VM 2 — Ubuntu Server (Network Sensor - Planned)"]
        SUR["Suricata IDS"]
        ZEEK["Zeek"]
        WA2["Wazuh Agent"]
    end

    subgraph VM3["VM 3 — Ubuntu Client (Victim)"]
        WA3["Wazuh Agent"]
        SVC["SSH / test services"]
    end

    subgraph VM4["VM 4 — Kali Linux (Attacker - Planned)"]
        NMAP["Nmap"]
        TEST["Security testing"]
    end

    VM2 -->|"Security logs forwarded to Wazuh (Planned)"| VM1
    VM3 -->|"Endpoint logs & alerts (Active)"| VM1
    VM4 -.->|"Controlled testing (Planned)"| VM3
```

> **Note:** Specific IP addresses, subnets, and VMware virtual network adapter modes (NAT, Host-Only, or Bridged) are omitted until confirmed from the live VMware settings.

---

## Network Visibility & Planned Expansion

Network visibility in a virtualized SOC lab depends directly on how VMware virtual networks are configured:

- **Current Visibility:** Endpoint telemetry from **VM 3 (Ubuntu Client)** is collected by the Wazuh Agent and transmitted to **VM 1 (Wazuh Server)**.
- **Planned Network Visibility (VM 2):**
  - Deploying **Suricata IDS** and **Zeek** on a dedicated **Network Sensor (VM 2)** requires capturing traffic between **VM 4 (Kali Linux)** and **VM 3 (Ubuntu Client)** (e.g., via promiscuous mode on a VMware virtual switch, port mirroring/SPAN, or routing through **pfSense**).
  - VM 2's **Wazuh Agent** will forward Suricata (`eve.json`) and Zeek logs to VM 1 for unified SIEM correlation.
