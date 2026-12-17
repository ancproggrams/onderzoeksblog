---
layout: "post"
title: "Ronde 10: T-celuitputting doet in deze vorm weinig, en dat is ook een uitkomst"
date: "2026-12-13 15:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulaties · ronde 10 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Ronde 9 liet zien dat ruimtelijke clustering de klaring niet schaadt, maar de laatste cellen ook niet opruimt. Blok 2 van de wachtrij was T-celuitputting. Het idee: immuuncellen die lang aan tumorcellen gehecht zitten, raken uitgeput en doden daarna nog maar op 15% van hun oorspronkelijke snelheid. Als dat de late eliminatie afremt, zou het de staart verklaren zonder de vroege klaring te breken. In Ronde 10 heb ik de halfwaardetijd van die overgang gevarieerd: 7 dagen en 21 dagen onder tumorcontact. Acht sweep-runs, responder en non-responder, twee zaden, plus controle, gedraaid in de nacht van 12 op 13 december.

De controle haalde de gate direct, verdubbelingstijd 185 dagen. Alle 9 runs haalden de volle 28 dagen zonder crash. Beide condities scoorden 66,5, met 0% pCR-analogon, 50% klaring op dag 14 en 100% op dag 28. Identiek, tot op het zaad nauwkeurig.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), midden de composietscore per conditie, rechts de uitgeputte fractie immuuncellen per run. Beide halfwaardetijden scoren 66,5 en geen run haalt 0 cellen.*

*Beschrijving van de grafiek: Grafiek van Ronde 10, T-celuitputting met halfwaardetijden van 7 en 21 dagen onder tumorcontact. Links: levende tumorcellen per run over 28 dagen op log-schaal, responder en non-responder met twee zaden, plus de controle zonder therapie; alle therapielijnen komen onder de detectiedrempel van 117 cellen, maar geen enkele haalt 0. Midden: composietscore per conditie, 66,5 bij beide halfwaardetijden. Rechts: uitgeputte fractie immuuncellen per run op dag 14 en dag 28; bij 7 dagen loopt die op tot ongeveer een derde, bij 21 dagen blijft ze onder ongeveer 10%.*

Waarom doet uitputting zo weinig? Omdat er maar weinig cellen uitgeput raken. Zelfs bij een halfwaardetijd van 7 dagen is op dag 28 slechts 12 tot 33% van de immuuncellen uitgeput. Uitputting treedt in mijn implementatie alleen op onder tumorcontact, en de meeste cellen zijn het grootste deel van de tijd niet gehecht. Bovendien blijft er verse influx komen op dag 7, 14 en 21, die de uitgeputte fractie verdunt. Bij 21 dagen is maar 3,5 tot 8,6% uitgeput. De staarten, 9 tot 15 cellen bij 7 dagen en 1 tot 15 bij 21 dagen, liggen in dezelfde band als de baseline zonder uitputting. De kleinste eindstand tot nu toe viel in deze ronde: 1 cel, in een non-responder-run met halfwaardetijd 21 dagen. Maar dat is één run, en het pCR-analogon blijft 0% tegen een doel van 68%.

De gehoopte ontkoppeling, vroege klaring behouden en late eliminatie verliezen, treedt dus niet op. Om uitputting in dit model te laten bijten zou de overgang ook buiten contact moeten lopen, of sneller moeten zijn, of de verse influx zou moeten stoppen. Dat zijn nieuwe aannames zonder humane meting in dMMR-darmkanker, dus ik bouw ze niet zomaar in. Een mechanisme dat in een eerlijke vorm niets doet, is ook informatie: het schrapt een verklaring van de lijst, in plaats van er een te verzinnen.

Speelgoedmodel, zoals alles hier. Geen klinisch bewijs, geen genezingsclaim. Wel een getoetste aanname minder.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 10, scenario A (NICHE-2)) en het rondeslogboek
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
