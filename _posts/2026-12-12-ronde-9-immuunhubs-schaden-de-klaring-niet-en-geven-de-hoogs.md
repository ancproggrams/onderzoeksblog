---
layout: "post"
title: "Ronde 9: immuunhubs schaden de klaring niet en geven de hoogste score tot nu toe"
date: "2026-12-12 14:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulaties · ronde 9 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

In echte MMRd-tumoren zitten geactiveerde T-cellen niet gelijkmatig verspreid, maar in foci: kleine hotspots waar CXCL10 en CXCL11 de boel aantrekken, zoals Pelka en collega's lieten zien. Mijn model zaaide de influx tot nu toe uniform in een schil rond de tumor. Ronde 9 test of dat uitmaakt. Ik heb 70% en 90% van elke influxstap in vier persistente hubs op de tumorrand geclusterd, met een Gaussische spreiding van 50 micrometer, verankerd aan de buurtdefinitie van 100 micrometer uit dat onderzoek. De totale influx bleef exact gelijk. Acht sweep-runs plus controle, gedraaid op 12 december, direct na Ronde 8 onder het permanente mandaat.

Eerlijk over de aannames: niemand publiceert welke fractie van de CD8-cellen in hubs zit of hoeveel hubs er per tumorgebied zijn. Hubfractie en aantal zijn schattingen, geen metingen. De implementatie heb ik wel gevalideerd: met hubfractie 0 reproduceert het model de oude baseline exact, en een testrun zaaide 73,8% van de cellen in de hubs bij een ingestelde 70%.

De controle haalde de gate direct, verdubbelingstijd 220 dagen. Alle 9 runs haalden de volle 28 dagen zonder crash. Hubfractie 0,7 scoorde 63,6 en hubfractie 0,9 scoorde 68,6. Dat is de hoogste rondescore tot nu toe, 4,7 punten boven Ronde 3. Maar vooraf lag de lat voor een betekenisvolle verbetering op plus 5 punten, dus 68,9, en daar zit ik net onder. Eerlijker nog: de immuuncomponent van hubfractie 0,9 is gelijk aan die van Ronde 3. Het scoreverschil komt grotendeels uit de kleine aftrek van deze controle. Wie alleen naar de score kijkt, overschat wat hier gebeurde.

De aantallen zelf zijn wel interessant. Clustering schaadt de klaring niet en lijkt de timing licht te helpen: responder-runs met hubfractie 0,9 zitten op dag 14 op 52 en 50 cellen, onder de uniforme baseline van 55 tot 82. Het verwachte nadeel, onbereikte tumorzones tussen de hubs, treedt in dit domein niet op. Met vier hubs op de rand en 28 dagen migratie is de dekking kennelijk voldoende. En waar zit de resttumor op dag 28? Vrijwel volledig in de buitenste schil, verder dan 150 micrometer van het centrum. Het centrum wordt in alle runs volledig opgeruimd. De overlevende cellen zijn dus geen verborgen kern, maar cellen aan de rand, vermoedelijk naar buiten gesleept of daar ontsnapt.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), midden de composietscore per conditie, rechts de resttumor op dag 28 per radiale schil. Hubfractie 0,9 scoort 68,6, maar geen run haalt 0 cellen en de resttumor zit aan de rand.*

*Beschrijving van de grafiek: Grafiek van Ronde 9, hub-seeding met vier immuunhubs op de tumorrand. Links: levende tumorcellen per run over 28 dagen op log-schaal bij hubfractie 0,7 en 0,9, responder en non-responder met twee zaden, plus de controle zonder therapie; alle therapielijnen komen onder de detectiedrempel van 117 cellen, maar geen enkele haalt 0. Midden: composietscore per conditie, 63,6 bij hubfractie 0,7 en 68,6 bij hubfractie 0,9, de hoogste score tot nu toe. Rechts: resttumor op dag 28 per radiale schil; de overlevende cellen zitten vrijwel volledig in de buitenste schil, verder dan 150 micrometer van het centrum.*

Het eliminatieprobleem blijft ook hier: pCR-analogon 0%, beste eindstand 4 cellen. Hub-seeding alleen levert de laatste cellen niet. Maar het model mag voortaan met hubs rekenen zonder dat de klaring instort, en dat maakt de ruimtelijke organisatie realistischer dan uniform zaaien.

Zoals altijd: speelgoedmodel, illustratieve parameters, geen klinisch bewijs.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 9, scenario A (NICHE-2)) en het rondeslogboek
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
