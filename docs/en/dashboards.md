---
description: The SOC's dashboards, built-in and custom.
---

# Dashboarding

## Built-in modules

The Wazuh dashboard (based on OpenSearch Dashboards) already gives a central overview with these modules:

| Module | What you see |
|---|---|
| Security Events | All alerts, filterable by rule, level and agent |
| Integrity Monitoring | Changes to monitored files |
| Policy Monitoring | Configuration and compliance checks |
| System Auditing | User activity |
| Vulnerability Detection | Known vulnerabilities on the agents |

For the network use cases we mainly worked in the threat hunting view, filtered on the rule number of the base or correlation rule. That shows straight away whether a correlation fired and which single events sit underneath it.

## Custom dashboards

On top of the built-in modules we made our own panels in OpenSearch Dashboards, each using the alerts index as data source:

| Panel | Filter | Why |
|---|---|---|
| Failed sign-ins per day | Windows event 4625 | Seeing the trend: a sudden spike points to brute force or a problem with an account |
| Admin sign-ins outside the time window | Correlation rule for the admin account | Keeping the most serious use case visible on its own |
| User sign-ins outside the time window | Correlation rule for regular users | Recognising patterns per account |

Each visualisation supports a time selection per day, week or month.

## What a good dashboard does

Building them left me with a few principles:

- **One question per panel.** "How many failed sign-ins per day?" works better than a panel that shows everything.
- **Correlations at the top, single events below.** The analyst starts with what matters and then drills down into the details.
- **Filter on rule number.** Because each use case has fixed numbers, filters stay simple and stable, even when a rule's description changes.
