# 🛡️ SSH Brute-Force Detection (Hydra → Wazuh)

After validating the base Wazuh install and agent connection, I ran a realistic attack scenario instead of relying only on a simple failed-login test. Using Kali Linux as the attacker machine, I performed an SSH brute-force attack against the monitored Ubuntu endpoint using Hydra, then verified detection at every layer: the raw system log, Wazuh's default correlation rules, and a custom rule I wrote and mapped to MITRE ATT&CK.

Confirming all three core Wazuh services (manager, indexer, dashboard) are active on the SOC server before starting the test.

![Wazuh services running](../wazuh/screenshots/01-wazuh-services-running.png)

The Wazuh agent service running on the Ubuntu client (the "victim" machine in this scenario).

![Wazuh agent active in terminal](../wazuh/screenshots/02a-wazuh-agent-active-terminal.png)

The Wazuh dashboard's Endpoints view confirming the agent (UbuntuUser, 192.168.44.141) is registered and reporting as Active.

![Wazuh agent connected in dashboard](../wazuh/screenshots/02b-wazuh-agent-connected-dashboard.png)

Agent detail view showing system inventory and baseline MITRE ATT&CK/compliance data before the attack, for comparison with post-attack results.

![Wazuh agent details](../wazuh/screenshots/02c-wazuh-agent-details.png)

Running Hydra from Kali (192.168.44.140) against the Ubuntu client's SSH service, using a small wordlist with the correct password placed last to simulate both failed attempts and an eventual successful breach.

![Kali Hydra SSH brute-force attack](../wazuh/screenshots/06-kali-hydra-attack.png)

Local evidence on the victim machine: /var/log/auth.log showing repeated "Failed password" entries from the attacker's IP, followed by an "Accepted password" entry once the correct credential was tried.

![Ubuntu auth.log brute-force evidence](../wazuh/screenshots/07-ubuntu-authlog-bruteforce.png)

Wazuh's Threat Hunting dashboard for the same time window: 20 total alerts, 9 authentication failures and 5 successes, with the Top 10 MITRE ATT&CK panel automatically surfacing Password Guessing, SSH, Valid Accounts, and Remote Services, matching the attack pattern.

![Wazuh Threat Hunting brute-force alerts](../wazuh/screenshots/08-wazuh-bruteforce-alerts.png)

The underlying event list showing the full attack lifecycle in sequence: repeated "sshd: authentication failed" (rule 5760), the successful "sshd: authentication success" (rule 5715), and the PAM session open/close and sudo events that followed.

![Wazuh brute-force events detail](../wazuh/screenshots/08b-wazuh-bruteforce-events-detail.png)

After enabling a custom correlation rule (rule ID 100100, 5+ failed logins within 60 seconds from the same source), re-running the attack shows Wazuh firing this higher-severity rule (level 10) at the top of the event list, above the individual failure events it's built from.

![Wazuh custom rule 100100 firing](../wazuh/screenshots/10-wazuh-custom-rule-firing.png)

Expanded detail of the custom rule firing, showing it correctly tagged with rule.mitre.id: T1110, rule.mitre.tactic: Credential Access, and rule.mitre.technique: Brute Force — confirming the custom rule is both functionally correct and properly mapped to the MITRE ATT&CK framework.

![Wazuh custom rule MITRE ATT&CK detail](../wazuh/screenshots/10b-wazuh-custom-rule-mitre-detail.png)

This test confirms the full detection pipeline end-to-end: an attack performed on a separate attacker VM is observed by the agent, forwarded to the manager, correlated against both default and custom rules, and surfaced in the dashboard with accurate MITRE ATT&CK mapping — not just a passive log viewer, but an active detection and correlation engine.
