---
description: My own reflection on the blue team SOC project.
---

# What I learned

## Detection is a chain

A rule is only as good as the weakest link. A correlation rule does nothing if the logs do not arrive, if the decoder does not recognise the field, or if nobody follows up the alert. I learned to test the chain from the back to the front: first make sure the logs come in and are parsed, then let the default rules fire, and only then write custom rules.

## Two layers keep alerts meaningful

The split between a low-level base rule and a high-level correlation rule was the most important lesson in detection engineering. The same principle came back in case management: the automatic case is tied to the correlation rule, not to every single event. Otherwise an analyst drowns in noise.

## Segmentation makes detection easier

Because the firewall drops almost everything between office and SOC, every attempt to cross that boundary is a strong signal with few false positives. A well-designed network is not just prevention, it also makes detection simpler.

## Look critically at your own rules

When I reread the rules, I noticed that the port scan correlation, unlike the lateral movement rule, does not require all blocked connections to come from the same source. A few hosts doing something blocked at the same time can trigger it together. A small addition fixes that, but it shows that you should not only test whether a rule fires, but also whether it fires for the right reason.

## Automation fails silently

The webhook trigger worked, but the notifications never arrived, with no clear error message. The case management integration had no retry either. I learned that every piece of automation needs monitoring itself: logging of failed calls, a retry and an alternative channel.

## Secrets do not belong in scripts

In the lab, API keys sat in the integration script, the keys were not restricted to one source IP and TLS validation was off. That works for a demo, but it is exactly the kind of shortcut that gets abused in production. On a next project I would start with a secrets manager and validated certificates from day one.

## The SOC itself is a target

The SIEM collects everything, so whoever owns the SIEM can erase their tracks. That is why the project also included hardening the server (from 76% to 90% CIS compliance, with no high-severity fails) and the lateral movement rule towards the SOC segment. I also learned that 100% is not always achievable: some measures would have broken the management connections in the lab. We left those open on purpose and documented them.

## Plans are only worth something once tested

Writing the incident response, continuity and recovery plans showed how many decisions you have to make in advance: who may block an account, when do you escalate, who reports a data breach. The common thread was testing backups. A plan that has never been rehearsed, and a backup that has never been restored, give a false sense of security.

## Working in a team of five

With five people on one environment, you need clear agreements on who changes what. A rule or firewall change by one person can stop someone else's test. Fixed rule numbers per use case and shared documentation helped us keep an overview.
