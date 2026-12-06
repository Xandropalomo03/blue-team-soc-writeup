---
description: The architecture of the SOC, a network split into segments by a firewall, with the roles and the hardening of the SIEM server.
---

# Architecture

## A segmented network behind a firewall

The environment had two internal segments and an external side, separated by a single firewall:

SOC segment
:   The SIEM server, the VM for case management and threat intelligence, and the analysts' management console.

Office segment
:   The directory server and a workstation. This is where the simulated user traffic lives, and where an attacker would get in first.

External (WAN)
:   The outside connection, which is also where the attack simulations came from.

```mermaid
flowchart TB
    WAN[External / WAN] --- FW[Firewall with network monitoring]
    FW --- SOC[SOC segment]
    FW --- OFF[Office segment]
    SOC --- SIEM[SIEM server]
    SOC --- CM[Case management and threat intel]
    SOC --- CON[Analyst console]
    OFF --- DIR[Directory server]
    OFF --- WS[Workstation with agent]
```

Between the office segment and the SOC segment, the firewall only allowed agent traffic to the SIEM. All other traffic from office to SOC was silently dropped. That rule is exactly what made one of our detection use cases possible: any attempt to cross the boundary anyway is suspicious (see [Detection engineering](detection.md#traffic-across-a-segmentation-boundary)).

For one use case we deliberately set up a port forward from the external side to the remote desktop port of the directory server. That let us test how the SOC notices external admin access outside office hours. In a real environment you would not open that port.

## The SIEM: one node, three components

The SIEM ran as a single-node all-in-one installation on a Linux server:

| Component | Function |
|---|---|
| Manager | Receives logs, applies decoders and rules and creates alerts |
| Indexer | Stores alerts and makes them searchable |
| Dashboard | Web interface for visualisation, search and management |

That is enough for a lab. In production you would cluster the indexer and separate the components.

## Roles

In a real SOC, tasks are split across functions. In the lab we divided those roles among the team members:

| Role | Task |
|---|---|
| SOC manager | Overview, strategy and reporting |
| Tier 1 analyst | First-line monitoring, alert triage and escalation |
| Tier 2 analyst | Deeper analysis, forensics and threat hunting |
| Tier 3 / engineer | Detection rules, automation and architecture |
| Threat intel analyst | MISP management, IOC analysis and threat feeds |
| Asset manager | CMDB, inventory and asset classification |

## Securing the SIEM server itself

A SOC that is itself vulnerable is a target. So we hardened the SIEM server according to the CIS Benchmarks, with OpenSCAP as the audit and remediation tool:

1. **Baseline** scan with a CIS server profile.
2. **Remediation** with automatic and manual scripts.
3. **Follow-up** scan to measure the effect.

| Scan | Compliance | High-severity fails | Medium-severity fails |
|---|---|---|---|
| Before hardening | 76% | 4 | 68 |
| After hardening | 90% | 0 | 42 |

The main measures:

- **Bootloader and integrity:** a bootloader password and AIDE for file integrity monitoring;
- **Access:** a login warning banner, temporary lockout after failed attempts, stricter password quality and lifetime, and locking of inactive accounts;
- **User environment:** a strict umask, a timeout for idle sessions and restricted permissions on init files;
- **Logging:** persistent and compressed logs, and system logs sent to the SIEM itself so local traces cannot quietly disappear;
- **Network and services:** blocking invalid address ranges and disabling unused services;
- **Task scheduling:** only explicitly allowed users can create scheduled tasks, with strict permissions on the cron files.

The remaining fails were mainly network and SSH settings that would have broken the connections in the lab. We left those open on purpose. For production I would put the hardening in an Ansible playbook, so every new server is delivered secure from the start.
