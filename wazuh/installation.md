# Wazuh Server Installation

## Objective

Deploy a centralized Wazuh SIEM server on **Ubuntu Server 24.04.3 LTS** within **VMware** to collect, index, analyze, and visualize security telemetry from lab endpoints.

---

## Environment

- **Hypervisor:** VMware
- **Operating System:** Ubuntu Server 24.04.3 LTS
- **Role:** All-in-one Wazuh Central Server

---

## Wazuh Architecture & Components

A standard single-node Wazuh deployment consists of four core components:

1. **Wazuh Server (Manager):** Receives telemetry from Wazuh Agents, decodes and analyzes events against detection rules, and triggers alerts.
2. **Wazuh Indexer:** OpenSearch-based search and analytics engine that stores and indexes alerts and security events.
3. **Wazuh Dashboard:** Web-based UI for visualizing alerts, managing agents, monitoring compliance, and investigating security events.
4. **Filebeat:** Ships alerts and archives from the Wazuh Manager to the Wazuh Indexer.

---

## Installation Procedure

### Verified Implementation Status

- Wazuh has been installed on **Ubuntu Server 24.04.3 LTS**.
- The **Wazuh Dashboard** has been successfully accessed.

### Commands & Installation Method

> **Requires Confirmation:** The exact installation commands, Wazuh version, and installation method (e.g., Wazuh assisted installation script `wazuh-install.sh` vs. manual step-by-step package installation) were not present in the local repository files and require confirmation from the lab server's command history before documenting verbatim.

Once confirmed, record the exact commands used here (redacting any generated passwords or tokens).

---

## Service Verification

To verify that all core Wazuh services are running on Ubuntu Server 24.04.3 LTS, standard service checks include:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
sudo systemctl status filebeat
```

*(Note: Verify which of these services are active on your VM and record any custom port or firewall rules if applicable.)*

---

## Dashboard Access

- **Status:** Confirmed accessible from the lab environment.
- **Access URL:** `https://<WAZUH_SERVER_IP>` *(Actual IP address omitted pending confirmation/redaction)*
- **Evidence:** Screenshot to be added at `wazuh/screenshots/wazuh-dashboard-overview.png`.

---

## Troubleshooting Notes

*No deployment issues have been documented yet. Add any VMware networking, firewall (`ufw`), memory allocation, or certificate issues encountered during setup here.*
