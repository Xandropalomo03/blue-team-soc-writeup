---
description: Incident response plans, a business continuity plan and two disaster recovery plans, chosen on the basis of a CyFun assessment.
---

# Incident response and continuity

Detection is only half the work. When an alert turns out to be an incident, everyone needs to know what to do and who does it. For that we wrote four kinds of documents.

| Document | Scenario | Why chosen |
|---|---|---|
| Incident response plan 1 | Phishing with possible account takeover | Weak points from the CyFun BASIC assessment: awareness, log follow-up, incident management and communication |
| Incident response plan 2 | Ransomware or malware | Log follow-up, incident management, communication, backups and recovery |
| Business continuity plan | Any serious disruption | Keeping the critical processes running, whatever the cause |
| Disaster recovery plans | Power outage and ransomware | Step-by-step recovery for the two most impactful scenarios |

Each plan starts from a template: document history, link to the assessment, scenario, severity levels, step plan, roles, logs to check, communication, recovery and lessons learned.

## Plan 1: phishing with possible account takeover

**Severity levels**

| Level | When |
|---|---|
| Medium | The user clicked the link, but there are no suspicious sign-ins yet |
| High | The user entered credentials or there are suspicious sign-ins |
| Critical | Several accounts are affected or data may have leaked |

**Steps in short**

1. The user reports the mail right away. IT keeps the mail as evidence (sender, subject, link, time).
2. IT checks whether the link was clicked or credentials were entered.
3. If misuse is suspected: temporarily block the account, reset the password and check the MFA settings.
4. Review the sign-in logs for unknown locations or devices, and the mailbox for suspicious forwarding and inbox rules.
5. Block the link, sender or domain, and warn other users if the mail was spread more widely.
6. Register the incident and hold a lessons learned session.

**Roles:** user, IT team, incident coordinator, privacy officer (if personal data may have leaked) and communications officer.

## Plan 2: ransomware or malware

| Level | When |
|---|---|
| High | One device is infected, no visible spread yet |
| Critical | Several systems, shared folders, servers or critical data are affected |

The key rules:

- **Isolate, do not shut down.** Disconnect the device from network and Wi-Fi, but do not power it off without consulting IT, so evidence is preserved.
- **Determine the scope.** Which systems, shares and accounts are affected? What was the source (phishing, USB, download, vulnerability)?
- **Stop the spread.** Block suspicious accounts and temporarily shield shared folders.
- **Recover cleanly.** Clean or fully reinstall, and only then restore data.

## Business continuity plan

The BCP describes how the critical processes keep running during a serious disruption. The core:

- **Critical processes with an RTO and RPO.** Per process: how long it may be down at most and how much data loss is acceptable. The recovery order follows from that.
- **Critical assets and dependencies.** Which systems, who manages them, what happens when they fail, and which external partners are needed.
- **Roles.** BCP coordinator, IT disaster recovery lead, security lead, communications officer, partner liaison and privacy officer. The organisation fills in the job titles itself.
- **Activation and escalation.** For example: a critical system unavailable for more than two hours, or a security incident with direct operational impact. The crisis team then meets within half an hour, with escalation times per severity level.
- **Measures and fallbacks per scenario**, from power outages and network failures to a cyberattack or the loss of an external connection.
- **Communication.** Internally with a fixed update frequency. Externally to customers, partners and the competent authorities: the data protection authority (within 72 hours for a data breach), the national cybersecurity centre for significant incidents, and the police when it is a criminal matter.
- **Backup and recovery**, and testing and maintaining the plan itself.

## Disaster recovery plan: power outage

This plan distinguishes between sites with and without backup power: without a UPS everything goes down at once, with a UPS you get a short bridge, and with a UPS and a generator the critical systems keep running. The steps: detection (through monitoring and agents dropping out), verifying the cause, checking the UPS autonomy, starting backup power, shutting down non-critical systems and restarting in a controlled way once power is back.

## Disaster recovery plan: ransomware

This plan is phased in time:

```mermaid
flowchart LR
    A[0-2 h<br/>Detection and isolation] --> B[2-8 h<br/>Forensic investigation]
    B --> C[Communication and reporting duties]
    C --> D[8-48 h<br/>Eradication and recovery]
    D --> E[Lessons learned]
```

- **Ransom is never paid.** Recovery always comes from backups.
- **Do not restart.** That can destroy evidence.
- **Forensics first:** the attack vector, the variant (and whether a public decryptor exists), the integrity of the backups, forensic copies before recovery.
- **Clean reinstall**, reset all passwords and API keys, check MFA, close the hole the attack came through.
- **Phased restart** with functional tests, only after an explicit "clean" declaration.
- **Lessons learned** within a few working days.

## The common thread: testing backups

The BCP and the ransomware recovery plan had the same improvement point: backups were made daily, but there was no formal, documented restore test. A backup you have never restored is a hope, not a plan. Our recommendation was at least one documented restore test per quarter.
