---
description: The SOC's technology stack and the role of each component.
---

# Technology stack

All components are open source or free to use in a lab.

| Component | Technology | Role |
|---|---|---|
| SIEM / XDR | Wazuh 4.7 | Log aggregation, detection, alerting and dashboard |
| Network monitoring | Zeek NSM | Passive analysis of traffic in the office segment |
| Firewall | pfSense | Segmentation, NAT, port forwarding and syslog |
| Identity | Windows Server Active Directory | Central management of users and groups |
| Endpoint | Windows 11 | Workstation with the Wazuh agent |
| Case management | Flowintel | Automatic cases from Wazuh alerts |
| Threat intelligence | MISP | Storing and correlating IOCs, linked to Flowintel and Wazuh |
| Asset management | Datagerry | Open-source CMDB for the inventory |
| Hardening | OpenSCAP | CIS audit and remediation of the SIEM server |
| Server platform | AlmaLinux | Operating system of the SIEM server |
| Attack simulation | Kali Linux, PowerShell | Generating test events to validate the rules |

## Why these choices

**Wazuh** combines SIEM and endpoint detection in one open-source package, with an XML rule system that is easy to extend without touching the default rules.

**Zeek on the firewall** sees network traffic where the segments meet, without an extra sensor. It produces structured logs (connections, DNS, TLS, HTTP) that the SIEM can read as JSON.

**Flowintel and MISP** complement each other. Flowintel follows an incident as a case with tasks, MISP stores the threat information (IPs, domains, hashes) so you can reuse it later.

## Case management compared

For case management we compared Flowintel with two alternatives and presented our choice:

| | Flowintel | Spreadsheet-based alternative | Full DFIR platform |
|---|---|---|---|
| Strong at | Cases and tasks, collaboration, API, MISP integration, templates and playbooks | Visual and easy to install | Full incident investigation, evidence management, modular |
| Weaker at | Limited support (open source), integrations often need custom scripts | Dated interface, spreadsheets as database, little API | More complex interface and heavier to set up |

Flowintel won for our lab because it was quick to set up, well documented and has an API we could use to create cases from Wazuh.

## Asset management

With Datagerry we kept a CMDB of the assets in the environment. That way an analyst handling an alert can quickly see which device it concerns, who owns it and how critical it is.
