# Zeek — Network Security Monitoring (Planned)

> **Status:** Planned (Not yet implemented)

## Planned Role in the SOC Lab

**Zeek** will be deployed for passive Network Security Monitoring (NSM) and deep protocol analysis, generating structured metadata logs (`conn.log`, `dns.log`, `http.log`, `ssl.log`, etc.) to complement Suricata's signature-based alerts.

## Planned Objectives

- Capture and analyze east-west and north-south lab traffic.
- Generate rich connection, DNS, HTTP, and TLS metadata for threat hunting.
- Ingest Zeek JSON logs into **Wazuh** for network-to-endpoint event correlation.
