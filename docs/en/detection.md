---
description: Custom detection rules in two layers, correlation, and chaining to case management and threat intelligence.
---

# Detection engineering

## The principle: two layers

Wazuh uses an XML rule system. We never touch the default rules, because an update overwrites them. Custom rules go into a separate file that is loaded last and that updates do not overwrite.

We built every use case in two layers:

Base rule
:   Recognises the single event, with a low level. One failed sign-in is not an incident.

Correlation rule
:   Only fires when a threshold or pattern is reached, for example a number of events within a time window, from the same source or at a suspicious time. This rule gets a high level and drives the follow-up.

That keeps the number of alerts manageable and makes a high level actually mean something.

For the network rules, every use case builds on one anchor: a level 0 Zeek base rule that recognises every Zeek connection entry but does not create an alert itself.

## Overview of the use cases

| # | Use case | Rules (base / correlation) | Level | Source |
|---|---|---|---|---|
| 1 | Brute force: 10 failed sign-ins in 120 s | 300010 / 300011 | 3 / 10 | Windows endpoint |
| 2 | User signs in outside the expected time window | 300020 / 300021 | 5 / 10 | Windows endpoint |
| 3 | Administrator signs in outside the expected time window | 300030 / 300031 | 7 / 12 | Windows endpoint |
| 4 | Traffic from office to SOC across the segmentation boundary | 500010 / 500011 | 9 / 14 | Zeek |
| 5 | Port scan from the office segment | 500020 / 500021 | 5 / 13 | Zeek |
| 6 | Remote desktop to the directory server outside office hours | 500030 / 500031 | 8 / 14 | Zeek |
| 7 | Automatic case on brute force | 300011 | 10 | Wazuh to Flowintel |
| 8 | Automatic IOC storage for high alerts | all from level 10 | 10+ | Wazuh to MISP |

Two more use cases were planned but not yet built: a confidential document uploaded to a public cloud service, and a credential dumping tool arriving as an ordinary installer.

## Brute force

Windows writes a Security event 4625 for every failed sign-in. Wazuh already recognises that with a default rule. Our base rule builds on it:

| Rule | What | Level |
|---|---|---|
| 300010 | Every failed Windows sign-in (event 4625) | 3 |
| 300011 | 10 matches of 300010 within 120 seconds | 10 |

We tested the rule with a series of wrong passwords on the lab workstation. After ten attempts, 300011 fired.

## Anomalous sign-in behaviour

The reference organisation had a group of users in another time zone. Their accounts followed a fixed naming convention. A successful sign-in from such an account at an hour when those people normally do not work is suspicious: it may be a stolen account.

| Rule | What | Level |
|---|---|---|
| 300020 | Successful sign-in by an account from that group | 5 |
| 300021 | The same sign-in, but outside the expected time window | 10 |
| 300030 | Successful sign-in by that group's admin account | 7 |
| 300031 | The same sign-in, but outside the expected time window | 12 |

The admin account deliberately gets a higher level: a misused admin account does more damage.

We applied the same idea to the network. Remote desktop to the directory server is normal administration, but in the evening and at night from the external side it is suspicious. The directory server manages all accounts and policies.

```xml
<group name="zeek,external_access,rdp,after_hours,">
  <rule id="500030" level="8">
    <if_sid>100900</if_sid>
    <dstip>DIRECTORY_SERVER_IP</dstip>
    <dstport>3389</dstport>
    <description>Zeek: RDP connection from $(srcip) to the directory server</description>
    <group>rdp,external_access,</group>
  </rule>

  <rule id="500031" level="14">
    <if_sid>500030</if_sid>
    <time>19:00-07:00</time>
    <description>ALERT: RDP to the directory server outside office hours from $(srcip)</description>
    <group>rdp,external_access,after_hours,critical,</group>
  </rule>
</group>
```

## Traffic across a segmentation boundary

Between office and SOC, the firewall only allows agent traffic and silently drops the rest. Zeek sees such a dropped attempt as a connection with state `S0`: SYN sent, no reply. So every attempt to cross the boundary is visible, even when it is stopped.

Why that matters: a workstation trying to reach the SOC segment is probably compromised and exploring the network, or an attacker is trying to get to the security infrastructure to cover their tracks. In MITRE ATT&CK this falls under lateral movement.

```xml
<group name="zeek,lateral_movement,network_segmentation,">
  <rule id="500010" level="9">
    <if_sid>100900</if_sid>
    <field name="connection_state">S0</field>
    <srcip>OFFICE_SUBNET</srcip>
    <dstip>SOC_SUBNET</dstip>
    <description>Zeek: blocked connection from office to SOC from $(srcip) to $(dstip):$(dstport)</description>
    <group>lateral_movement,segmentation_violation,</group>
  </rule>

  <rule id="500011" level="14" frequency="5" timeframe="60">
    <if_matched_sid>500010</if_matched_sid>
    <same_source_ip/>
    <description>ALERT: lateral movement, $(srcip) tried to reach the SOC segment 5+ times</description>
    <group>lateral_movement,segmentation_violation,critical,</group>
  </rule>
</group>
```

The addresses are replaced by placeholders here. `same_source_ip` makes sure the five attempts have to come from the same host. The test scenario was a series of connection attempts from the workstation to different ports in the SOC segment.

## Port scan

A port scan is usually the reconnaissance phase before an attack. Same `S0` state, but now by volume:

| Rule | What | Level |
|---|---|---|
| 500020 | Every blocked connection from the office segment | 5 |
| 500021 | 10 matches of 500020 within 120 seconds | 13 |

## Chaining: from alert to case and threat intel

An alert on its own is not enough. Someone has to follow it up. So we linked detection to the next steps:

```mermaid
flowchart LR
    A[Alert in Wazuh] -->|rule 300011| B[Integration script]
    B --> C[Case in Flowintel]
    B -->|level 10 or higher| D[Event in MISP]
    A -->|level 10 or higher or Zeek correlation| E[Webhook to automation platform]
    C --> F[Analyst investigates]
    F -->|relevant IOC| D
```

**Flowintel.** A custom Python integration script reads the JSON alert and creates a case through the Flowintel API. The script is deliberately tied to correlation rule 300011 and not to the base rule, otherwise every single failed sign-in would become a case.

**MISP.** The same script sends alerts from level 10 directly to the MISP API, with a tag per rule type (for example brute force, port scan or firewall block). During testing the script created a new event on every repeat. So we added deduplication: if an event with the same name already exists, the new data is added to it. If not, a new event is created. An analyst can also send a case from Flowintel to MISP manually.

**Webhook.** Wazuh sends alerts from level 10 and the three Zeek correlation rules to a webhook of an automation platform. The trigger worked. The notifications to a chat channel never arrived, and without detailed error logs we could not establish why. Most likely the requests did not reach the external service from the lab network.

### Known limitations

- No retry: if Flowintel is offline, the case is lost.
- API keys were stored in the script. In production they belong in a secrets manager, with an IP restriction on the key and TLS validation switched on.
- The level 10 threshold for MISP was a workable choice for the demo. Not every level 10 alert is useful threat intelligence. In production you would filter on specific rules or on real IOCs.
- Only the brute force rule created a case automatically. The other use cases can be connected the same way.

## Planned: automated response

What we still wanted to add:

- active response: automatically block a source IP after a brute force alert;
- automatically isolate an endpoint when credential dumping is detected;
- notifications through an internal channel for critical alerts, as an alternative to the external webhook;
- playbooks per main use case.
