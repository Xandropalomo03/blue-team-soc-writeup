---
description: Hoe endpoint-, netwerk- en firewalllogs in het SIEM terechtkomen.
---

# Logstroom en data-inname

Het SIEM kreeg data uit drie bronnen: de endpoints, de netwerkmonitoring en de firewall.

```mermaid
flowchart LR
    EP[Windows-endpoints<br/>event logs, Sysmon] -- agent --> M[SIEM-manager]
    Z[Zeek op de firewall<br/>JSON-logs] -- SCP elke minuut --> D[Logmap op de SIEM-server] --> M
    FW[Firewall<br/>syslog] -- UDP syslog --> R[rsyslog op de SIEM-server] --> M
    M --> I[Indexer] --> DB[Dashboard]
```

## 1. Endpoints via de agent

Op de Windows-systemen (werkstation en directoryserver) draait de Wazuh-agent. Die verzamelt:

- Windows Event Logs (Security, System, Application);
- Sysmon-events (procesactiviteit en netwerkverbindingen);
- auditlogs.

De agent registreert zich bij de manager en stuurt zijn logs versleuteld door over de standaardpoorten voor registratie en agentverkeer. Dat is ook het enige verkeer dat de firewall van het kantoorsegment naar het SOC-segment doorlaat.

## 2. Netwerklogs van Zeek

Zeek draait als pakket op de firewall en luistert passief op de interface van het kantoorsegment. Het verstuurt zelf geen pakketten. We zetten Zeek om naar JSON-uitvoer, zodat het SIEM elk veld rechtstreeks kan parsen in plaats van op tekstpatronen te zoeken. Zeek schrijft onder andere:

| Log | Inhoud |
|---|---|
| `conn.log` | Alle TCP- en UDP-verbindingen, met de verbindingsstatus |
| `dns.log` | DNS-queries en -antwoorden |
| `ssl.log` | TLS-handshakes en certificaatvalidatie |
| `http.log` | HTTP-sessies |

**Transport.** Een cronjob op de firewall kopieert de actuele logs elke minuut via SCP naar een map op de SIEM-server. Dat gebeurt met sleutelauthenticatie (een ed25519-sleutelpaar zonder wachtwoord, nodig voor automatisering) en dus zonder wachtwoord in een script. De private sleutel verlaat de firewall nooit. Het gevolg is maximaal ongeveer een minuut vertraging tussen een netwerkevent en de alert.

**Inlezen.** De logcollector van het SIEM volgt die map met het formaat `json`. Een eigen Zeek-decoder herkent de logs aan typische velden en mapt ze naar SIEM-velden, zodat regels op bijvoorbeeld de verbindingsstatus kunnen filteren.

## 3. Firewall-syslog

Zeek ziet alleen verbindingen, niet de beslissingen van de firewall. Daarom stuurt de firewall ook zijn eigen events via syslog naar de SIEM-server:

- packet filter-events (geblokkeerde en toegelaten verbindingen);
- authenticatie-events;
- systeemevents.

Rsyslog op de SIEM-server ontvangt die berichten en schrijft alles van de firewall naar een apart logbestand. De logcollector volgt dat bestand met het formaat `syslog`.

## Controleren of het werkt

Een logstroom die stil faalt, is gevaarlijker dan geen logstroom. Daarom controleerden we na de opzet:

- **Rechten:** de logmap moet leesbaar zijn voor de SIEM-gebruiker;
- **Geldige JSON:** elke regel moet een geldig JSON-object zijn (gecontroleerd met `jq`);
- **Tijdstempels:** de tijd in de events moet overeenkomen met de huidige tijd;
- **Groei:** een bestand dat niet groeit, betekent dat het transport niet werkt.

Pas daarna testten we de standaard Zeek-use-cases (DNS-queries, een poortscan en ongeldige certificaten) om de keten van begin tot einde te bevestigen, en bouwden we onze eigen regels (zie [Detectie-engineering](detection.md)).
