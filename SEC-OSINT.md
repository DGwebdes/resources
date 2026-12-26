# Security

---

## Privacy, OpSec & Endpoint Hygiene
- [Tails](https://tails.net/index.en.html) — Amnesic live OS for privacy-preserving sessions.
- [KeePassXC](https://keepassxc.org/) — Local, cross-platform password and secret manager.
- [GrapheneOS](https://grapheneos.org/) — Hardened Android-based mobile OS.
- [Sysinternals](https://learn.microsoft.com/en-us/sysinternals/) — Windows diagnostics, internals, and troubleshooting utilities.

## Recon, Fingerprinting & Scanning
- [WhatWeb](https://whatweb.net/) — Web stack and CMS fingerprinting.
- [BuiltWith](https://builtwith.com/) — Commercial web technology profiling.
- [Wappalyzer](https://www.wappalyzer.com/) — Browser/web profiler for frameworks and SaaS markers.
- [ZMap Project](https://zmap.io/) — High-speed Internet-scale network scanner.

## Offensive Security (Red Team)
### Web & Application Exploitation
- [sqlmap](https://github.com/sqlmapproject/sqlmap) — Automated SQL injection detection and exploitation.
- [Shannon (Lite)](https://github.com/KeygraphHQ/shannon) — Automated / AI-assisted security testing repository.
- [OmniProx](https://github.com/ZephrFish/OmniProx) — Proxying / traffic-routing utility.

### Identity & Cloud Spraying
- [MSOLSpray](https://github.com/dafthack/MSOLSpray) — Password spraying against Microsoft Online / Azure AD.
- [EntraSpray](https://github.com/dunderhay/entraspray) — Microsoft Entra ID spraying and enumeration.
- [TeamFiltration](https://github.com/Flangvik/TeamFiltration) — Microsoft 365 / Entra spraying, recon, and exfiltration tooling.

### Active Directory & Lateral Movement
- [Impacket](https://salsa.debian.org/python-team/packages/impacket) — Python protocol classes (SMB, MSRPC, Kerberos).
- [BloodHound Legacy](https://github.com/SpecterOps/BloodHound-Legacy) — Active Directory attack-path graph analysis (legacy branch).

### Host Enumeration & Privilege Escalation
- [Seatbelt](https://github.com/GhostPack/Seatbelt) — Windows host posture and artifact collection.
- [JAWS](https://github.com/411Hall/JAWS) — Windows privilege escalation enumeration scripts.

### Wireless, Hardware & Autonomous Devices
- [Pwnagotchi](https://github.com/evilsocket/pwnagotchi) — Reinforcement-learning Wi-Fi handshake capture companion.
- [Bjorn](https://github.com/infinition/Bjorn) — Autonomous scanning / offensive hardware project.

### Niche / Verify Before Use
- [PANIX](https://github.com/Aegrah/PANIX) — Specialized repository; verify maintenance and scope.
- [Deep Eye](https://github.com/zakirkun/deep-eye) — Specialized scanning/analysis tool; verify target fit.

## Defensive Security (Blue Team)
### Detection, SIEM & Host/Network Telemetry
- [Wazuh](https://wazuh.com/) — Open-source XDR/SIEM and host security platform.
- [OSSEC](https://www.ossec.net/) — Host-based intrusion detection system (HIDS).
- [Security Onion](https://securityonionsolutions.com/) — Threat hunting, NSM, and log management platform.
- [OSV Scanner](https://github.com/google/osv-scanner) — Dependency and lockfile vulnerability scanner.

### Threat Emulation & Practice Labs
- [Splunk Attack Range v4](https://www.splunk.com/en_us/blog/security/splunk-attack-range-v4-threat-detection-emulation.html) — Detection engineering and adversary emulation lab.
- [Splunk BOTS (Boss of the SOC)](https://bots.splunk.com/login?redirect=/) — Blue-team investigation datasets and challenges.
- [CyberDefenders](https://cyberdefenders.org/) — DFIR and SOC hands-on labs.
- [PWN.College](https://pwn.college/) — Systems and exploitation education platform (cross-listed with training).

## OSINT & Threat Intelligence
- [OSINT Framework](https://github.com/lockfale/OSINT-Framework) — Directory of open-source intelligence sources.
- [TCM OSINT Resources](https://github.com/TCM-Course-Resources/Open-Source-Intellingence-Resources) — Curated OSINT references and guides.
- [Shodan Cheat Sheet](https://github.com/DAEMON-404/Shodan_Cheet-Sheet) — Query syntax and search filters for exposed assets.
- [SpiderFoot](https://spiderrfoot.com/) — Automated OSINT collection (check URL spelling before saving).
- [Maltego](https://www.maltego.com/) — Link analysis and graph investigation platform.
- [Hunter](https://hunter.io/) — Email discovery and domain attribution.
- [DeHashed](https://dehashed.com/) — Breach/credential exposure lookup service.
- [GhostTrack](https://github.com/HunxByts/GhostTrack) — Tracking/OSINT utility repository.

## Payloads, Wordlists & Field Manuals
- [SecLists](https://github.com/danielmiessler/SecLists) — Wordlists, fuzzing payloads, and discovery sets.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) — Exploitation payloads and bypass notes.
- [InternalAllTheThings](https://github.com/swisskyrepo/InternalAllTheThings) — Internal network and AD attack notes.
- [Pentest Book](https://github.com/six2dez/pentest-book) — Practical pentest checklists and commands.
- [Pentest Wiki](https://github.com/nixawk/pentest-wiki) — Collected offensive reference notes.
- [OWASP Cheatsheet](https://cheatsheetseries.owasp.org/index.html) — Defensive coding and AppSec controls.
- [Reconmap](https://github.com/reconmap/reconmap) — Engagement tracking and reporting platform.

## Frameworks, Standards & Zero Trust
- [MitreATT&CK](https://attack.mitre.org/) — Adversary tactics, techniques, and procedures matrix.
- [OWASP WSTG](https://owasp.org/projects/web-security-testing-guide) — Web application security testing methodology.
- [ISSAF](https://seminar.vercel.app/ch2/issaf.html) — Information systems security assessment framework.
- [Spiffe](https://spiffe.io/) — Cryptographic workload identity standard for Zero Trust architectures.

## Write-ups & Incident Analysis
- [Tesla XSS Bug Bounty Write-up](https://www.securityweek.com/tesla-awards-researcher-10000-after-finding-xss-vulnerability/) — Application-layer XSS impact example.
- [Cloudflare July 2019 Outage — Regex Backtracking](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/#appendix-about-regular-expression-backtracking) — ReDoS / CPU exhaustion case study.
