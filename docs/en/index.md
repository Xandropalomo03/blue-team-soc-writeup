---
description: Anonymised writeup of a blue team SOC in a lab environment, with architecture, detection and incident response.
---

<div class="wu-mesh" aria-hidden="true"></div>

# Blue team SOC writeup

This site describes a Security Operations Center (SOC) that we built with a team of five in an isolated lab environment. The SOC was designed around the threat picture of a reference organisation and the CyFun framework at BASIC level. The name and sector of that reference organisation, the address plans and all personal names have been left out.

## In short

- **Team:** five people. We worked out the parts together. I write in the first person about what I learned and in the plural about what the team built.
- **Setup:** a network split into segments by a firewall, with a SIEM, network monitoring, a directory, case management and threat intelligence.
- **Detection:** custom rules in two layers (base rule and correlation rule) for brute force, anomalous sign-in behaviour and traffic that crosses a segmentation boundary.
- **Follow-up:** automatic cases and IOC storage from alerts, a webhook for automation, and incident response, continuity and recovery plans.

## What the SOC could do

| Domain | What the SOC offered |
|---|---|
| SIEM and detection | Wazuh all-in-one with custom use cases |
| Network monitoring | Zeek on the firewall, with network events in the SIEM |
| Identity | Active Directory with least privilege and groups |
| Case management | Flowintel, with automatic cases from alerts |
| Threat intelligence | MISP, with IOC storage and deduplication |
| Automation | Webhook trigger to an automation platform |
| Hardening | The SIEM server hardened according to the CIS Benchmarks |
| Continuity | Incident response plans, a BCP and two DRPs |

## Reading guide

| Page | What you will find |
|---|---|
| [Architecture](architecture.md) | Segments, roles and the hardening of the SIEM server |
| [Technology stack](stack.md) | Each component and its role |
| [Log flow and ingestion](log-pipeline.md) | How endpoint, network and firewall logs reach the SIEM |
| [Detection engineering](detection.md) | Custom rules, correlation and chaining to cases and threat intel |
| [Dashboarding](dashboards.md) | What analysts see on screen |
| [Incident response and continuity](incident-response.md) | IR plans, BCP and DRP |
| [What I learned](lessons.md) | My own reflection |

## More of my work

This SOC is one of the projects in my portfolio, alongside my other work in networking, security and automation.

<div class="wu-terug" markdown>

[To the SOC project in my portfolio](https://portfolio.xandropalomo03.workers.dev/en/projects/soc-wazuh-zeek){ .md-button .md-button--primary } [All projects](https://portfolio.xandropalomo03.workers.dev/en/projects){ .md-button }

</div>
