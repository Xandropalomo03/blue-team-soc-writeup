---
description: Geanonimiseerde writeup van een blue team SOC in een labo-omgeving, met architectuur, detectie en incident response.
---

<div class="wu-mesh" aria-hidden="true"></div>

# Blue team SOC writeup

Deze site beschrijft een Security Operations Center (SOC) dat we met een team van vijf personen opbouwden in een afgeschermde labo-omgeving. Het SOC was ontworpen rond het dreigingsbeeld van een referentieorganisatie en het CyFun-framework op niveau BASIC. De naam en de sector van die referentieorganisatie, de adresplannen en alle namen van personen zijn weggelaten.

## In het kort

- **Team:** vijf personen. We werkten de onderdelen samen uit. Ik schrijf in de ik-vorm over wat ik leerde en in de wij-vorm over wat het team bouwde.
- **Opstelling:** een netwerk dat een firewall in segmenten verdeelt, met een SIEM, netwerkmonitoring, een directory, case management en threat intelligence.
- **Detectie:** eigen regels in twee lagen (basisregel en correlatieregel) voor brute force, afwijkend aanmeldgedrag en verkeer dat een segmentatiegrens overschrijdt.
- **Opvolging:** automatische cases en IOC-opslag vanuit alerts, een webhook voor automatisering en incident response-, continuïteits- en herstelplannen.

## Wat het SOC kon

| Domein | Wat het SOC bood |
|---|---|
| SIEM en detectie | Wazuh all-in-one met eigen use-cases |
| Netwerkmonitoring | Zeek op de firewall, met netwerkevents in het SIEM |
| Identiteit | Active Directory met least privilege en groepen |
| Case management | Flowintel, met automatische cases vanuit alerts |
| Threat intelligence | MISP, met IOC-opslag en deduplicatie |
| Automatisering | Webhook-trigger naar een automatiseringsplatform |
| Hardening | De SIEM-server gehard volgens CIS Benchmarks |
| Continuïteit | Incident response-plannen, een BCP en twee DRP's |

## Leeswijzer

| Pagina | Wat je er vindt |
|---|---|
| [Architectuur](architecture.md) | Segmenten, rollen en de hardening van de SIEM-server |
| [Technologiestapel](stack.md) | Elk onderdeel en zijn rol |
| [Logstroom en data-inname](log-pipeline.md) | Hoe endpoint-, netwerk- en firewalllogs in het SIEM komen |
| [Detectie-engineering](detection.md) | Eigen regels, correlatie en chaining naar cases en threat intel |
| [Dashboarding](dashboards.md) | Wat analisten op hun scherm zien |
| [Incident response en continuïteit](incident-response.md) | IR-plannen, BCP en DRP |
| [Wat ik geleerd heb](lessons.md) | Mijn eigen terugblik |

## Meer van mij

Dit SOC is een van de projecten op mijn portfolio. Daar vind je ook mijn andere werk rond netwerken, security en automatisatie.

<div class="wu-terug" markdown>

[Naar het SOC-project op mijn portfolio](https://portfolio.xandropalomo03.workers.dev/nl/projects/soc-wazuh-zeek){ .md-button .md-button--primary } [Alle projecten](https://portfolio.xandropalomo03.workers.dev/nl/projects){ .md-button }

</div>
