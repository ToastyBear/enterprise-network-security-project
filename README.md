# enterprise-network-security-project
Simulated enterprise ICT infrastructure &amp; security engineering project built on Proxmox VE, pfSense, and Windows Server AD—featuring DMZ/VLAN segmentation, Nessus vulnerability remediation (Essential Eight), Splunk SIEM detection rules, and Autopsy digital forensics workflows.

Enterprise ICT Infrastructure & Security Implementation Project


Project Overview

This repository documents an end-to-end simulated enterprise infrastructure and cyber security project designed to mirror real-world corporate network architecture, hardening, monitoring, and incident response workflows.
Built on a virtualised Proxmox VE cluster with pfSense perimeter routing and Windows Server Active Directory, the project covers network segmentation (WAN, LAN, DMZ, SRV, and Management VLANs), vulnerability auditing (Nessus / ASD Essential Eight), centralised SIEM log detection (Splunk), and digital forensics triage (Autopsy).

Enterprise Network Architecture

The environment isolates administrative management, internal domain services, and externally accessible DMZ applications using VLAN-aware virtual bridges and stateful firewall ACLs.

Flowchart
```mermaid
flowchart TD
    INET["Internet / External Network"] <--> PBS["PBS Backup Server"]
    INET <--> WAN["WAN - vmbr0 (172.27.61.xxx/23)"]

    WAN <--> FW_CLUSTER["PFSense A & PFSense B HA Cluster - CARP Sync vmbr6 (10.100.0.0/24) & Suricata IDS"]

    FW_CLUSTER --> LAN["LAN vmbr1 (10.2.1.253/24) - Win11 Workstation (DHCP 10.2.1.xxx)"]
    FW_CLUSTER --> DMZ["DMZ vmbr2 (10.2.2.253/24) - Mattermost (10.2.2.3), Roundcube Mail (10.2.2.4), WordPress CMS (10.2.2.5)"]
    FW_CLUSTER --> SRV["SRV vmbr3 (10.2.3.253/24) - Windows Server AD/DNS (10.2.3.3), Splunk Server (10.2.3.4)"]
    FW_CLUSTER --> MNG["MNG vmbr4 (10.2.4.253/24) - Nessus Admin Machine & Audit Logs (DHCP 10.2.4.xxx)"]

```


Project Modules & Documentation


| Module | Focus Area | Key Technologies & Frameworks |
| :--- | :--- | :--- |
| **[01 - Network & Firewall Architecture](./01-network-firewall-architecture/README.md)** | Proxmox multi-bridge segmentation (`vmbr0`–`vmbr6`), pfSense `CARP`/`XMLRPC` HA failover, `Suricata` IDS/IPS, `PBS` backups, and DMZ isolation | Proxmox VE, PBS, pfSense, Suricata |
| **[02 - Vulnerability Auditing & AD Hardening]()** | Credentialed/uncredentialed scanning from `MNG`, Active Directory (`stl.peas.local`) & `SMBv1` remediation, and baseline alignment | Nessus, Nmap, Enum4linux, Windows Server GPO, ASD Essential Eight |
| **[03 - SIEM Log Monitoring & Detection]()** | Centralised log ingestion into `Splunk` (`10.2.3.4`) across Windows, pfSense, and DMZ hosts; SPL detection rules for scans & brute-force | Splunk Enterprise, Syslog, Windows Event Logs |
| **[04 - Digital Forensics & Incident Triage]()** | Forensically sound disk imaging, cryptographic hashing, Windows registry/event analysis, and PCAP investigation | Autopsy, NetworkMiner, SHA-256 |



Key Engineering & QA Outcomes

• Defense-in-Depth Segmentation: Enforced default-deny inter-VLAN policies in pfSense, blocking unauthorised lateral movement from the DMZ (WordPress/Mattermost) into the internal SRV and LAN segments.

• Proactive Vulnerability Remediation: Executed Nessus credentialed/uncredentialed scans, remediated legacy protocols (SMBv1), hardened OpenSSH/SSL configurations, and verified risk reduction through follow-up scans.

• Real-Time Visibility & Detection: Configured multi-source telemetry into Splunk and Suricata to detect port enumeration, web directory brute-forcing, and anomalous authentication bursts.

• Reproducible Change Control: Validated all firewall, routing, and server updates in isolated test states with documented troubleshooting runbooks and backup verification.
