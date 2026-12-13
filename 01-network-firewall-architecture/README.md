Module 01: Enterprise Network & Perimeter Firewall Architecture

1. Objective

Architect, deploy, and validate a segmented enterprise network on Proxmox VE using dual pfSense firewalls configured for High Availability (CARP and XMLRPC Sync) and Suricata Intrusion Detection/Prevention (IDS/IPS). The environment isolates administrative tooling, core identity and SIEM servers, and externally facing DMZ applications across dedicated Proxmox virtual bridges (vmbr0–vmbr6).

2. Network Topology & Bridge Segmentation

Network segmentation was implemented on Proxmox VE using dedicated Linux bridges (vmbr0 through vmbr6) connected to PFSense A (Primary) and PFSense B (Secondary HA failover), with off-site/external backup connectivity to a Proxmox Backup Server (PBS).
```mermaid
flowchart TD
    INET["Internet / External Network"] <--> PBS["PBS Backup Server"]
    INET <--> WAN["WAN - vmbr0 (172.27.61.xxx/23)"]

    WAN <--> FW_CLUSTER["PFSense A & PFSense B HA Cluster<br/>(HA CARP Sync: vmbr6 10.100.0.0/24 | IDS: Suricata)"]

    FW_CLUSTER --> LAN["LAN - vmbr1 (Gateway: 10.2.1.253/24)<br/>Win11 Workstation (DHCP 10.2.1.xxx)"]
    FW_CLUSTER --> DMZ["DMZ - vmbr2 (Gateway: 10.2.2.253/24)<br/>Mattermost (10.2.2.3) | Mail/Roundcube (10.2.2.4) | WordPress CMS (10.2.2.5)"]
    FW_CLUSTER --> SRV["SRV - vmbr3 (Gateway: 10.2.3.253/24)<br/>Windows Server AD/DNS (10.2.3.3) | Splunk Server (10.2.3.4)"]
    FW_CLUSTER --> MNG["MNG - vmbr4 (Gateway: 10.2.4.253/24)<br/>Nessus Admin Machine & Audit Logs (DHCP 10.2.4.xxx)"]
```

| Zone | Proxmox Bridge | Gateway / Subnet | Hosted Systems & Addressing | Firewall & Isolation Policy |
| :--- | :--- | :--- | :--- | :--- |
| **WAN** | `vmbr0` | `172.27.61.xxx/23` | External edge interface & Proxmox Backup Server (PBS) path | Default deny inbound; explicit NAT port-forwarding only for authorised DMZ services |
| **HA Sync** | `vmbr6` | `10.100.0.0/24` | `PFSense A` ↔ `PFSense B` CARP & XMLRPC link | Isolated heartbeat and state-synchronisation link (`pfsync` & TCP `443` XMLRPC) |
| **LAN** | `vmbr1` | `10.2.1.253/24` | Win11 Workstation (`DHCP 10.2.1.xxx`) | Permitted outbound internet via NAT; controlled access to `SRV` (AD/DNS) and `DMZ` apps |
| **DMZ** | `vmbr2` | `10.2.2.253/24` | Mattermost (`10.2.2.3`), Roundcube Mail (`10.2.2.4`), WordPress CMS (`10.2.2.5`) | Semi-trusted zone; strictly prohibited from initiating connections into `LAN`, `SRV`, or `MNG` |
| **SRV** | `vmbr3` | `10.2.3.253/24` | Windows Server (`10.2.3.3`), Splunk Server (`10.2.3.4`) | High-trust core infrastructure; blocks unsolicited inbound traffic from `DMZ` and `WAN` |
| **MNG** | `vmbr4` | `10.2.4.253/24` | Nessus Admin Machine & Archived Logs (`DHCP 10.2.4.xxx`) | Administrative & security auditing zone; authorized to scan internal/DMZ segments |


3. Core Engineering Implementations

    A. pfSense High Availability (HA) & CARP Failover (vmbr6)
    
      • Configured PFSense A and PFSense B across a dedicated sync bridge (vmbr6, 10.100.0.0/24) using CARP virtual IPs (10.2.x.253) as the default gateway for each internal segment.
      
      • Enabled pfsync for stateful connection table replication and XMLRPC Sync to automatically mirror firewall rules, aliases, NAT policies, and certificates across both firewall nodes.
    
    B. Suricata IDS/IPS Deployment & Custom Rule Engineering
    
      • Deployed Suricata on the pfSense cluster to inspect traffic across segmented bridges (vmbr1–vmbr4), using customised HOME_NET and EXTERNAL_NET aliases to reduce false positives from legitimate Nessus (10.2.4.xxx) vulnerability scans.
      
      • Authored custom Suricata signatures to alert on and block unauthorized inter-VLAN port scanning, SMB/LDAP enumeration attempts, and anomalous lateral movement originating from DMZ hosts (10.2.2.0/24).
    
    C. Proxmox VE Virtualisation & PBS Backup Integration
    
      • Built isolated virtual switches (vmbr1–vmbr4, vmbr6) in Proxmox VE to enforce Layer 2 separation between segments.
      
      • Integrated Proxmox Backup Server (PBS) for encrypted, incremental VM snapshot backups and verified storage pool health via CLI (pvesm status and /etc/pve/storage.cfg).
    
4. Technical Troubleshooting & Quality Assurance Log

During deployment and validation, several infrastructure and security issues were systematically diagnosed, resolved, and verified:   

        A. pfSense HA XMLRPC Config Sync Timeout (vmbr6 / 10.100.0.0/24)
             
        • Symptom: ICMP ping succeeded between PFSense A and PFSense B over vmbr6, but XMLRPC configuration synchronisation timed out. 
        • Root Cause & Fix: Verified matching WebGUI HTTPS port settings across both nodes, added an explicit firewall pass rule on the SYNC interface (10.100.0.0/24) permitting TCP 443 between peer IPs, and confirmed clean state synchronisation in Status -> System Logs.
          
        B. LAN-to-DMZ Mattermost Connectivity & Reverse DNS Diagnostics (10.2.2.3:8065)
    
        • Symptom: Testing connectivity from LAN (10.2.1.xxx) to the DMZ Mattermost server (10.2.2.3:8065) using nc -zv stalled on inverse host lookup. 
        • Root Cause & Fix: Bypassed DNS resolution with nc -znvw 3 10.2.2.3 8065 to isolate TCP socket testing, confirming (UNKNOWN) 8065 (?) open, verifying LAN -> DMZ pass rules, and confirming DMZ -> LAN isolation via live firewall logs.
          
        C. WAN-to-SRV Splunk Access & RFC1918 Private Network Blocking (10.2.3.4:8000)
          
        • Symptom: External test connections from WAN (vmbr0) could not reach the Splunk Server (10.2.3.4) in SRV despite host firewall rules allowing inbound traffic.
        • Root Cause & Fix: Identified that RFC1918 private network blocking on vmbr0 and missing NAT port-forward/WAN pass rules were dropping packets; configured explicit NAT/ACL rules and verified packet traversal via pfSense packet capture.
        
        D. Proxmox Hypervisor Storage & Locked VM Snapshot Recovery
          
        • Symptom: A Windows Server (10.2.3.3) backup stalled in snapshot mode, locking VM operations, while OS disk capacity approached saturation.
        • Root Cause & Fix: Audited storage pools via CLI (pvesm status), safely unlocked the VM (qm unlock), expanded the virtual disk allocation in Proxmox, and extended the NTFS partition inside Windows Server Disk Management—confirming clean snapshot backups to PBS afterward.
