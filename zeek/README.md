# Zeek — Network Security Monitoring

> **Status:** Completed

## Overview

Zeek runs on the same VM as the Wazuh manager and Suricata (192.168.44.143), providing deep protocol-level visibility alongside Suricata's signature-based alerts. Zeek's built-in SSH brute-force detection (detect-bruteforcing) is tuned for this lab (password_guesses_limit=3) and correlated with a custom Wazuh rule (100300, MITRE T1110). A second custom rule (100310) detects DNS exfiltration by flagging abnormally long DNS query labels (40+ characters, matching base32/64-style encoding), mapped to MITRE T1048 (Exfiltration Over Alternative Protocol).

> Custom Wazuh rules documentation: [`local-detections.md`](local-detections.md)

---

## Implementation & Validation

Zeek configured for JSON logging, Community ID (to correlate with Suricata), and a lowered SSH password-guessing threshold suited to this lab.

![Zeek JSON and Community ID configuration](screenshots/01-zeek-config.png)

Zeek deployed and running via zeekctl.

![Zeek running via zeekctl](screenshots/02-zeek-running.png)

Custom Wazuh rule 100300, built on Zeek's native SSH::Password_Guessing notice.

![Custom Wazuh rule 100300 for Zeek](screenshots/03-wazuh-zeek-rule.png)

SSH brute-force attack with Hydra from Kali, used to test cross-tool correlation.

![Hydra SSH brute-force attack from Kali](screenshots/04-hydra-attack.png)

One brute-force attack detected independently by three tools: the Wazuh host agent (rule 100100), Suricata (rule 100200), and Zeek (rule 100300) — all within seconds of each other.

![Three-layer correlation across Wazuh, Suricata, and Zeek](screenshots/05-three-layer-correlation.png)

Custom Wazuh rule 100310, flagging DNS queries with abnormally long subdomain labels, a common sign of DNS tunneling/exfiltration tools.

![Custom Wazuh rule 100310 for DNS exfiltration](screenshots/06-dns-exfil-rule.png)

Simulating data exfiltration by encoding data as base32 and leaking it through DNS queries to an external domain, from the compromised victim host.

![DNS exfiltration simulation commands](screenshots/07-dns-exfil-commands.png)

Zeek's dns.log capturing the exfiltration queries at the protocol level, regardless of whether the domain resolved.

![Zeek dns.log capturing exfiltration queries](screenshots/08-zeek-dns-log.png)

Rule 100310 firing on the DNS exfiltration attempt, confirmed via the Wazuh alert log (MITRE T1048).

![Wazuh alert log showing rule 100310 firing](screenshots/09-wazuh-dns-exfil-alert.png)

---

## Verification notes

Rule 100310 (and, in the Suricata phase, rule 100302) were confirmed via Wazuh's alert log (alerts.json) rather than the dashboard search, due to an intermittent indexer/Filebeat sync gap observed in this environment. The detection engine itself fired correctly in both cases, with full MITRE tagging.
