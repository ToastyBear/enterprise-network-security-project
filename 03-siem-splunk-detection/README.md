# Module 03: Centralised SIEM Log Monitoring & Threat Detection

## 1. Objective

Deploy and configure a centralised **Splunk Enterprise** SIEM server (`10.2.3.4` in `SRV`) to ingest, parse, and correlate security telemetry across Windows Active Directory (`10.2.3.3`), **pfSense** perimeter/inter-VLAN firewalls, and externally facing **DMZ** applications (`Mattermost`, `Roundcube/Postfix/Dovecot`, and `WordPress`). Built custom Search Processing Language (SPL) detection rules to identify reconnaissance bursts, brute-force authentication attempts, and anomalous persistence events while tuning out benign administrative noise.

---

## 2. Log Ingestion & Detection Architecture

```mermaid
flowchart TD
    WIN["Windows Server AD/DNS (10.2.3.3) & Win11 (10.2.1.xxx)<br/>Splunk Universal Forwarder (Security, System, PowerShell)"] --> SPLUNK["Splunk SIEM Server (10.2.3.4 - SRV vmbr3)<br/>Indexers, Field Extractions & Alert Rules"]
    PFS["PFSense A & B Cluster + Suricata IDS<br/>Remote Syslog (UDP/TCP 514)"] --> SPLUNK
    DMZ["DMZ Hosts (10.2.2.3 - 10.2.2.5)<br/>Mattermost, Postfix/Dovecot, WordPress Logs"] --> SPLUNK

    SPLUNK --> DETECT["SPL Detection Queries & Dashboards"]
    DETECT --> TRIAGE["SOC Alert Triage & Incident Response Escalation"]
```

---

## 3. Telemetry Sources & Ingestion Matrix

| Log Source | Segment & IP | Collection Method | Key Events & Telemetry Captured |
| :--- | :--- | :--- | :--- |
| **Windows Server (`domain.local`)** | `SRV` (`10.2.3.3`) | Splunk Universal Forwarder | Logon/logoff events (`4624`, `4625`), privilege escalation (`4672`), new service creation (`7045`), scheduled tasks (`4698`), and account lockouts (`4740`) |
| **Windows 11 Workstation** | `LAN` (`10.2.1.xxx`) | Splunk Universal Forwarder | Endpoint authentication attempts, process creation, and local security policy changes |
| **PFSense A/B & Suricata IDS** | Perimeter / All Bridges | Remote Syslog (`514`) | Blocked inter-VLAN traffic (`filterlog`), NAT translations, VPN authentications, and Suricata IDS/IPS signature alerts |
| **Mattermost Server** | `DMZ` (`10.2.2.3`) | Universal Forwarder / Syslog | Failed user logins, API token events, and administrative configuration changes |
| **Mail Server (Postfix/Dovecot/Roundcube)** | `DMZ` (`10.2.2.4`) | Universal Forwarder / Syslog | SMTP/IMAP authentication failures, relay attempts, and webmail brute-force bursts |
| **WordPress CMS** | `DMZ` (`10.2.2.5`) | Universal Forwarder / Syslog | Web access/error logs (`HTTP 401/403/404` spikes), `wp-login.php` brute-force attempts, and directory enumeration |

---

## 4. Custom SPL Detection Rules & Use Cases

### A. Active Directory Brute-Force & Password Spraying Detection

* **Threat Scenario:** An external or compromised internal host attempts rapid failed logins across multiple `domain.local` accounts followed by a successful authentication (`EventCode=4625` → `EventCode=4624`).

* **SPL Detection Query:**

```spl
index=windows sourcetype="WinEventLog:Security" (EventCode=4625 OR EventCode=4624)
| stats count(eval(EventCode=4625)) AS failed_logins count(eval(EventCode=4624)) AS success_logins values(TargetUserName) AS targeted_users BY src_ip
| where failed_logins >= 10
| sort - failed_logins
```

### B. Inter-VLAN Port Scan & Reconnaissance Burst (`pfSense`)

* **Threat Scenario:** A host in `DMZ` (`10.2.2.0/24`) or `LAN` (`10.2.1.0/24`) probes multiple closed ports across `SRV` (`10.2.3.0/24`) or `MNG` (`10.2.4.0/24`), triggering sequential firewall blocks.

* **SPL Detection Query:**

```spl
index=firewall sourcetype="pfsense:filterlog" action="block"
| stats dc(dest_port) AS unique_ports_probed values(dest_ip) AS target_hosts count AS total_blocks BY src_ip
| where unique_ports_probed >= 15
| sort - unique_ports_probed
```

### C. Suspicious Service Creation & Scheduled Task Persistence

* **Threat Scenario:** Post-exploitation persistence via newly registered Windows services (`EventCode=7045`) or scheduled tasks (`EventCode=4698`) outside approved maintenance windows.

* **SPL Detection Query:**

```spl
index=windows sourcetype="WinEventLog:System" EventCode=7045
| table _time host ServiceName ImagePath ServiceType StartType AccountName
| sort - _time
```

### D. DMZ Web Directory Enumeration & Login Brute-Force

* **Threat Scenario:** Automated tools (`Gobuster`, `Nikto`, or credential stuffers) generating high volumes of `HTTP 404` or `POST /wp-login.php` requests against `10.2.2.5`.

* **SPL Detection Query:**

```spl
index=web sourcetype="access_combined" (status=404 OR status=401 OR uri_path="*wp-login.php*")
| stats count AS request_count dc(uri_path) AS unique_paths BY clientip status
| where request_count >= 30
| sort - request_count
```

---

## 5. Alert Tuning, False-Positive Reduction & Log Hygiene

* **Allowlisting Authorised Security Scans:** Excluded the `MNG` **Nessus Admin Machine** (`10.2.4.xxx`) from triggering false-positive reconnaissance alerts during scheduled vulnerability audit windows while retaining full raw log visibility.

* **Index & Storage Management:** Practiced Splunk CLI index administration and retention tuning on the Debian host (`/opt/splunk/bin/splunk`) to manage disk usage and maintain clean test baselines between attack simulations.
