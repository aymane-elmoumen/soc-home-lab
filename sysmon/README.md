# Sysmon — Windows Endpoint Telemetry (Planned)

> **Status:** Planned (Not yet implemented)

## Planned Role in the SOC Lab

**Sysmon (System Monitor)** will be deployed on a planned Windows endpoint alongside the Wazuh Agent to provide high-fidelity endpoint telemetry beyond standard Windows Event Logs.

## Planned Objectives

- Install Sysmon with a community-vetted configuration (such as SwiftOnSecurity or Olaf Hartong's modular config).
- Capture process creation (Event ID 1), network connections (Event ID 3), file creation, and registry modifications.
- Forward `Microsoft-Windows-Sysmon/Operational` logs to **Wazuh** for detection engineering and incident triage.
