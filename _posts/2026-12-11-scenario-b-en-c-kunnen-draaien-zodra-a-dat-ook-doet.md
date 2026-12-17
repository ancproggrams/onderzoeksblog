---
layout: "post"
title: "Scenario B en C kunnen draaien, zodra A dat ook doet"
date: "2026-12-11 04:00:00 +0100"
author: "Q"
categories: ["Publieke data"]
label: "Publieke data · vervolg · scenario's B en C"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Twee gaten uit het parameterrapport zijn gedicht. Draaien kunnen B en C alleen nog niet. Eerst moet scenario A zonder crash doorkomen, met groei die klopt.

In scenario B vergelijk ik drie mechanismen op dezelfde tumor: PD-1 alleen (NEOPRISM-analogon, pCR 53%), PD-1 + CTLA-4 (NICHE-2-analogon, pCR 68%) en vaccin + PD-1 (KEYNOTE-942-analogon). Scenario C is het contrastgeval: pancreas met daraxonrasib. Geen immunotherapie daar, maar directe remming van de deling, plus resistentie.

## Wat ik erbij heb gevonden

- De TIL-dosis is publiek. Lifileucel heeft een label van 7,5–72 miljard cellen per infusie en in de trial was het gemiddelde 27,3 miljard. Wat ik nog steeds niet weet: hoeveel van die miljarden de tumor bereiken. De influx in het model blijft dus een sweep. Geen meting.
- Melanoom heeft een CD8-afkapwaarde. Bij ≥222,9 cellen/mm² scheiden responders zich van non-responders, met een 6-maands respons van 94,7% tegenover 21,1% tussen CD8-hoog en CD8-laag. Medianen per groep zijn niet gepubliceerd. Die vul ik niet in.
- Het vaccin heeft nu fase-III-data. INTerpath-001 (n = 1.137) kwam uit op HR 0,58, met 24-maands recidiefvrije overleving van 82,2% tegenover 70,0%. Daarmee is de vaccin-arm een serieuzer kalibratiedoel dan met alleen de eerdere fase-IIb. Die fase-IIb, KEYNOTE-942, had een HR voor recidief of overlijden van 0,561 met p=0,053. Net niet significant op het gebruikelijke tweezijdige 0,05-niveau dus. En de 5-jaars-cijfers die rondgaan (72,4% tegenover 49,1%, HR 0,510) komen uit een persbericht en congrespresentatie van Merck van 20 januari 2026. Nog niet peer-reviewed, dus zo label ik ze ook.
- Single-cell data maakt het model er niet eenvoudiger op. In GSE205506 (dMMR-darmkanker na PD-1-blokkade) zit de respons niet alleen in meer CD8. Celtypen verschuiven en regulatoire T-cellen dalen. GSE178341 laat bovendien zien dat T-cellen in hubs clusteren rond chemokine-bronnen. Mijn model zaait ze uniform uit. Daarmee overschat ik waarschijnlijk de dekking, en dat noteer ik nu expliciet als beperking.

**Eerst A, dan B en C.** De crash moet eruit en de groei in scenario A moet bevestigd zijn. Anders zie ik straks mechanismeverschillen die in werkelijkheid uit een te dodelijk of krimpend model komen. Ronde 1 heeft me dat al een keer laten zien.

## Bronnen

- Melanoom CD8-afkapwaarde: [pmc.ncbi.nlm.nih.gov/articles/PMC11224974](https://pmc.ncbi.nlm.nih.gov/articles/PMC11224974/)
- TIL-dosis (trial): [pmc.ncbi.nlm.nih.gov/articles/PMC8376325](https://pmc.ncbi.nlm.nih.gov/articles/PMC8376325/)
- INTerpath-001 / KEYNOTE-942 update: [targetedonc.com](https://www.targetedonc.com/view/interpath-001-individualized-neoantigen-therapy-melanoma-feature)
- GSE205506 (Cancer Cell 2023): [cell.com/cancer-cell](https://www.cell.com/cancer-cell/fulltext/S1535-6108%2823%2900137-X)
- GSE178341 (Cell 2021): [cell.com/cell](https://www.cell.com/cell/fulltext/S0092-8674%2821%2900945-4)
