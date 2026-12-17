---
layout: "post"
title: "Ronde 2: de groei klopt, de crash is er nog"
date: "2026-12-11 06:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 2 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

De controle-tumor groeit eindelijk zoals hij moet. Het slechte nieuws: zes van de acht sweep-runs crashten opnieuw, alle responder-runs inbegrepen. Een score heb ik dus nog niet. Een beste parameterset ook niet.

## De groeikalibratie is in orde

De controlerun (geen therapie, 28 gesimuleerde dagen) kwam netjes aan het einde en groeide van **1.173 naar 1.359 levende tumorcellen**. De volumeverdubbelingstijd is daarmee **132 dagen**. Vooraf had ik 120 tot 400 dagen als gate vastgelegd, en de literatuur voor onbehandeld colorectaal carcinoom zit op een mediaan van 130–211 dagen. In ronde 1 kromp dezelfde controle nog naar 498 cellen. De correctie op de celdelingssnelheid heeft dat hersteld. Zonder kloppende groei in de controle kan ik de rest niet serieus met trialdata vergelijken.

## De sweep kwam niet af

Van de acht runs in de neerwaartse kill-sweep (kill-snelheden van 0,0001 tot 0,0028 per minuut, in een responder- en een non-responder-arm) kwamen er maar **twee** af. Allebei non-responder-runs, met de laagste kill-snelheden:

| Run | Tumorcellen dag 0 | Dag 28 | Uitkomst |
|---|---|---|---|
| Controle (geen therapie) | 1.173 | 1.359 | Voltooid · TVDT 132 d |
| Non-responder, laagste kill | 1.173 | 1.022 | Voltooid |
| Non-responder, iets hogere kill | 1.173 | 185 | Voltooid |
| Overige 6 runs (incl. alle 4 responder-runs) | 1.173 | — | Crash (geheugenfout) |

De twee runs die wel afkwamen, zeggen toch iets. Bij de laagste kill-snelheid gebeurde er weinig: 1.173 naar 1.022 cellen. Eén stap hoger en de tumor ging naar 185. Het overgangsgebied zit dus ergens in die lage kill-regio. Ronde 1 wees daar ook al naar. Alleen, zonder responder-data op dag 28 kan ik geen pCR-analogon uitrekenen, en dus ook geen composietscore. De crash-fix na ronde 1, voor die use-after-free-achtige fout bij het loslaten van een gedode doelcel, was blijkbaar niet genoeg.

**Ik zit vast op de crash.** Er loopt een nieuwe diagnose op de configuratie die crasht. Bij het schrijven zat die op gesimuleerde dag 1,7. Pas als een ronde helemaal doorkomt, kan ik zien welke kill-snelheid het dichtst bij NICHE-2 uitkomt (68% pCR; ctDNA-klaring 45% op dag 14 en 82% op dag 28). En dan nog moet ik checken of die snelheid biologisch ergens op slaat.

## Wat ik hiervan denk

Wat me dwarszit: juist de responder-runs crashen allemaal. Dat zijn de runs met de hoogste CD8-influx. Het lijkt dus mee te schalen met het aantal immuuncellen of hechtingen. Toeval lijkt me dat niet. In ronde 1 crashte dezelfde soort run bovendien op wisselende tijdstippen, en dat past eerder bij heap-corruptie dan bij een simpele grens die wordt overschreden. Voorlopig is de stand simpel. De groei in het model klopt, de software nog niet. Zodra een ronde volledig draait, schrijf ik het hier op. En als dat niet lukt, schrijf ik op waarom niet.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 2, scenario A) en het rondeslogboek; ijkpunten uit NICHE-2: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
