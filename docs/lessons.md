---
description: Mijn eigen terugblik op het blue team SOC-project.
---

# Wat ik geleerd heb

## Detectie is een keten

Een regel is maar zo goed als de schakel die het zwakst is. Een correlatieregel doet niets als de logs niet aankomen, als de decoder het veld niet herkent of als niemand de alert opvolgt. Ik leerde de keten van achter naar voor te testen: eerst nagaan dat de logs binnenkomen en geparst worden, dan de standaardregels laten afgaan en pas daarna eigen regels schrijven.

## Twee lagen houden alerts betekenisvol

Het onderscheid tussen een basisregel met een laag level en een correlatieregel met een hoog level was de belangrijkste les in detectie-engineering. Hetzelfde principe kwam terug bij het case management: de automatische case hangt aan de correlatieregel, niet aan elk los event. Anders verdrinkt een analist in ruis.

## Segmentatie maakt detectie makkelijker

Omdat de firewall tussen kantoor en SOC bijna alles dropt, is elke poging om die grens over te steken een sterk signaal met weinig valse positieven. Een goed ontworpen netwerk is niet alleen preventie, het maakt ook detectie eenvoudiger.

## Kijk kritisch naar je eigen regels

Bij het herlezen van de regels zag ik dat de poortscan-correlatie, anders dan de lateral movement-regel, niet eist dat alle geblokkeerde verbindingen van dezelfde bron komen. Een paar hosts die tegelijk iets geblokkeerds doen, kunnen hem dus samen laten afgaan. Een kleine toevoeging lost dat op, maar het toont dat je een regel niet alleen moet testen op "gaat hij af", maar ook op "gaat hij om de juiste reden af".

## Automatisering faalt stil

De webhook-trigger werkte, maar de notificaties kwamen niet aan, zonder duidelijke foutmelding. Ook de integratie met case management had geen retry. Ik leerde dat elke automatisering zelf gemonitord moet worden: logging van mislukte aanroepen, een retry en een alternatief kanaal.

## Geheimen horen niet in scripts

In het labo stonden API-sleutels in het integratiescript, waren de sleutels niet beperkt tot één bron-IP en stond TLS-validatie uit. Dat werkt voor een demo, maar het is precies het soort shortcut dat in productie misbruikt wordt. Bij een volgend project zou ik meteen met een geheimenbeheer en gevalideerde certificaten werken.

## Het SOC zelf is een doelwit

Het SIEM verzamelt alles, dus wie het SIEM bezit, kan zijn sporen wissen. Daarom zat de hardening van de server (van 76% naar 90% CIS-compliance, zonder fails met hoge ernst) en de lateral movement-regel richting het SOC-segment ook in het project. Ik leerde ook dat 100% niet altijd haalbaar is: sommige maatregelen zouden de beheerverbindingen in het labo verbroken hebben. Die lieten we bewust open en documenteerden we.

## Plannen zijn pas waardevol als ze getest zijn

Het schrijven van de incident response-, continuïteits- en herstelplannen maakte duidelijk hoeveel beslissingen je vooraf moet nemen: wie mag een account blokkeren, wanneer escaleer je, wie meldt een datalek. De rode draad was het testen van back-ups. Een plan dat nooit geoefend is, en een back-up die nooit teruggezet is, geven een vals gevoel van zekerheid.

## Samenwerken in een team van vijf

Met vijf mensen aan één omgeving moet je goed afspreken wie wat aanpast. Een regel of een firewallwijziging van de ene persoon kan de test van een ander stilleggen. Vaste regelnummers per use-case en een gedeelde documentatie hielpen ons om overzicht te houden.
