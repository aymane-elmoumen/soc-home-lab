# Zeek Custom Wazuh Detection Rules

This file documents the custom Wazuh correlation rules (`local_rules.xml`) used to detect threats from Zeek JSON logs (`<group name="zeek,">`).

---

## Rule `100300` — Zeek SSH Password Guessing (`MITRE T1110`)

Matches Zeek's native `SSH::Password_Guessing` notice (`detect-bruteforcing` with `password_guesses_limit=3`) and maps it to MITRE ATT&CK **T1110 (Brute Force)**:

```xml
<group name="zeek,">
  <rule id="100300" level="10">
    <decoded_as>json</decoded_as>
    <field name="note">^SSH::Password_Guessing$</field>
    <description>Zeek: SSH password guessing from $(src)</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

---

## Rule `100310` — Zeek DNS Exfiltration Detection (`MITRE T1048`)

Flags DNS queries with abnormally long subdomain labels (40+ base32/64-style characters) in Zeek's `dns.log` and maps them to MITRE ATT&CK **T1048 (Exfiltration Over Alternative Protocol)**:

```xml
<rule id="100310" level="10">
  <decoded_as>json</decoded_as>
  <field name="query" type="pcre2">^[a-zA-Z0-9+/=]{40,}\.</field>
  <description>Zeek: possible DNS exfiltration, abnormally long query from $(src)</description>
  <mitre><id>T1048</id></mitre>
</rule>
```
