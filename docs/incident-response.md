---
description: Incident response-plannen, een business continuity plan en twee disaster recovery plans, gekozen op basis van een CyFun-assessment.
---

# Incident response en continuïteit

Detectie is maar de helft. Als een alert een incident blijkt, moet iedereen weten wat er moet gebeuren en wie het doet. Daarvoor schreven we vier soorten documenten.

| Document | Scenario | Waarom gekozen |
|---|---|---|
| Incident response-plan 1 | Phishing met mogelijke accountovername | Zwakke punten uit het CyFun BASIC-assessment: awareness, logopvolging, incidentmanagement en communicatie |
| Incident response-plan 2 | Ransomware of malware | Logopvolging, incidentmanagement, communicatie, back-ups en herstel |
| Business continuity plan | Elke ernstige verstoring | De kritieke processen draaiende houden, ongeacht de oorzaak |
| Disaster recovery plans | Stroomuitval en ransomware | Stap-voor-stap herstel voor de twee meest impactvolle scenario's |

Elk plan begint met een sjabloon: documentgeschiedenis, koppeling met het assessment, scenario, ernstniveaus, stappenplan, rollen, te controleren logs, communicatie, herstel en lessons learned.

## Plan 1: phishing met mogelijke accountovername

**Ernstniveaus**

| Niveau | Wanneer |
|---|---|
| Medium | De gebruiker klikte op de link, maar er zijn nog geen verdachte aanmeldingen |
| Hoog | De gebruiker gaf gegevens in of er zijn verdachte aanmeldingen |
| Kritiek | Meerdere accounts zijn getroffen of er is mogelijk data gelekt |

**Stappen in het kort**

1. De gebruiker meldt de mail meteen. IT bewaart de mail als bewijs (afzender, onderwerp, link, tijdstip).
2. IT gaat na of er geklikt is of gegevens ingegeven zijn.
3. Bij een vermoeden van misbruik: het account tijdelijk blokkeren, het wachtwoord resetten en de MFA-instellingen controleren.
4. De aanmeldlogs nakijken op onbekende locaties of toestellen, en de mailbox op verdachte doorstuur- en inboxregels.
5. De link, de afzender of het domein blokkeren en andere gebruikers waarschuwen als de mail breder verspreid is.
6. Het incident registreren en een lessons learned houden.

**Rollen:** gebruiker, IT-team, incidentcoördinator, privacyverantwoordelijke (bij mogelijk gelekte persoonsgegevens) en communicatieverantwoordelijke.

## Plan 2: ransomware of malware

| Niveau | Wanneer |
|---|---|
| Hoog | Eén toestel is besmet, nog geen zichtbare verspreiding |
| Kritiek | Meerdere systemen, gedeelde mappen, servers of kritieke data zijn geraakt |

De belangrijkste regels:

- **Isoleren, niet uitschakelen.** Het toestel van netwerk en wifi halen, maar niet uitzetten zonder overleg, zodat bewijs bewaard blijft.
- **Scope bepalen.** Welke systemen, shares en accounts zijn geraakt? Wat was de bron (phishing, USB, download, kwetsbaarheid)?
- **Verspreiding stoppen.** Verdachte accounts blokkeren en gedeelde mappen tijdelijk afschermen.
- **Schoon herstellen.** Reinigen of volledig herinstalleren en pas daarna data terugzetten.

## Business continuity plan

Het BCP beschrijft hoe de kritieke processen blijven draaien bij een ernstige verstoring. De kern:

- **Kritieke processen met een RTO en RPO.** Per proces: hoe lang het maximaal mag uitvallen en hoeveel dataverlies aanvaardbaar is. Daaruit volgt de herstelvolgorde.
- **Kritieke assets en afhankelijkheden.** Welke systemen, wie ze beheert, wat er gebeurt als ze uitvallen, en welke externe partners er nodig zijn.
- **Rollen.** BCP-coördinator, IT disaster recovery lead, security lead, communicatieverantwoordelijke, partnercontact en privacyverantwoordelijke. De organisatie vult de functietitels zelf in.
- **Activatie en escalatie.** Bijvoorbeeld: een kritiek systeem langer dan twee uur onbeschikbaar, of een beveiligingsincident met directe operationele impact. Daarna komt het crisisteam binnen een halfuur samen, met escalatietijden per ernstniveau.
- **Maatregelen en terugvalopties per scenario**, van stroomuitval en netwerkstoringen tot een cyberaanval of het uitvallen van een externe koppeling.
- **Communicatie.** Intern met een vaste updatefrequentie. Extern naar klanten, partners en de bevoegde instanties: de toezichthouder voor gegevensbescherming (binnen 72 uur bij een datalek), het nationale cybersecuritycentrum bij significante incidenten en de politie als het strafrechtelijk relevant is.
- **Back-up en herstel**, en het testen en onderhouden van het plan zelf.

## Disaster recovery plan: stroomuitval

Dit plan maakt een onderscheid tussen locaties met en zonder noodstroom: zonder UPS valt alles meteen uit, met UPS heb je een korte overbrugging, en met UPS en een noodaggregaat blijven de kritieke systemen draaien. De stappen: detectie (via monitoring en het wegvallen van agents), de oorzaak verifiëren, de UPS-autonomie controleren, de noodstroom starten, niet-kritieke systemen afsluiten en gecontroleerd heropstarten na herstel van de stroom.

## Disaster recovery plan: ransomware

Dit plan is gefaseerd in de tijd:

```mermaid
flowchart LR
    A[0-2 u<br/>Detectie en isolatie] --> B[2-8 u<br/>Forensisch onderzoek]
    B --> C[Communicatie en meldplicht]
    C --> D[8-48 u<br/>Verwijderen en herstellen]
    D --> E[Lessons learned]
```

- **Losgeld wordt nooit betaald.** Herstel gebeurt altijd vanuit back-ups.
- **Niet herstarten.** Dat kan bewijs vernietigen.
- **Forensisch onderzoek eerst:** de aanvalsvector, de variant (en of er een publieke decryptor bestaat), de integriteit van de back-ups, forensische kopieën vóór het herstel.
- **Schone herinstallatie**, alle wachtwoorden en API-sleutels resetten, MFA controleren, het lek dichten waardoor de aanval binnenkwam.
- **Gefaseerd heropstarten** met functionele tests, pas na een expliciete "clean"-verklaring.
- **Lessons learned** binnen enkele werkdagen.

## De rode draad: back-ups testen

In het BCP en in het herstelplan voor ransomware kwam hetzelfde verbeterpunt terug: er werden dagelijks back-ups gemaakt, maar er was geen formele, gedocumenteerde hersteltest. Een back-up die je nooit teruggezet hebt, is een hoop, geen plan. Onze aanbeveling was minstens één gedocumenteerde hersteltest per kwartaal.
