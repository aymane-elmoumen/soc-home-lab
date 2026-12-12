# Virtual Machine Configuration

## Hypervisor

- **Platform:** VMware *(Exact product/version, e.g., VMware Workstation Pro / Player / ESXi, to be confirmed)*
- **Host Isolation:** Lab VMs are intended to operate in an isolated or controlled virtual network environment.

---

## Virtual Machine Inventory

| VM Name | Operating System | Role | Status | vCPU | RAM | Disk | Network Mode |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Wazuh Server** | Ubuntu Server 22.04 LTS | Central SIEM (Wazuh Manager, Indexer, Dashboard) | **Active** | *TBD* | *TBD* | *TBD* | *TBD* |
| **Ubuntu Client** | Ubuntu *(Version TBD)* | Monitored Linux Endpoint (Wazuh Agent) | **Active** | *TBD* | *TBD* | *TBD* | *TBD* |
| **Kali Linux** | Kali Linux | Controlled Attacker Machine | **Planned** | *TBD* | *TBD* | *TBD* | *TBD* |
| **pfSense** | pfSense | Firewall & Network Segmentation | **Planned** | *TBD* | *TBD* | *TBD* | *TBD* |
| **Windows Endpoint** | Windows *(Version TBD)* | Monitored Windows Endpoint (Sysmon + Wazuh Agent) | **Planned** | *TBD* | *TBD* | *TBD* | *TBD* |

> **Note:** Resource allocations (vCPU, RAM, disk size) and VMware network adapter modes marked *TBD* should be filled in after verifying the live VMware VM settings.

---

## Snapshot & Backup Practices

- Take clean VMware snapshots before major configuration changes (e.g., before integrating Suricata, Zeek, or pfSense).
- Never commit VMware `.vmdk`, `.vmx`, `.vmsn`, or `.vmem` files to Git (excluded via [`.gitignore`](../.gitignore)).
