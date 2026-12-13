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
flowchart TB
WAN["WAN / External Network<br/>(Simulated Internet & Attacker Host)"] --> PFS["pfSense Perimeter Firewall & HA Router<br/>(NAT, Stateful ACLs, Suricata IDS/IPS, OpenVPN)"]
PFS --> MNG["MNG VLAN<br/>Proxmox Management & Admin Hosts"]
PFS --> LAN["LAN VLAN<br/>Corporate Workstations"]
PFS --> SRV["SRV VLAN<br/>Windows Server (AD DS / DNS / GPO)<br/>Splunk SIEM & Internal Mail"]
PFS --> DMZ["DMZ VLAN<br/>WordPress, Mattermost & Nessus Scanner"]
```


Project Modules & Documentation


Module	Focus Area	Key Technologies & Frameworks

01 - Network & Firewall Architecture
	Proxmox VLAN-aware bridging, pfSense 5-VLAN segmentation, HA config sync, Suricata IDS/IPS, and DMZ isolation	Proxmox VE, pfSense, Suricata, OpenVPN
	
02 - Vulnerability Auditing & AD Hardening
	Internal/external vulnerability scanning, Active Directory & SMBv1 remediation, and security baseline alignment	Nessus, Nmap, Enum4linux, Windows Server GPO, ASD Essential Eight
	
03 - SIEM Log Monitoring & Detection
	Centralised log ingestion across Windows, pfSense, and DMZ servers; SPL detection queries for reconnaissance & brute-force	Splunk Enterprise, Syslog, Windows Event Logs
	
04 - Digital Forensics & Incident Triage
	Forensically sound disk imaging, cryptographic hashing, Windows registry/event analysis, and PCAP investigation	Autopsy, NetworkMiner, SHA-256


Key Engineering & QA Outcomes

• Defense-in-Depth Segmentation: Enforced default-deny inter-VLAN policies in pfSense, blocking unauthorised lateral movement from the DMZ (WordPress/Mattermost) into the internal SRV and LAN segments.

• Proactive Vulnerability Remediation: Executed Nessus credentialed/uncredentialed scans, remediated legacy protocols (SMBv1), hardened OpenSSH/SSL configurations, and verified risk reduction through follow-up scans.

• Real-Time Visibility & Detection: Configured multi-source telemetry into Splunk and Suricata to detect port enumeration, web directory brute-forcing, and anomalous authentication bursts.

• Reproducible Change Control: Validated all firewall, routing, and server updates in isolated test states with documented troubleshooting runbooks and backup verification.
