# Microsoft Sentinel Home Lab

A small lab I built to practice SOC work with Microsoft Sentinel. This is a lab project, not production work.

## What I set up
- Azure resource group with a Log Analytics workspace and Microsoft Sentinel
- A Windows machine connected with Azure Arc
- Windows Security Events via AMA, using a data collection rule (Minimal event set)
- KQL queries for failed logons, brute force, account changes, new processes and log clearing, mapped to MITRE ATT&CK (see [soc-detections.kql](queries/soc-detections.kql))

## 1. Azure resources
<img src="images/01-azure-resources.png" width="800" alt="Azure resources">

## 2. Data connector
Windows Security Events via AMA is connected through the rule `dcr-soc-windows-security`.

<img src="images/02-data-connector.png" width="800" alt="Data connector">

## 3. Data collection rule
The rule collects Windows security logs from 1 connected machine.

<img src="images/03-data-collection-rule.png" width="800" alt="Data collection rule">

## 4. KQL: failed logons
The query found 60 failed logon events (Event ID 4625). I made these myself by typing wrong passwords on my own lab machine.

<img src="images/04-kql-failed-logons.png" width="800" alt="KQL results">

## Tools
Microsoft Azure, Microsoft Sentinel, Log Analytics, Azure Arc, Data Collection Rules, KQL

## What I learned
- How logs go from a machine into Sentinel
- What a data collection rule does
- Why Event ID 4625 matters for spotting brute force
- How to write KQL for brute force and account changes

## Status
Only the Event ID 4625 queries are tested on my lab. The other queries are written from standard Windows event IDs and not tested yet.

## Next steps
- Create a scheduled analytics rule for repeated failed logons (MITRE T1110) and investigate the incident
- Build the same detection in a Wazuh lab

## Contact
Abu Bakar | New Delhi | [Email](abubakar.er.jmi@gmail.com) | [LinkedIn](https://www.linkedin.com/in/abubakar-soc-analyst) | [website](https://abubakar-soc.vercel.app/)
