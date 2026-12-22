# 🛡️ Mini-SOC-Lab

A virtualized Security Operations Center (SOC) home lab built to simulate real-world cyberattacks, collect endpoint and network telemetry, trigger custom **MITRE ATT&CK** detections, and manage incident response end-to-end.

---

## 🏗️ Architecture

<img width="1344" height="756" alt="architecture" src="https://github.com/user-attachments/assets/338afea0-4231-4cea-b36b-989e0389c73e" />

---

## 🧰 Tech Stack

| Category | Tools / Technologies |
| :--- | :--- |
| **Virtualization** | VMware Workstation |
| **SIEM / XDR** | Splunk, Wazuh |
| **Endpoint Telemetry** | Windows Server 2019 (Active Directory), Sysmon |
| **Network Analysis** | Zeek |
| **Incident Response** | TheHive (Cases & Playbooks) |
| **Red Team / Attack** | Kali Linux |

---

## 🎯 Custom Detection Rules (MITRE ATT&CK)

| # | Rule Name | Tool | MITRE ATT&CK Technique | Description |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Network Reconnaissance - Port Scan Detected | Splunk / Zeek | `T1046` | Network Service Discovery (Nmap scans) |
| 2 | Obfuscated or Base64-Encoded PowerShell Execution | Splunk / Sysmon | `T1059.001` | PowerShell execution with `-enc` / obfuscated commands |
| 3 | Defense Evasion - Windows Event Log Clearing | Splunk / Windows | `T1070.001` | Clearing Windows Event Logs |
| 4 | C2 / Phishing - Suspicious Outbound Connection Post-Execution | Splunk / Sysmon | `T1071.001` | Suspicious outbound network connection post-execution |
| 5 | Active Directory & System Enumeration | Splunk / Sysmon | `T1087` / `T1033` | Execution of `whoami`, `net`, `nltest`, `systeminfo` |
| 6 | Privilege Escalation - Account Added to Privileged Group | Splunk / Sysmon | `T1098` | Account added to a privileged group (`Administrateurs` on French-localized Windows) |
| 7 | Windows Authentication Brute-Force (SMB / RDP) | Splunk / Windows | `T1110` | Multiple failed logon attempts (Event ID `4625`) |
| 8 | Persistence - Local/AD User Account Creation | Splunk / Sysmon | `T1136.001` | Creation of a new local/domain account (`net user /add`) |
| 9 | Persistence - Run/RunOnce Registry Key Modification | Splunk / Sysmon | `T1547.001` | Registry Run key modification (`HKCU\...\Run`) |
| 10 | Kerberoasting - Suspicious RC4 TGS Request | Splunk / Windows | `T1558.003` | Event ID `4769` with `Ticket_Encryption_Type=0x17` |
| 11 | Impair Defenses - Windows Defender Disabled | Splunk / Sysmon | `T1562.001` | Execution containing `DisableRealtimeMonitoring` |
| 12 | Phishing - Execution After Office/Browser Attachment | Splunk / Sysmon | `T1566` | Suspicious child process spawned by Office/Browser |

---

## 📸 Screenshots

### 1. Core Services Status (Ubuntu_CoreSOC)
<img width="945" height="239" alt="image" src="https://github.com/user-attachments/assets/9bcddd1d-8f80-41ad-99fd-01f9c45b3493" />

### 2. Multi-Source Log Ingestion in Splunk (143,178 events)
<img width="1664" height="607" alt="image" src="https://github.com/user-attachments/assets/ff2a708e-f456-418a-b872-0c6dca41a224" />

### 3. Attack Simulation: Kerberoasting (Kali Linux)
<img width="1151" height="864" alt="image" src="https://github.com/user-attachments/assets/63f2b919-9262-4346-9840-2b38d6f2c54b" />

### 4. Attack Simulation: SMB Brute-Force (Kali Linux)
Brute-force attack over SMB (port `445`) against the Active Directory domain controller `WIN-FTG39QH34P7` (`192.168.110.129`) using **NetExec (`nxc`)**, generating multiple authentication failures (`STATUS_LOGON_FAILURE` / Event ID `4625`) — **MITRE ATT&CK: `T1110`**.

<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/77521250-2524-4a3c-b4ff-0b1451bdd43b" />

### 5. Custom Detection Rules Mapped to MITRE ATT&CK (Splunk)
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/cd37d403-b1ff-4f00-8279-a6c11bdefc3a" />

### 6. Incident Management, MITRE Tags & Remediation (TheHive)
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/99f936d0-4055-4751-a7f1-6dbf0e6acabd" />



---

## 💡 Challenges & Key Takeaways

* **Resource optimization:** Running 4 VMs simultaneously (`ubuntu_coresoc`, `ubuntu_theHive`, `DC-WindowsServer`, `Kali Linux`) on an **8 GB RAM** host required careful memory tuning and service prioritization.
* **End-to-end SOC workflow:** Moving beyond standalone tools to connect log ingestion, detection engineering, and structured incident triage.

---

## 👩‍💻 Author

**Hiba Ait Azzi** — Master's Student (M2) in Cyber Defense & Information Security (INSA Hauts-de-France)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/hiba-ait-azzi-09b298244)
