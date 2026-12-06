---
description: De architectuur van het SOC, een netwerk dat een firewall in segmenten verdeelt, met de rollen en de hardening van de SIEM-server.
---

# Architectuur

## Gesegmenteerd netwerk achter een firewall

De omgeving bestond uit twee interne segmenten en een externe kant, gescheiden door één firewall:

SOC-segment
:   De SIEM-server, de VM voor case management en threat intelligence, en de beheerconsole van de analisten.

Kantoorsegment
:   De directoryserver en een werkstation. Hier zit het gesimuleerde gebruikersverkeer en hier zou een aanvaller het eerst binnenkomen.

Extern (WAN)
:   De verbinding naar buiten, vanwaar ook de aanvalssimulaties kwamen.

```mermaid
flowchart TB
    WAN[Extern / WAN] --- FW[Firewall met netwerkmonitoring]
    FW --- SOC[SOC-segment]
    FW --- OFF[Kantoorsegment]
    SOC --- SIEM[SIEM-server]
    SOC --- CM[Case management en threat intel]
    SOC --- CON[Analistenconsole]
    OFF --- DIR[Directoryserver]
    OFF --- WS[Werkstation met agent]
```

Tussen het kantoorsegment en het SOC-segment liet de firewall alleen het agentverkeer naar het SIEM door. Al het andere verkeer van kantoor naar SOC werd stil gedropt. Precies die regel maakte een van onze detectie-use-cases mogelijk: elke poging om de grens toch over te steken, is verdacht (zie [Detectie-engineering](detection.md#verkeer-over-een-segmentatiegrens)).

Voor één use-case zetten we bewust een port forward van de externe kant naar de remote-desktoppoort van de directoryserver. Zo konden we testen hoe het SOC externe beheertoegang buiten de kantooruren opmerkt. In een echte omgeving zou je die poort niet open zetten.

## Het SIEM: één node, drie componenten

Het SIEM draaide als single-node all-in-one installatie op een Linux-server:

| Component | Functie |
|---|---|
| Manager | Ontvangt logs, past decoders en regels toe en maakt alerts |
| Indexer | Slaat alerts op en maakt ze doorzoekbaar |
| Dashboard | Webinterface voor visualisatie, zoeken en beheer |

Voor een labo is dat voldoende. In productie zou je de indexer clusteren en de componenten scheiden.

## Rollen

In een echt SOC zijn de taken over functies verdeeld. In het labo verdeelden we die rollen over de teamleden:

| Rol | Taak |
|---|---|
| SOC-manager | Overzicht, strategie en rapportage |
| Tier 1-analist | Eerstelijnsmonitoring, triage van alerts en escalatie |
| Tier 2-analist | Diepere analyse, forensisch onderzoek en threat hunting |
| Tier 3 / engineer | Detectieregels, automatisering en architectuur |
| Threat intel-analist | MISP-beheer, IOC-analyse en threat feeds |
| Asset manager | CMDB, inventaris en classificatie van assets |

## De SIEM-server zelf beveiligen

Een SOC dat zelf kwetsbaar is, is een doelwit. Daarom hardden we de SIEM-server volgens de CIS Benchmarks, met OpenSCAP als audit- en remediationtool:

1. **Nulmeting** met een CIS-serverprofiel.
2. **Remediation** met automatische en handmatige scripts.
3. **Controlemeting** om het effect te meten.

| Meting | Compliance | Fails met hoge ernst | Fails met middelmatige ernst |
|---|---|---|---|
| Voor hardening | 76% | 4 | 68 |
| Na hardening | 90% | 0 | 42 |

De belangrijkste maatregelen:

- **Bootloader en integriteit:** een wachtwoord op de bootloader en AIDE voor bestandsintegriteitsmonitoring;
- **Toegang:** een waarschuwingsbanner bij aanmelden, tijdelijke vergrendeling na mislukte pogingen, strengere wachtwoordkwaliteit en -looptijd, en vergrendeling van inactieve accounts;
- **Gebruikersomgeving:** een strikte umask, een time-out voor inactieve sessies en beperkte rechten op init-bestanden;
- **Logging:** persistente en gecomprimeerde logs, en systeemlogs naar het SIEM zelf zodat lokale sporen niet stil kunnen verdwijnen;
- **Netwerk en diensten:** ongeldige adresreeksen blokkeren en ongebruikte diensten uitschakelen;
- **Taakplanning:** alleen expliciet toegelaten gebruikers mogen geplande taken maken, met strikte rechten op de cron-bestanden.

De resterende fails waren vooral netwerk- en SSH-instellingen die de verbindingen in het labo zouden verbreken. Die lieten we bewust open. Voor productie zou ik de hardening in een Ansible-playbook gieten, zodat elke nieuwe server meteen veilig opgeleverd wordt.
