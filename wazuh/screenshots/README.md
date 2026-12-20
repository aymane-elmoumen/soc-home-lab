# Wazuh Screenshots

This directory stores visual evidence of the live Wazuh SIEM deployment, Ubuntu Client agent connectivity, and SSH brute-force detection testing.

## Available Screenshots

| Filename | Description | Status |
| :--- | :--- | :--- |
| `01-wazuh-services-running.png` | Wazuh manager, indexer, and dashboard services active on SOC server | Available |
| `02a-wazuh-agent-active-terminal.png` | Wazuh agent service running on Ubuntu client | Available |
| `02b-wazuh-agent-connected-dashboard.png` | Wazuh dashboard Endpoints view showing `UbuntuUser` (`192.168.44.141`) as Active | Available |
| `02c-wazuh-agent-details.png` | Agent detail view showing system inventory and baseline MITRE ATT&CK/compliance data | Available |
| `06-kali-hydra-attack.png` | Hydra SSH brute-force attack from Kali (`192.168.44.140`) | Available |
| `07-ubuntu-authlog-bruteforce.png` | `/var/log/auth.log` showing failed and accepted password entries | Available |
| `08-wazuh-bruteforce-alerts.png` | Threat Hunting dashboard alerts and Top 10 MITRE ATT&CK panel | Available |
| `08b-wazuh-bruteforce-events-detail.png` | Event list showing rules `5760`, `5715`, PAM, and sudo events | Available |
| `10-wazuh-custom-rule-firing.png` | Custom correlation rule (`100100`, level 10) firing at top of event list | Available |
| `10b-wazuh-custom-rule-mitre-detail.png` | Expanded custom rule detail showing MITRE ATT&CK `T1110` mapping | Available |
