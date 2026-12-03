# Cyber-Fundamental

Learning about cyber security fundamentals and related projects, with a focus on SOC (Security Operations Center) analysis: network attacks, phishing, Windows logging, SIEM, Active Directory, Microsoft 365 and cloud security.

> Note: These notes are my own summaries from hands-on labs, CTFs, online courses, and official documentation.

## Contents

| Topic | What it covers |
| --- | --- |
| [Important keys terms in Cyber](Important%20keys%20terms%20in%20Cyber) | Glossary of core cyber security terms |
| [Layer 2 Attacks](Layer2-Attacks/) | ARP scanning, ARP denial of service and ARP spoofing |
| [Layer 3 Attacks](layer3-attack/) | TCP handshake, IP spoofing, TTL attacks, TCP resets and hijacking, ICMP tunnelling |
| [Application Layer Attacks](Application-layer-Attack/) | DNS, HTTP/HTTPS enumeration, strange HTTP headers, SSL renegotiation, UDP/Telnet, XSS and code injection detection |
| [Phishing Notes](Phishing-Notes/) | Email threats, SPF/DKIM, phishing analysis tools and phishing prevention |
| [SOC Operations](SOC-Operations/) | Windows event logs, Sysmon, Event Tracing, the Elastic Stack and KQL, plus SOC labs |
| [Active Directory for SOC](Active%20Directory%20for%20SOC/README.md) | Monitoring AD and detecting initial access, credential attacks, lateral movement and post-exploitation |
| [Microsoft 365 for SOC](Microsoft%20365%20For%20SOC/README.md) | M365 monitoring basics, Entra ID, Exchange Online, SharePoint Online and Intune |
| [Cloud Security for SOC](Cloud%20Security%20for%20SOC/README.md) | Cloud security pitfalls and AWS monitoring: logging, logins, services and workloads, plus cloud theory notes |

## Network Attacks

### Layer 2
- [ARP Scanning and Denial of Service](Layer2-Attacks/Arp-Scanning-and-Denial-of-service.md)
- [ARP Spoofing](Layer2-Attacks/Arp-Spoofing.md)

### Layer 3
- [TCP Handshake](layer3-attack/TCP-HANDSHAKE.md)
- [IP Source and Destination Spoofing](layer3-attack/Ip-source-and-destination-spoofing-attack.md)
- [IP TTL Attacks](layer3-attack/IP%28TTL-Attacks%29.md)
- [TCP Connection Resets and Hijacking](layer3-attack/TCP%20Connection%20Resets%20%26%20Hijacking.md)
- [ICMP Tunnelling](layer3-attack/ICMP-TUNNELING.md)

### Application Layer
- [Peculiar DNS Attack](Application-layer-Attack/Peculiar-DNS-Attack.md)
- [HTTP/HTTPS Enumeration](Application-layer-Attack/HTTP-HTTPS-Enumeration.md)
- [Strange HTTP Header](Application-layer-Attack/Strange-Http-Header.md)
- [SSL Renegotiation Attacks](Application-layer-Attack/SSL-Renegotiation-Attacks.md)
- [Strange UDP Telnet Connection](Application-layer-Attack/Strange%20UDP%20Telnet%20Connection.md)
- [XSS and Code Injection Detection](Application-layer-Attack/XSS-and-CodeInjection-Detecttion.md)

## Phishing

- [Phishing Analysis Fundamentals](Phishing-Notes/Room%20Icon%20Phishing%20Analysis%20Fundamentals)
- [Phishing in Action](Phishing-Notes/Phishing%20in%20action)
- [Phishing Analysing Tools](Phishing-Notes/Phishing%20Analyzing%20Tools.md)
- [Phishing Prevention](Phishing-Notes/Phishing%20Prevention.md)

## SOC Operations

### Windows Event Logs
- [Windows Event Logs](SOC-Operations/Windows-Events-Logs/Windows-Event-Logs.md)
- [Sysmon Logs (Find Anomalies)](SOC-Operations/Windows-Events-Logs/Sysmon-Logs%28Find%20anamolies%29.md)
- [Event Tracer](SOC-Operations/Windows-Events-Logs/Event-Tracer.md)

### Elastic Stack
- [Elastic Stack Architecture](SOC-Operations/Elastic-Stack/Elastic-Stack-Architecture.md)
- [KQL Guide](SOC-Operations/Elastic-Stack/KQL-Guide.md)
- [Windows Defense ECS](SOC-Operations/Elastic-Stack/Windows-Defense-ECS.md)

### Labs
- [Phishing Email Investigation](SOC-Operations/LABS/Phishing-email-investigation.md)
- [Windows Logging SOC (Feb 2026)](SOC-Operations/LABS/Windows-Logging-SOC-FEB2026.md)

## SOC Modules (TryHackMe)

Each module has its own README with the study order and links to every note.

| Module | Rooms |
| --- | --- |
| [Active Directory for SOC](Active%20Directory%20for%20SOC/README.md) | Monitoring Active Directory · Detecting AD Initial Access · Detecting AD Credential Attacks · Detecting AD Lateral Movement · Detecting AD Post-Exploitation |
| [Microsoft 365 for SOC](Microsoft%20365%20For%20SOC/README.md) | M365 Monitoring Basics · Entra ID Monitoring · Exchange Online Monitoring · SharePoint Online Monitoring · Microsoft Intune Monitoring |
| [Cloud Security for SOC](Cloud%20Security%20for%20SOC/README.md) | Cloud Security Pitfalls · AWS Security Logging · Monitoring AWS Logins · Monitoring AWS Services · Monitoring AWS Workloads |

The Cloud Security for SOC module also has a [Theory](Cloud%20Security%20for%20SOC/Theory/) folder for quick revision: cloud fundamentals, AWS core concepts, IAM, networking, logging, containers and serverless, the cloud attack lifecycle, and a one-page revision sheet.

## Hands-on Labs

Write-ups of the labs and investigations I've completed live in separate repositories:

| Repository | What it contains |
| --- | --- |
| [cyber-labs](https://github.com/abdulrehmanashfaq/cyber-labs) | SOC investigation and DFIR lab write-ups (Splunk, Wireshark/TShark, endpoint forensics, ransomware cases) |
| [endpoint-detection-lab](https://github.com/abdulrehmanashfaq/endpoint-detection-lab) | A home EDR/SIEM detection engineering lab built with Wazuh, Sysmon and local adversary emulation |

**Labs in cyber-labs:** [Benign](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Benign) · [Boogeyman 1](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Boogeyman%201) · [Boogeyman 2](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Boogeyman%202) · [Boogeyman 3](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Boogeyman%203) · [Conti](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Conti) · [Extracted](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Extracted) · [Fixit](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Fixit) · [Investigate with Splunk](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Investigate%20with%20Splunk) · [Invite Only](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Invite%20Only) · [ItsyBitsy](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/ItsyBitsy) · [meerkat-lab](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/meerkat-lab) · [New Hire Old Artifacts](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/New%20Hire%20Old%20Artifacts) · [Portol Drop](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Portol%20Drop) · [PS Eclipse](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/PS%20Eclipse) · [REvil Corp](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/REvil%20Corp) · [Shadow Tracer](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Shadow%20Tracer) · [SigHunt](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/SigHunt) · [Slingshot](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Slingshot) · [Splunk:Setting Up SOC LAB](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Splunk%3ASetting%20Up%20SOC%20LAB) · [Tempest](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/Tempest) · [The Crown Jewel](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/The%20Crown%20Jewel) · [The Silent Transfer](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/The%20Silent%20Transfer) · [TShark Challenge I: Teamwork](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/TShark%20Challenge%20I%3A%20Teamwork) · [TShark Challenge II: Directory](https://github.com/abdulrehmanashfaq/cyber-labs/tree/main/TShark%20Challenge%20II%3A%20Directory)

## Suggested Study Order

1. Key terms, then network attacks (Layer 2 → Layer 3 → Application layer)
2. Phishing notes
3. SOC Operations: Windows logs, Sysmon, Elastic Stack and the labs
4. Active Directory for SOC
5. Microsoft 365 for SOC
6. Cloud Security for SOC
