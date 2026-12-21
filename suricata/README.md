# Suricata — Network Intrusion Detection System

> **Status:** Completed

## Overview

Suricata runs on the same VM as the Wazuh manager (192.168.44.143) and inspects traffic between the Kali attacker (192.168.44.140) and the Ubuntu victim (192.168.44.141). It uses the Emerging Threats Open rules plus two custom rules. Wazuh reads Suricata's eve.json directly, and a custom Wazuh rule (100200) raises the SSH alert to level 10 and maps it to MITRE ATT&CK T1110. Log rotation is configured to limit disk usage.

> Custom rules file: [`local.rules`](local.rules)

---

## Implementation & Validation

HOME_NET limited to the two protected hosts, so the attacker is treated as external. Also sets the capture interface, Community ID and custom rule file.

![Suricata HOME_NET and interface configuration](screenshots/03-config-homenet-interface.png)

Custom rules: a visibility test and detection of repeated SSH connections from one source.

![Custom Suricata rules](screenshots/04-custom-suricata-rules.png)

Configuration test passing before starting the service.

![Suricata configuration test passed](screenshots/05-config-test-passed.png)

Suricata alerting on a ping between two other VMs, confirming it can see their traffic.

![Suricata ping detected in fast.log](screenshots/08-ping-detected-fastlog.png)

Wazuh manager configured to ingest Suricata's eve.json.

![Wazuh localfile configuration for Suricata](screenshots/09-wazuh-localfile-config.png)

Custom Wazuh rule 100200, built on the default Suricata alert rule 86601.

![Custom Wazuh Suricata rule 100200](screenshots/10-wazuh-suricata-rule.png)

SSH brute-force attack with Hydra from Kali.

![Hydra SSH attack from Kali](screenshots/11-hydra-attack.png)

Suricata detecting the repeated SSH connections.

![Suricata SSH detection in fast.log](screenshots/12-ssh-detected-fastlog.png)

One attack detected at two layers: network (rule 100200) and host (rule 100100).

![Wazuh host and network alerts](screenshots/13-wazuh-host-and-network-alerts.png)

Alert detail with the attacker IP and MITRE ATT&CK T1110 (Brute Force).

![Wazuh Suricata MITRE ATT&CK detail](screenshots/14-wazuh-suricata-mitre-detail.png)

---

## Limitations

SSH is encrypted, so the Suricata rule counts connections rather than failed passwords. The host rule confirms the authentication failures.
