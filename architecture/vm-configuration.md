# Virtual Machine Configuration

## Hypervisor

- **Platform:** VMware *(Exact product/version, e.g., VMware Workstation Pro / Player / ESXi, to be confirmed)*
- **Isolation:** Lab VMs are intended to run inside an isolated or controlled virtual network.

---

## Virtual Machine Inventory

| VM | Operating System | Role | Components | Status | vCPU | RAM | Disk | Network Mode |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VM 1** | Ubuntu Server 22.04 LTS | **SOC / SIEM** | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard | **Active** | *TBD* | *TBD* | *TBD* | *TBD* |
| **VM 2** | Ubuntu Server | **Network Sensor** | Suricata IDS, Zeek, Wazuh Agent | **Planned** | *TBD* | *TBD* | *TBD* | *TBD* |
| **VM 3** | Ubuntu Client | **Victim** | Wazuh Agent, SSH / test services | **Active** | *TBD* | *TBD* | *TBD* | *TBD* |
| **VM 4** | Kali Linux | **Attacker** | Nmap, Security testing | **Planned** | *TBD* | *TBD* | *TBD* | *TBD* |
| **Optional** | pfSense / Windows | **Firewall / Windows Endpoint** | pfSense / Sysmon + Wazuh Agent | **Planned** | *TBD* | *TBD* | *TBD* | *TBD* |

> **Note:** Resource allocations (vCPU, RAM, disk size) and VMware network adapter modes marked *TBD* can be filled in after verifying the live VMware VM settings.

---

## Snapshot & Backup Practices

- Take clean VMware snapshots before major configuration changes (e.g., before deploying VM 2 sensors or running Kali Linux simulations).
- Never commit VMware `.vmdk`, `.vmx`, `.vmsn`, or `.vmem` files to Git (excluded via [`.gitignore`](../.gitignore)).
