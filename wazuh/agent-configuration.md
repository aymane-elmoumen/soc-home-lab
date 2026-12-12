# Wazuh Agent Configuration (Ubuntu Client)

## Why Wazuh Agents Are Used

The **Wazuh Agent** is a lightweight endpoint service installed on monitored hosts. It collects local security telemetry—such as system logs, authentication events, file integrity changes, and vulnerability inventory—and transmits it securely to the Wazuh Manager for correlation and alerting.

---

## Verified Implementation Summary

The following milestones have been verified in the live lab:

- **Monitored Endpoint:** Ubuntu Client (running on VMware).
- **Enrollment:** Ubuntu Client is connected to the Wazuh Server via the Wazuh Agent.
- **Agent Status:** Verified as **Active** in the Wazuh Dashboard.
- **Telemetry Ingestion:** Confirmed that security alerts from the endpoint are displayed in the Wazuh Dashboard.

---

## Enrollment Process

> **Requires Confirmation:** The exact enrollment commands, agent version, and manager IP/FQDN used during the Ubuntu Client setup are not yet recorded in this repository.

In a standard Wazuh deployment, agent enrollment follows this general workflow:

1. **Deploy the agent** on the Ubuntu Client (via the Wazuh APT repository or package generated from the Wazuh Dashboard's *Deploy new agent* wizard).
2. **Configure the manager address** in `/var/ossec/etc/ossec.conf` (`<server><address>...</address></server>`).
3. **Register and start the agent** so it authenticates with the Wazuh Manager (port `1515/tcp` for registration, `1514/tcp` for ongoing agent communication).

*(Once you confirm the exact commands used on your Ubuntu Client, add them here—without including any agent authentication keys from `/var/ossec/etc/client.keys`.)*

---

## How Security Events Are Collected

Once active, the Wazuh Agent on the Ubuntu Client collects and forwards telemetry including:

- **Log Data Collection:** System and authentication logs (e.g., `/var/log/auth.log`, `/var/log/syslog`).
- **File Integrity Monitoring (FIM):** Tracks creation, modification, and deletion of monitored files and directories.
- **System Inventory & SCA:** Periodically reports installed packages, running processes, and Security Configuration Assessment (SCA) checks.

Events are sent encrypted to the Wazuh Manager, evaluated against Wazuh rulesets, indexed by the Wazuh Indexer, and surfaced in the Wazuh Dashboard.

---

## Verifying Agent Connectivity & Status

### On the Ubuntu Client

```bash
sudo systemctl status wazuh-agent
```

### On the Wazuh Server

```bash
sudo /var/ossec/bin/agent_control -l
```

### In the Wazuh Dashboard

1. Navigate to **Agents** (or **Endpoint Summary**) in the Wazuh Dashboard.
2. Confirm the Ubuntu Client appears with status **Active**.
3. Open **Security Events** to confirm alerts are being ingested.

- **Evidence:** Screenshots to be added at:
  - `wazuh/screenshots/wazuh-agent-connected.png`
  - `wazuh/screenshots/wazuh-security-events.png`
