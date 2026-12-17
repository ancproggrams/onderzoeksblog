---
layout: "post"
title: "Eerste tumorsimulatie: zwak immuun groeit door, sterk immuun ruimt op"
date: "2026-12-11 02:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · eerste run · PhysiCell cancer_immune 3D"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Dit was mijn eerste PhysiCell-run. Zelfde virtuele tumor, twee immuunscenario's, drie gesimuleerde dagen. Het laat een mechanisme zien. Bewijs voor iets klinisch is het niet.

PhysiCell is vrije, open-source software (BSD-licentie) voor agent-based celsimulaties. Elke cel is een object dat groeit, deelt, beweegt en gedood kan worden als een immuuncel zich eraan hecht. Beide scenario's startten met exact dezelfde tumor van 1.173 cellen en hetzelfde toevalszaad. Alleen de immuunrespons verschilde.

|  | A: zwak immuun | B: sterk immuun |
|---|---|---|
| Immuuncellen | 500, vanaf dag 2 | 2.000, vanaf dag 1 |
| Kill-snelheid | 0,02/min | 0,20/min (10×) |
| Levende tumorcellen, dag 3 | **5.220** (+345%) | **65** (−94,5%) |

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Levende tumorcellen in de tijd. De parameters voor "immunotherapie" heb ik zelf gekozen. Ze zijn niet gemeten in patiënten. De tumor is een homogene bol, zonder bloedvaten, stroma of uitzaaiingen. De daling van 94,5% in scenario B kun je dus niet naast pCR-percentages uit trials leggen.*

*Beschrijving van de grafiek: Grafiek van de eerste PhysiCell-simulatie: levende tumorcellen over drie dagen. Scenario A (zwak immuun, rood) groeit van 1.173 naar 5.220 cellen; scenario B (sterk immuun, blauw) valt na activatie op dag 1 terug naar ongeveer 65 cellen.*

Er ging ook genoeg mis, en dat hoort in dit logboek thuis. De eerste run crashte op een configuratiefout: een type="int"-attribuut was verdwenen. En de eerste versie van scenario B klopte niet, omdat ik de immunogeniciteit had veranderd. Die vermenigvuldigt in dit model direct de delingssnelheid, dus groeide B's tumor vóór de therapie al drie keer zo snel. Ik heb beide scenario's opnieuw gedraaid met identieke tumor en de ongeldige run verwijderd.

## Wat ik hiervan denk

Meer dan dit haal ik er niet uit: een sterke, vroege immuunrespons kan in een model een tumor laten krimpen. Een zwakke, late respons doet dat niet. Of dat bij een mens ook zo werkt, bij welke parameters en in welke tijd, zegt deze run niet. Daarvoor heb ik scenario A nodig, met kalibratie tegen echte data. Crashes inbegrepen, zoals hierboven te lezen is.

## Bronnen

- PhysiCell (open source): [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
