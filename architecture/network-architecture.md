# Network Architecture

## Overview

This document describes the **three-VM architecture** of the **SOC Home Lab** hosted on **VMware**. Due to host storage constraints, the central SIEM and planned network sensors are co-located on VM 1, while the victim endpoint and attacker machine run on separate VMs.

---

## Three-VM Design

1. **VM 1 — Ubuntu Server 24.04.3 LTS (`SOC / SIEM + Network Sensors`)**
   - Currently runs **Wazuh Manager**, **Wazuh Indexer**, and **Wazuh Dashboard** *(Completed)*.
   - Will also host **Suricata IDS** and **Zeek** directly on the same server *(Planned)*.
2. **VM 2 — Ubuntu Client (`Victim / Endpoint`)**
   - Monitored endpoint running the **Wazuh Agent** and **SSH / test services** *(Active)*.
   - Actively sends host telemetry and security alerts to VM 1.
3. **VM 3 — Kali Linux (`Attacker`)**
   - Runs security testing tools (e.g., **Hydra**, **Nmap**) for controlled attack simulations against VM 2 *(Active for SSH testing)*.

### Logical Topology

```mermaid
flowchart TB
    subgraph VM1["VM 1 — Ubuntu Server 24.04.3 LTS (SOC / SIEM + Network Sensors)"]
        WM["Wazuh Manager"]
        WI["Wazuh Indexer"]
        WD["Wazuh Dashboard"]
        SUR["Suricata IDS (Planned)"]
        ZEEK["Zeek (Planned)"]
    end

    subgraph VM2["VM 2 — Ubuntu Client (Victim)"]
        WA2["Wazuh Agent"]
        SVC["SSH / test services"]
    end

    subgraph VM3["VM 3 — Kali Linux (Attacker)"]
        ATT["Hydra / Nmap / Security testing"]
    end

    VM2 -->|"Endpoint logs & alerts (Active)"| VM1
    VM3 -->|"Controlled attack simulations"| VM2
```

> **Note:** Specific VMware virtual network adapter modes (NAT, Host-Only, or Bridged) and full subnet details are omitted until confirmed from the live VMware settings.

---

## Co-Located NSM + SIEM Design & Network Visibility

- **Why Suricata and Zeek live on VM 1:** Suricata and Zeek write local log files, and because they run on the same host as the Wazuh Manager, the manager can monitor those log files directly (via `<localfile>` entries in `ossec.conf`) without needing a separate Wazuh agent. This is a valid single-host NSM+SIEM design, not a compromise.
- **Promiscuous Mode Requirement:** For Suricata and Zeek on VM 1 to inspect network traffic between **VM 2 (Ubuntu Client)** and **VM 3 (Kali Linux)**—rather than only packets addressed to VM 1 itself—VM 1's VMware network adapter will need **promiscuous mode** enabled.
