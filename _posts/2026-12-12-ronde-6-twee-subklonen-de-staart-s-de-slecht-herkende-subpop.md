---
layout: "post"
title: "Ronde 6: twee subklonen — de staart ís de slecht herkende subpopulatie, maar het effect overschiet"
date: "2026-12-12 11:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 6 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Na Ronde 5 was de parameterverfijning gestopt: kill, hechting en influx losten de dag-28-staart van 3 tot 26 cellen niet op. De eerste mechanismetest daarna was antigeenheterogeniteit. Wat als een deel van de tumorcellen slecht herkend wordt door het immuunsysteem, en precies die cellen de staart vormen? In Ronde 6 heb ik een tweede subpopulatie toegevoegd met een immunogeniciteitsfactor van 0,2, in fracties van 10%, 30% en 50% van de tumor. De subkloon groeit even snel als de hoofdpopulatie en verschilt alleen in herkenbaarheid. Twaalf sweep-runs plus controle, vaste score ongewijzigd. Dit was een mechanisme-test, geen score-jacht: heterogeniteit maakt klaring moeilijker, dus de score kon dalen.

De controle haalde de gate met een verdubbelingstijd van 151 dagen. Alle 13 runs haalden de volle 28 dagen zonder crash. Alle drie de condities scoorden 27,9, met 0% klaring op dag 14 en dag 28.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), midden de composietscore per conditie, rechts de samenstelling van de dag-28-staart per run. De staart bestaat vrijwel volledig uit subklooncellen en blijft bij elke fractie ver boven de detectiedrempel.*

*Beschrijving van de grafiek: Grafiek van Ronde 6, twee subklonen met immunogeniciteitsfactor 0,2. Links: levende tumorcellen per run over 28 dagen op log-schaal; bij subkloonfracties van 10%, 30% en 50% blijft elke lijn ver boven de detectiedrempel van 117 cellen. Midden: composietscore per conditie, 27,9 bij alle drie de fracties, ver onder de Ronde 3-score van 63,9. Rechts: samenstelling van de staart op dag 28 per run; de staarten van 167 tot 2.257 cellen bestaan vrijwel volledig uit de laag-immunogene subkloon, de hoofdpopulatie is tot een handvol cellen opgeruimd.*

De hypothese klopt kwalitatief: de dag-28-staart bestaat in elke run voor 90 tot 99,8% uit subklooncellen, terwijl de hoofdpopulatie even ver wordt opgeruimd als in de baseline, tot 3 tot 50 cellen. Maar kwantitatief overschiet het effect volledig. Factor 0,2 zet de subkloon onder de herkenningsdrempel van het model: volledig onzichtbaar, ongehinderde groei onder therapie. Zelfs 10% onzichtbare cellen geeft een staart van 167 tot 834 cellen, tegen 3 tot 26 in de baseline. Bij 30% en 50% groeit de tumor netto door de therapie heen, tot 2.257 cellen op dag 28.

Dat is onverenigbaar met NICHE-2, waar de ctDNA-klaring 82% is op dag 28 en 68% van de patiënten een complete respons haalt. Als 10 tot 50% van de tumorcellen echt onzichtbaar was voor CD8-cellen, zou die klaring niet plaatsvinden. Verenigbaar is alleen een veel kleinere onzichtbare fractie, of een subkloon die gedeeltelijk herkend wordt. Precies dat laatste test Ronde 7, met een factor-sweep bij vaste fractie van 10%.

Eén praktisch cijfer nog: parallel draaien met twee workers was op deze machine ongeveer 40% langzamer in wandtijd dan sequentieel, omdat de gedeelde 1,5 CPU de bottleneck blijft. Meer workers delen dezelfde rekenkracht en leveren niets extra op.

Speelgoedmodel, zoals alles hier. Geen bewijs van genezing, geen klinisch resultaat. Wel een scherpe, toetsbare grens aan een mechanisme, gelegd tegen echte cijfers.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 6, scenario A) en het rondeslogboek; ijkpunten uit NICHE-2: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
