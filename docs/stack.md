---
description: De technologiestapel van het SOC en de rol van elk onderdeel.
---

# Technologiestapel

Alle onderdelen zijn open source of gratis te gebruiken in een labo.

| Onderdeel | Technologie | Rol |
|---|---|---|
| SIEM / XDR | Wazuh 4.7 | Logaggregatie, detectie, alerting en dashboard |
| Netwerkmonitoring | Zeek NSM | Passieve analyse van het verkeer in het kantoorsegment |
| Firewall | pfSense | Segmentatie, NAT, port forwarding en syslog |
| Identiteit | Windows Server Active Directory | Centraal beheer van gebruikers en groepen |
| Endpoint | Windows 11 | Werkstation met de Wazuh-agent |
| Case management | Flowintel | Automatische cases vanuit Wazuh-alerts |
| Threat intelligence | MISP | IOC's opslaan en correleren, koppeling met Flowintel en Wazuh |
| Asset management | Datagerry | Open-source CMDB voor de inventaris |
| Hardening | OpenSCAP | CIS-audit en remediation van de SIEM-server |
| Serverplatform | AlmaLinux | Besturingssysteem van de SIEM-server |
| Aanvalssimulatie | Kali Linux, PowerShell | Testevents genereren om de regels te valideren |

## Waarom deze keuzes

**Wazuh** combineert SIEM en endpointdetectie in één open-source pakket, met een XML-regelsysteem dat makkelijk uit te breiden is zonder de standaardregels aan te raken.

**Zeek op de firewall** ziet het netwerkverkeer op de plek waar segmenten elkaar raken, zonder extra sensor. Het geeft gestructureerde logs (verbindingen, DNS, TLS, HTTP) die het SIEM als JSON kan inlezen.

**Flowintel en MISP** vullen elkaar aan. Flowintel volgt een incident op als case met taken, MISP bewaart de dreigingsinformatie (IP's, domeinen, hashes) zodat je die later opnieuw kunt gebruiken.

## Case management vergeleken

Voor case management vergeleken we Flowintel met twee alternatieven en presenteerden we de keuze:

| | Flowintel | Spreadsheetgebaseerd alternatief | Volwaardig DFIR-platform |
|---|---|---|---|
| Sterk in | Cases en taken, samenwerking, API, MISP-integratie, templates en playbooks | Visueel en eenvoudig te installeren | Volledig incidentonderzoek, bewijsbeheer, modulair |
| Zwakker in | Beperkte support (open source), integraties vaak via eigen scripts | Verouderde interface, spreadsheets als database, weinig API | Complexere interface en zwaarder op te zetten |

Flowintel won voor ons labo omdat het snel op te zetten was, goed gedocumenteerd is en een API heeft waarmee we cases vanuit Wazuh konden aanmaken.

## Asset management

Met Datagerry hielden we een CMDB bij van de assets in de omgeving. Zo kan een analist bij een alert snel zien om welk toestel het gaat, wie de eigenaar is en hoe kritiek het is.
