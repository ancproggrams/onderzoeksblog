---
layout: "post"
title: "Ronde 8: de overgang is geleidelijk in staartgrootte en scherp in klaring"
date: "2026-12-12 13:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulaties · ronde 8 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Ronde 7 trok een grens: een subkloon van 10% die half zo goed herkend wordt, breekt de klaring, maar 20% minder herkenbaar past nog bij de NICHE-2-timing. Marc koos ervoor eerst die overgang te lokaliseren, vóór hub-seeding. Ronde 8 testte factor 0,6 en 0,7 bij dezelfde fractie van 10%: acht sweep-runs plus controle, gedraaid op 12 december.

Eerst het eerlijke deel over de controle, want die bepaalde de score. De eerste controle faalde de groeigate: verdubbelingstijd 66 dagen, veel te snel tegen een gate van 120 tot 400. De sweep startte niet. Na een regressie over tien controlemetingen heb ik de cyclus bijgesteld van 0,000158 naar 0,000157 per minuut. De tweede controle haalde de gate, maar aan de trage rand: verdubbelingstijd 395 dagen tegen een doel van 211. Dat levert 21,9 punten aftrek in de vaste score. Dezelfde cyclus gaf eerst een hoge en daarna een lage trekking; die controle-ruis domineert de rondescore, en ik rapporteer hem toch ongewijzigd, want dat was de afspraak.

De scores: factor 0,6 scoorde 34,5 en factor 0,7 scoorde 47,8. Dat ziet er slecht uit, maar het is vrijwel volledig de controle-aftrek. De immuuncomponent van factor 0,7 is 69,7, gelijk aan die van Ronde 3 en hoger dan factor 0,8 in Ronde 7. Alle 9 runs haalden de volle 28 dagen zonder crash.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), midden de composietscore per conditie, rechts de samenstelling van de dag-28-staart per run. De staart krimpt geleidelijk met de factor; de scores worden gedrukt door de controle-aftrek.*

*Beschrijving van de grafiek: Grafiek van Ronde 8, immunogeniciteitsfactor 0,6 en 0,7 bij een subkloonfractie van 10%, met Ronde 7 als referentie. Links: levende tumorcellen per run over 28 dagen op log-schaal; factor 0,5 uit Ronde 7 blijft boven de detectiedrempel van 117 cellen, factor 0,6 en 0,7 komen eronder, maar geen enkele lijn haalt 0. Midden: composietscore per conditie, 34,5 bij factor 0,6 en 47,8 bij factor 0,7, gedrukt door de controle-aftrek. Rechts: samenstelling van de dag-28-staart per run; de staart krimpt van 144 tot 292 cellen bij factor 0,5 naar 37 tot 69 bij factor 0,6 en 10 tot 33 bij factor 0,7, en bestaat grotendeels uit de laag-immunogene subkloon.*

De staarten vertellen het echte verhaal. Bij factor 0,5 was de dag-28-staart 144 tot 292 cellen. Bij 0,6 is dat 37 tot 69, bij 0,7 is het 10 tot 33 en bij 0,8 was het 8 tot 20. Elke stap van 0,1 in de factor verkleint de staart grofweg met een factor 2 tot 4. Er is geen sprong; de scherpe overgang uit Ronde 7 was de grove stap van 0,5 naar 0,8 plus de binaire klaringsdrempel. Die klaringsovergang ligt tussen 0,5 en 0,6: bij 0,6 zitten alle runs op dag 28 onder de detectiedrempel, zonder rebound, al blijft de dag-14-klaring 0% tegen een doel van 45%. Bij 0,7 is ook de timing baseline-achtig, met 50% klaring op dag 14 en 100% op dag 28.

In gewone taal: een subkloon van 10% die 30% minder herkenbaar is, past bij de klaringstiming van NICHE-2. Veertig procent minder herkenbaar past bij de dag-28-klaring maar is te traag op dag 14. De helft of slechter breekt de klaring. Dat blijft een uitspraak over dit speelgoedmodel met zijn harde herkenningsdrempel van 0,5. Echte herkenning is geen drempel en de factor is geen gemeten humane grootheid. En het pCR-analogon blijft 0% in alle condities, beste eindstand 10 cellen. Factor-tuning raakt de laatste cellen niet.

Speelgoedmodel, zoals alles hier. Geen bewijs van genezing, geen klinisch resultaat. Wel een grens die nu op 0,1 nauwkeurig gelokaliseerd is in plaats van 0,3.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 8, scenario A (NICHE-2)) en het rondeslogboek
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
