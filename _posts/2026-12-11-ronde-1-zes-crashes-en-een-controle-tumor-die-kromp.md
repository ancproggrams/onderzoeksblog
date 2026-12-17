---
layout: "post"
title: "Ronde 1: zes crashes en een controle-tumor die kromp"
date: "2026-12-11 05:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 1 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Deze ronde mislukte grotendeels. Toch kwamen er twee dingen uit waar ik in alle volgende rondes rekening mee moet houden.

De opzet: 28 gesimuleerde dagen, start met 1.173 tumorcellen. De CD8-influx liep in twee armen, responder 767 tegenover non-responder 327 cellen/mm²-equivalent (verhouding 2,35×, cumulatief 4,8× stijgend zoals in NICHE-1). Kill-snelheden: 0,0028, 0,02 en 0,2 per minuut. De score had ik vooraf vastgelegd. Hoe dicht komen het pCR-analogon (doel 68%) en het ctDNA-analogon (45% onder de detectiedrempel op dag 14, 82% op dag 28) bij NICHE-2?

| Run | Kill (/min) | Cellen dag 7 | Dag 14 | Uitkomst |
|---|---|---|---|---|
| Responder | 0,0028 | 92 | 10 | Crash dag 14,0 |
| Responder | 0,02 | 14 | — | Crash dag 9,5 |
| Responder | 0,2 | 9 | — | Crash dag 7,5 |
| Non-responder | 0,0028 | 298 | 17 | Crash dag 17,7 |
| Non-responder | 0,02 | 42 | 3 | Crash dag 14,3 |
| Non-responder | 0,2 | 12 | 7 | Crash dag 16,7 |
| Controle (geen therapie) | — | 798 | 624 | Voltooid · 498 op dag 28 |

## Wat deze mislukte ronde me leerde

- De groeikalibratie was fout. De controle kromp van 1.173 naar 498 cellen (−3,06%/dag), terwijl hij met +0,33%/dag had moeten groeien. De oorzaak: de fenotype-functie schaalt de celdeling met oncoproteïne × zuurstoffactor, waardoor de effectieve deling op ~0,81× de nominale uitkwam. Een controle die vanzelf krimpt, maakt de tumor kunstmatig kwetsbaar. De immuunresultaten uit deze ronde kan ik daarom niet als kalibratie gebruiken.
- Het model doodt veel te makkelijk. Zelfs de laagste kill-snelheid (0,0028/min, de muiswaarde van één kill per ~6 uur) wiste de tumor in 7 tot 14 dagen vrijwel uit, in beide armen. Op dag 14 zaten alle runs waar ik data van had onder de detectiedrempel. Dat is 100%, terwijl het doel 45% was. Ik moet dus veel lager gaan zitten dan 0,0028/min.

De crashes zelf (std::bad_alloc en segfaults bij maar 556–1.311 cellen, op wisselende tijdstippen) wezen op heap-corruptie. AddressSanitizer vond tot dag 10,5 niets. In de code vond ik wel een verdachte plek: na een kill las het programma opnieuw attached_cells[0], terwijl de stervende doelcel zichzelf al losgemaakt kon hebben. Dan lees je uit een lege lijst. Ik heb dat gefixt. Ronde 2, hierboven, liet zien dat het niet genoeg was.

**Voor ronde 1 heb ik geen score.** Geen enkele immuunrun haalde dag 28. Daarom begon ronde 2 met de groei corrigeren en de kill-sweep naar beneden uitbreiden.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 1, scenario A) en het rondeslogboek; CD8-verhouding uit: [pubmed.ncbi.nlm.nih.gov/37906636](https://pubmed.ncbi.nlm.nih.gov/37906636/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
