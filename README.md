# SOC Lab

Hands-on blue team lab I'm building while studying Computer Science and Cyber Security at Queensland University of Technology. I use it to practise detection, investigation and incident response.

## Lab environment
| Machine | Purpose |
|---|---|
| Windows 11 (ARM) | Endpoint: Sysmon, Defender, PowerShell, Windows event logs |
| Ubuntu Server 26.04 | Linux host: Bash, log analysis, Zeek, Suricata |
| Wazuh (Docker) | Local SIEM |
| Microsoft Sentinel (Azure) | Cloud SIEM and KQL detections |

Host: MacBook Air M2 (24 GB) running VMware Fusion.

## What's in this repo
- `lab-setup/`: How each machine was built and configured
- `detections/`: Detection rules in KQL, SPL and Sigma, mapped to MITRE ATT&CK
- `scripts/`: Python and PowerShell tools for triage and automation
- `incident-reports/`: Write-ups of simulated attacks I've investigated
- `notes/`: Learning notes (TryHackMe, certifications)

## Skills
KQL · SPL · Python · PowerShell · Bash · Sysmon · Wireshark · MITRE ATT&CK

## Progress
- [x] VMware Fusion, Windows 11 and Ubuntu Server VMs
- [ ] Sysmon + Wazuh
- [ ] Microsoft Sentinel and KQL detections
- [ ] Active Directory lab and Atomic Red Team testing