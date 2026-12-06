---
description: De dashboards van het SOC, standaard en zelfgemaakt.
---

# Dashboarding

## Standaardmodules

Het Wazuh-dashboard (gebaseerd op OpenSearch Dashboards) geeft al een centraal overzicht met deze modules:

| Module | Wat je ziet |
|---|---|
| Security Events | Alle alerts, filterbaar op regel, level en agent |
| Integrity Monitoring | Wijzigingen aan bewaakte bestanden |
| Policy Monitoring | Controle van configuratie en compliance |
| System Auditing | Gebruikersactiviteit |
| Vulnerability Detection | Gekende kwetsbaarheden op de agents |

Voor de netwerk-use-cases werkten we vooral in de threat hunting-weergave, gefilterd op het regelnummer van de basis- of de correlatieregel. Zo zie je meteen of een correlatie afging en welke losse events eronder zitten.

## Eigen dashboards

Bovenop de standaardmodules maakten we eigen panels in OpenSearch Dashboards, telkens op de alertindex als databron:

| Panel | Filter | Waarom |
|---|---|---|
| Aantal mislukte aanmeldingen per dag | Windows-event 4625 | Trend zien: een plotse piek wijst op brute force of een probleem met een account |
| Aanmeldingen van beheerders buiten het tijdvenster | Correlatieregel voor het beheeraccount | De zwaarste use-case apart zichtbaar houden |
| Aanmeldingen van gebruikers buiten het tijdvenster | Correlatieregel voor gewone gebruikers | Patronen per account herkennen |

Elke visualisatie laat een tijdkeuze per dag, week of maand toe.

## Wat een goed dashboard doet

Uit het bouwen hield ik een paar principes over:

- **Eén vraag per panel.** "Hoeveel mislukte aanmeldingen per dag?" werkt beter dan een panel dat alles toont.
- **Correlaties bovenaan, losse events eronder.** De analist begint bij wat er toe doet en zakt dan af naar de details.
- **Filteren op regelnummer.** Omdat elke use-case vaste nummers heeft, zijn filters eenvoudig en stabiel, ook als de beschrijving van een regel verandert.
