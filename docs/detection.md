---
description: Eigen detectieregels in twee lagen, correlatie en chaining naar case management en threat intelligence.
---

# Detectie-engineering

## Het principe: twee lagen

Wazuh werkt met een XML-regelsysteem. De standaardregels raken we nooit aan, want een update overschrijft ze. Eigen regels komen in een apart bestand dat als laatste geladen wordt en dat updates niet overschrijven.

Elke use-case bouwden we in twee lagen:

Basisregel
:   Herkent het losse event, met een laag level. Eén mislukte aanmelding is geen incident.

Correlatieregel
:   Gaat pas af als een drempel of patroon bereikt wordt, bijvoorbeeld een aantal events binnen een tijdvenster, van dezelfde bron of op een verdacht tijdstip. Die regel krijgt een hoog level en stuurt de opvolging aan.

Zo blijft het aantal alerts beheersbaar en betekent een hoog level ook echt iets.

Voor de netwerkregels bouwen alle use-cases op één anker: een Zeek-basisregel met level 0 die elke verbindingsregel van Zeek herkent, maar zelf geen alert maakt.

## Overzicht van de use-cases

| # | Use-case | Regels (basis / correlatie) | Level | Bron |
|---|---|---|---|---|
| 1 | Brute force: 10 mislukte aanmeldingen in 120 s | 300010 / 300011 | 3 / 10 | Windows-endpoint |
| 2 | Gebruiker meldt zich aan buiten het verwachte tijdvenster | 300020 / 300021 | 5 / 10 | Windows-endpoint |
| 3 | Beheerder meldt zich aan buiten het verwachte tijdvenster | 300030 / 300031 | 7 / 12 | Windows-endpoint |
| 4 | Verkeer van kantoor naar SOC over de segmentatiegrens | 500010 / 500011 | 9 / 14 | Zeek |
| 5 | Poortscan vanuit het kantoorsegment | 500020 / 500021 | 5 / 13 | Zeek |
| 6 | Remote desktop naar de directoryserver buiten kantooruren | 500030 / 500031 | 8 / 14 | Zeek |
| 7 | Automatische case bij brute force | 300011 | 10 | Wazuh naar Flowintel |
| 8 | Automatische IOC-opslag bij hoge alerts | alle vanaf level 10 | 10+ | Wazuh naar MISP |

Twee extra use-cases stonden gepland maar waren nog niet gebouwd: een vertrouwelijk document dat naar een publieke clouddienst wordt geüpload, en een credential-dumpingtool die als gewone installer binnenkomt.

## Brute force

Windows schrijft voor elke mislukte aanmelding een Security-event 4625. Wazuh herkent dat al met een standaardregel. Onze basisregel bouwt daarop verder:

| Regel | Wat | Level |
|---|---|---|
| 300010 | Elke mislukte Windows-aanmelding (event 4625) | 3 |
| 300011 | 10 matches van 300010 binnen 120 seconden | 10 |

We testten de regel met een reeks foute wachtwoorden op het werkstation in het labo. Na tien pogingen ging 300011 af.

## Afwijkend aanmeldgedrag

De referentieorganisatie had een groep gebruikers in een andere tijdzone. Hun accounts volgden een vaste naamconventie. Een geslaagde aanmelding van zo'n account op een uur waarop die mensen normaal niet werken, is verdacht: het kan een gestolen account zijn.

| Regel | Wat | Level |
|---|---|---|
| 300020 | Geslaagde aanmelding van een account uit die groep | 5 |
| 300021 | Dezelfde aanmelding, maar buiten het verwachte tijdvenster | 10 |
| 300030 | Geslaagde aanmelding van het beheeraccount van die groep | 7 |
| 300031 | Dezelfde aanmelding, maar buiten het verwachte tijdvenster | 12 |

Het beheeraccount krijgt bewust een hoger level: een misbruikt beheeraccount doet meer schade.

Hetzelfde idee pasten we toe op het netwerk. Remote desktop naar de directoryserver is normaal beheer, maar 's avonds en 's nachts vanaf de externe kant is het verdacht. De directoryserver beheert alle accounts en policies.

```xml
<group name="zeek,external_access,rdp,after_hours,">
  <rule id="500030" level="8">
    <if_sid>100900</if_sid>
    <dstip>DIRECTORYSERVER_IP</dstip>
    <dstport>3389</dstport>
    <description>Zeek: RDP-verbinding van $(srcip) naar de directoryserver</description>
    <group>rdp,external_access,</group>
  </rule>

  <rule id="500031" level="14">
    <if_sid>500030</if_sid>
    <time>19:00-07:00</time>
    <description>ALERT: RDP naar de directoryserver buiten kantooruren van $(srcip)</description>
    <group>rdp,external_access,after_hours,critical,</group>
  </rule>
</group>
```

## Verkeer over een segmentatiegrens

De firewall laat tussen kantoor en SOC alleen het agentverkeer door en dropt de rest stil. Zeek ziet zo'n gedropte poging als een verbinding met status `S0`: SYN verstuurd, geen antwoord. Elke poging om de grens over te steken, is dus zichtbaar, ook als ze tegengehouden wordt.

Waarom dat ertoe doet: een werkstation dat het SOC-segment probeert te bereiken, is waarschijnlijk gecompromitteerd en verkent het netwerk, of een aanvaller probeert bij de beveiligingsinfrastructuur te komen om zijn sporen te wissen. In MITRE ATT&CK valt dit onder lateral movement.

```xml
<group name="zeek,lateral_movement,network_segmentation,">
  <rule id="500010" level="9">
    <if_sid>100900</if_sid>
    <field name="connection_state">S0</field>
    <srcip>KANTOOR_SUBNET</srcip>
    <dstip>SOC_SUBNET</dstip>
    <description>Zeek: geblokkeerde verbinding van kantoor naar SOC van $(srcip) naar $(dstip):$(dstport)</description>
    <group>lateral_movement,segmentation_violation,</group>
  </rule>

  <rule id="500011" level="14" frequency="5" timeframe="60">
    <if_matched_sid>500010</if_matched_sid>
    <same_source_ip/>
    <description>ALERT: laterale beweging, $(srcip) probeert 5+ keer het SOC-segment te bereiken</description>
    <group>lateral_movement,segmentation_violation,critical,</group>
  </rule>
</group>
```

De adressen zijn hier vervangen door plaatshouders. `same_source_ip` zorgt ervoor dat de vijf pogingen van dezelfde host moeten komen. Het testscenario was een reeks verbindingspogingen vanaf het werkstation naar verschillende poorten in het SOC-segment.

## Poortscan

Een poortscan is meestal de verkenningsfase vóór een aanval. Dezelfde `S0`-status, maar nu op hoeveelheid:

| Regel | Wat | Level |
|---|---|---|
| 500020 | Elke geblokkeerde verbinding vanuit het kantoorsegment | 5 |
| 500021 | 10 matches van 500020 binnen 120 seconden | 13 |

## Chaining: van alert naar case en threat intel

Een alert alleen is niet genoeg. Iemand moet hem opvolgen. Daarom koppelden we de detectie aan de volgende stappen:

```mermaid
flowchart LR
    A[Alert in Wazuh] -->|regel 300011| B[Integratiescript]
    B --> C[Case in Flowintel]
    B -->|level 10 of hoger| D[Event in MISP]
    A -->|level 10 of hoger of Zeek-correlatie| E[Webhook naar automatiseringsplatform]
    C --> F[Analist onderzoekt]
    F -->|relevante IOC| D
```

**Flowintel.** Een eigen Python-integratiescript leest de JSON-alert en maakt via de API van Flowintel een case aan. Het script hangt bewust aan de correlatieregel 300011 en niet aan de basisregel, anders zou elke losse foute aanmelding een case worden.

**MISP.** Hetzelfde script stuurt alerts vanaf level 10 rechtstreeks naar de API van MISP, met een tag per regeltype (bijvoorbeeld brute force, poortscan of firewallblokkade). Tijdens het testen maakte het script bij elke herhaling een nieuw event aan. Daarom voegden we deduplicatie toe: bestaat er al een event met dezelfde naam, dan komen de nieuwe gegevens daarbij. Zo niet, dan komt er een nieuw event. Daarnaast kan een analist een case vanuit Flowintel manueel naar MISP sturen.

**Webhook.** Wazuh stuurt alerts vanaf level 10 en de drie Zeek-correlatieregels naar een webhook van een automatiseringsplatform. De trigger werkte. De notificaties naar een chatkanaal kwamen niet aan, en zonder gedetailleerde foutlogs konden we niet vaststellen waarom. Waarschijnlijk bereikten de verzoeken de externe dienst niet vanuit het labonetwerk.

### Bekende beperkingen

- Geen retry: als Flowintel offline is, gaat de case verloren.
- API-sleutels stonden in het script. In productie horen ze in een geheimenbeheer, met een IP-beperking op de sleutel en TLS-validatie aan.
- De drempel van level 10 voor MISP was een werkbare keuze voor de demo. Niet elke alert met level 10 is bruikbare threat intelligence. In productie zou je filteren op specifieke regels of op echte IOC's.
- Alleen de brute force-regel maakte automatisch een case. De andere use-cases kunnen op dezelfde manier aangesloten worden.

## Gepland: automatische respons

Wat we nog wilden toevoegen:

- active response: een bron-IP automatisch blokkeren na een brute force-alert;
- een endpoint automatisch isoleren bij een detectie van credential dumping;
- notificaties via een intern kanaal voor kritieke alerts, als alternatief voor de externe webhook;
- playbooks per hoofd-use-case.
