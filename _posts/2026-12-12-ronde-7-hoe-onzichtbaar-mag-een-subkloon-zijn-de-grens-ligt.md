---
layout: "post"
title: "Ronde 7: hoe onzichtbaar mag een subkloon zijn? De grens ligt tussen factor 0,5 en 0,8"
date: "2026-12-12 12:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 7 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Ronde 6 liet zien dat een volledig onzichtbare subkloon de klaring breekt, zelfs als hij maar 10% van de tumor is. De logische vervolgvraag: hoe slecht herkenbaar mag een subkloon dan wél zijn? In Ronde 7 heb ik de fractie vast op 10% gezet en alleen de immunogeniciteitsfactor gevarieerd: 0,35, 0,5 en 0,8. Twaalf sweep-runs, responder en non-responder, twee zaden per conditie, plus een controle. Baseline en vaste score ongewijzigd.

De controle haalde de groeigate met een verdubbelingstijd van 193 dagen, dicht bij het doel van 211. Alle 13 runs haalden de volle 28 dagen zonder crash. De scores: factor 0,35 scoorde 32,9, factor 0,5 scoorde 32,9 en factor 0,8 scoorde 62,6.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), midden de composietscore per conditie, rechts de samenstelling van de dag-28-staart per run. Bij factor 0,35 en 0,5 blijft het escape; bij factor 0,8 herstelt baseline-achtig gedrag, maar geen run haalt 0 cellen.*

*Beschrijving van de grafiek: Grafiek van Ronde 7, factor-sweep bij een subkloonfractie van 10%. Links: levende tumorcellen per run over 28 dagen op log-schaal; bij factor 0,35 en 0,5 blijven de lijnen boven de detectiedrempel van 117 cellen hangen, bij factor 0,8 dalen ze naar 8 tot 20 cellen, maar niet tot 0. Midden: composietscore per conditie, 32,9 bij factor 0,35, 32,9 bij factor 0,5 en 62,6 bij factor 0,8, net onder de Ronde 3-score van 63,9. Rechts: samenstelling van de staart op dag 28 per run; bij factor 0,35 en 0,5 bestaat de staart van 144 tot 417 cellen vrijwel volledig uit de laag-immunogene subkloon, bij factor 0,8 is de staart klein.*

De overgang is scherp. Bij factor 0,35 en 0,5 blijft het escape: staarten van 144 tot 417 cellen op dag 28, voor 90 tot 98% subkloon, en de ctDNA-klaring blijft 0% op dag 14 én dag 28, tegen doelen van 45% en 82% uit NICHE-2. Bij factor 0,8 herstelt baseline-achtig gedrag: staarten van 8 tot 20 cellen, klaring 25% op dag 14 en 100% op dag 28, en de subkloon wordt vrijwel even ver opgeruimd als de hoofdpopulatie.

Wat ik ervan leer: milde heterogeniteit, een subkloon die 20% minder goed herkend wordt, is in dit model verenigbaar met de NICHE-2-timing. Een subkloon die half zo goed of slechter herkend wordt, is dat bij een fractie van 10% niet. Samen trekken Ronde 6 en 7 dus een grens aan hoe onzichtbaar een subpopulatie mag zijn in een tumor die in 28 dagen vrijwel volledig klaart.

Eerlijke kanttekeningen, twee. De scherpte van de overgang komt deels door de harde herkenningsdrempel van 0,5 in het model; echte herkenning is geleidelijker, dus die grens is een modelartefact, geen natuurwet. En het eliminatieprobleem blijft overal bestaan: het pCR-analogon is 0% tegenover een doel van 68%. Kill, hechting, influx en nu subklonen lossen de laatste cellen niet op. De volgende voorgestelde stap is hub-seeding: de influx van CD8-cellen ruimtelijk clusteren in immuunhubs, zoals die in MMRd-tumoren worden waargenomen, en testen of ruimtelijke organisatie de late eliminatie levert die de andere knoppen niet leverden.

Zoals altijd: speelgoedmodel, illustratieve parameters, geen klinisch bewijs en geen bewijs voor of tegen een behandeling.

Heb je extra informatie, een dataset die ik gemist heb, of zie je een fout in mijn cijfers? Mail me op onderzoek@marcrene.com.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 7, scenario A) en het rondeslogboek; ijkpunten uit NICHE-2: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
