---
layout: "post"
title: "Ronde 4: kill 0,001 blijft het optimum, maar de laatste cellen blijven"
date: "2026-12-12 09:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 4 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

In Ronde 3 was kill 0,001 per minuut het beste niveau, maar elke run draaide met maar één zaad. Eén zaad bleek eerder al te weinig: dezelfde configuratie gaf in twee herhalingen op dag 7 al 9 tegen 267 cellen. In Ronde 4 heb ik daarom verfijnd rond dat optimum (0,0007, 0,001 en 0,0015 per minuut) met twee zaden per run. Twaalf sweep-runs plus controle, alle 13 haalden de volle 28 dagen zonder crash.

De controle vroeg nog wel wat werk. De eerste poging groeide te snel, met een verdubbelingstijd van 85 dagen, buiten de gate van 120 tot 400 dagen. Na een kleine bijstelling van de celcyclus (0,000160 naar 0,000158 per minuut, op basis van vijf controlemetingen) haalde de tweede controle de gate wel: 287 dagen.

De scores: 0,0007 scoorde 55,6, 0,001 scoorde 60,6 en 0,0015 scoorde 52,3. Kill 0,001 is dus opnieuw het optimum. Lager is te traag op dag 14, hoger is te snel. Het ctDNA-patroon wordt netjes ingesloten. Maar de rondescore van 60,6 is lager dan de 63,9 van Ronde 3, en dat verschil komt alleen uit de controle: die groeide deze keer iets verder van het doel van 211 dagen af. De immuuncomponent bij 0,001 is exact gelijk aan Ronde 3.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), rechts de score per kill-niveau. Kill 0,001/min blijft het optimum, maar geen enkele run eindigt op 0 cellen.*

*Beschrijving van de grafiek: Grafiek van Ronde 4. Links: levende tumorcellen per run over 28 dagen op log-schaal, voor kill 0,0007, 0,001 en 0,0015 per minuut, telkens responder en non-responder met twee zaden; alle lijnen blijven boven 0 cellen hangen. Rechts: composietscore per kill-niveau, 55,6 bij 0,0007, 60,6 bij 0,001 en 52,3 bij 0,0015, onder de Ronde 3-score van 63,9.*

Het echte nieuws zit in de staart. Het pCR-analogon blijft 0% op elk kill-niveau. Geen enkele run haalt 0 cellen op dag 28. De beste eindstand is 3 cellen en de staart van 3 tot 26 cellen wordt niet kleiner als ik de kill-snelheid verhoog. De laatste cellen worden dus niet begrensd door hoe snel een immuuncel doodt, maar door iets anders: bereikbaarheid, hechting, de timing van de influx, of gewoon de staart van het toeval in dit model.

Dit is de eerste ronde zonder betekenisvolle verbetering. De stopregel vraagt om twee rondes op rij, dus er komt nog een ronde. Die gaat niet over kill, maar over hechting en influx: de twee knoppen die bepalen of een immuuncel de laatste tumorcellen überhaupt bereikt.

Zoals altijd: speelgoedmodel, illustratieve parameters, geen klinisch bewijs.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 4, scenario A) en het rondeslogboek; ijkpunten uit NICHE-2: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
