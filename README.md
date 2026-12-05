# SOC Level 1 Home Lab — Cybersecurity Portfolio

Nine completed defensive cybersecurity laboratory and passive intelligence projects. This public documentation edition summarises practical work in Wazuh, Windows security, network analysis and threat intelligence.

## Project catalogue

| Project | Focus |
|---|---|
| [01 — Wazuh SIEM Deployment](01-Wazuh-Installation/README.md) | Deployed Wazuh 4.14.10 on Ubuntu 24.04 in VirtualBox and integrated a Windows 11 endpoint |
| [02 — Windows Failed Login Investigation](02-Failed-Login-Investigation/README.md) | Enabled failure auditing and generated authorised local authentication failures |
| [03 — Brute-Force Detection](03-Brute-Force-Detection/README.md) | Compared controlled authentication failure tests against Wazuh correlation rule 60204 |
| [04 — File Integrity Monitoring](04-File-Integrity-Monitoring/README.md) | Configured real-time monitoring of a dedicated Windows lab directory |
| [05 — Suspicious Process and PowerShell Detection](05-Suspicious-Process-Detection/README.md) | Enabled process creation auditing and PowerShell script block logging; collected events 4688 and 4104 in Wazuh |
| [06 — Malware Detection Using EICAR](06-Malware-Detection-EICAR/README.md) | Integrated Microsoft Defender Operational telemetry with Wazuh and used the standard EICAR antivirus test file. |
| [07 — Phishing Email Investigation](07-Phishing-Email-Investigation/README.md) | Analysed a synthetic email using header inspection, CyberChef and public reputation services |
| [08 — Network Traffic Analysis Using Wireshark](08-Network-Traffic-Analysis/README.md) | Captured controlled ICMP, TCP, HTTP and TLS 1.3 traffic on a host-only network |
| [09 — Threat Intelligence and IOC Investigation](09-Threat-Intelligence-Investigation/README.md) | Used MalwareBazaar, VirusTotal and AlienVault OTX for passive hash reputation, archive relationships and third-party sandbox interpretation. |

## Technical environment

Windows 11, Ubuntu 24.04, VirtualBox, Wazuh, Microsoft Defender, PowerShell, Wireshark, CyberChef, VirusTotal, MalwareBazaar and AlienVault OTX.

## Investigation approach

Triage, scoped evidence collection, technical analysis, contextual correlation, assessment, response recommendations and documentation.

## Privacy and ethics

Active testing was restricted to authorised laboratory systems. Public intelligence was examined passively. Original screenshots and Git history are excluded from this edition to minimise disclosure. No production incident or generalised detection effectiveness is claimed.

## References

[Wazuh](https://documentation.wazuh.com/) · [MITRE ATT&CK](https://attack.mitre.org/) · [Wireshark](https://www.wireshark.org/docs/)
