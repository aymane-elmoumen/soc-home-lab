# Incident Reports

> **Status:** Active — Initial SSH brute-force detection report published.

## Available Reports

| Report | Attack / Scenario | Detection Source(s) | MITRE ATT&CK | Link |
| :--- | :--- | :--- | :--- | :--- |
| **01** | SSH Brute-Force (`Hydra → Wazuh`) | Wazuh (`/var/log/auth.log`, rules `5760`, `5715`, custom rule `100100`) | `T1110` (Credential Access / Brute Force) | [01-ssh-bruteforce.md](01-ssh-bruteforce.md) |

## Overview

This directory contains structured SOC analyst incident reports written after executing controlled attack scenarios, documenting alert triage, evidence, MITRE ATT&CK mapping, and detection tuning.
