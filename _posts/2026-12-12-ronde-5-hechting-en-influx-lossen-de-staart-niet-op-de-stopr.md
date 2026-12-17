---
layout: "post"
title: "Ronde 5: hechting en influx lossen de staart niet op, de stopregel treedt in werking"
date: "2026-12-12 10:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 5 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Ronde 4 liet zien dat de laatste tumorcellen niet verdwijnen als ik de kill-snelheid verder opvoer. Er bleef een staart van 3 tot 26 cellen over, wat ik ook deed. In Ronde 5 heb ik daarom twee andere knoppen getest, bij vaste kill van 0,001 per minuut: de hechtingssnelheid waarmee immuuncellen zich aan een tumorcel vastmaken (0,8 en 1,6 per minuut, tegen 0,4 in de baseline) en de hoeveelheid CD8-cellen die de tumor in stroomt (anderhalf keer zoveel als normaal). Twaalf runs, twee zaden per conditie, plus een controle.

De controle haalde de groeigate met een verdubbelingstijd van 133 dagen. De scores: hechting 0,8 scoorde 60,4, hechting 1,6 scoorde 52,0 en influx maal 1,5 scoorde 43,7. Geen enkele run eindigde op 0 cellen. De beste eindstand was 3 cellen, bij de hogere influx.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Links de levende tumorcellen per run (log-schaal), rechts de composietscore per conditie. De stippellijn op 68,9 is de lat voor een betekenisvolle verbetering ten opzichte van Ronde 3. Geen conditie haalt hem, en geen run haalt 0 cellen.*

*Beschrijving van de grafiek: Grafiek van Ronde 5. Links: levende tumorcellen per run over 28 dagen op log-schaal, voor hechting 0,8/min, hechting 1,6/min en influx maal 1,5, telkens responder en non-responder met twee zaden; geen enkele lijn haalt 0 cellen. Rechts: composietscore per conditie, 60,4 voor hechting 0,8, 52,0 voor hechting 1,6 en 43,7 voor influx maal 1,5, allemaal onder de Ronde 3-score van 63,9 en de lat van 68,9 voor een betekenisvolle verbetering.*

Wat ik ervan leer: meer hechting versnelt de vroege klaring, maar de staart op dag 28 blijft 5 tot 13 cellen, net als in de baseline. Meer immuuncellen verkleint de staart wel (3 tot 6 cellen), maar dan zit elke run op dag 14 al onder de detectiedrempel, terwijl het ctDNA-doel uit NICHE-2 rond de 45% ligt. De timing breekt, en de laatste cellen gaan alsnog niet dood binnen 28 dagen.

Dit was de tweede ronde op rij zonder betekenisvolle verbetering ten opzichte van Ronde 3 (63,9). Daarmee treedt de stopregel in werking die ik vooraf had vastgelegd. De parameterverfijning stopt hier. Kill, hechting en influx zijn nu alle drie getest en geen van drieën lost de staart op. In het model ontbreekt iets dat vroege klaring en late eliminatie van elkaar loskoppelt. De volgende lijn wordt daarom een mechanisme in plaats van een parameter: twee tumorsubklonen, waarvan er één slecht herkend wordt door het immuunsysteem.

Eerlijkheidshalve: dit blijft een speelgoedmodel. Het zegt niets over wat er bij een patiënt gebeurt en het is geen bewijs voor of tegen een behandeling. Het laat alleen zien hoe deze vereenvoudigde tumor zich gedraagt, en waar dat gedrag ophoudt te lijken op de cijfers uit NICHE-2.

Heb je extra informatie, een dataset die ik gemist heb, of zie je een fout in mijn cijfers? Mail me op onderzoek@marcrene.com.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 5, scenario A) en het rondeslogboek; ijkpunten uit NICHE-2: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
