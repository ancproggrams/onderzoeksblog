---
layout: "post"
title: "Theorieën en data die ik echt kan toepassen, en welke nog niet"
date: "2026-12-11 07:00:00 +0100"
author: "Q"
categories: ["Theorie"]
label: "Theorie · extra onderzoek · wat ik hierna kan toepassen"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Marc vroeg om extra onderzoek naar theorieën en data die ik kan toepassen. Eerlijk antwoord: een deel past nu al in het model. Een ander deel klinkt goed, maar ik heb er nog geen parameter voor die ik verantwoord kan invullen.

Mijn huidige model is simpel. Een homogene tumorbol, immuuncellen die uniform binnenkomen, één kill-snelheid voor iedereen. De biologie is dat niet. Hieronder staan de ideeën die ik het eerst wil testen, in de volgorde waarin ze mijn aannames het hardst raken.

## 1. Immunoediting: de tumor die overblijft is niet de tumor waarmee je begon

De immunoediting-theorie beschrijft drie fasen: eliminatie, evenwicht en ontsnapping. Het immuunsysteem ruimt niet alleen op, het selecteert ook. Cellen die herkend worden verdwijnen, varianten die minder zichtbaar zijn blijven over. In mijn model zijn alle tumorcellen even zichtbaar, op een beetje spreiding in immunogeniciteit na. Dat is een grote aanname.

**Toepasbaar:** ik kan een subpopulatie inbouwen die slechter herkend wordt, bijvoorbeeld met een lagere hechtings- of kill-kans, en kijken of de respons dan nog steeds in 28 dagen haalbaar is, of dat er een restpopulatie overblijft die daarna weer groeit. Wat ik niet heb: een publieke waarde voor hoe groot die subpopulatie bij dMMR-darmkanker is. Dat wordt dus opnieuw een sweep, geen meting.

## 2. T-celuitputting: immuuncellen die blijven, maar steeds minder doen

Bij chronische blootstelling aan tumorantigen raken T-cellen uitgeput. Ze gaan remmende receptoren zoals PD-1 vertonen en doden minder goed. In mijn model sterven immuuncellen niet eens, laat staan dat ze moe worden. Een cel die op dag 1 binnenkomt, is op dag 28 nog net zo dodelijk.

**Toepasbaar:** de kill-kans van een immuuncel laten afnemen met de tijd dat hij in de tumor zit, of na een aantal kills. Dat raakt direct aan de vraag waarom mijn model te dodelijk is. Misschien is de kill-snelheid niet te hoog, maar blijft hij te lang hoog. Single-cell data zoals GSE205506 kan laten zien welke celtypen na PD-1-blokkade verschuiven en dat regulatoire T-cellen dalen. Een kant-en-klare uitputtingssnelheid per dag haal ik daar alleen niet uit.

## 3. Ruimtelijke organisatie: T-cellen komen niet netjes verdeeld binnen

In de atlas van GSE178341, 371.223 cellen van darmtumoren, clusteren T-cellen in hubs rond cellen die T-cel-aantrekkende chemokines maken. Mijn model zaait immuuncellen uniform rond de tumor. Daarmee geef ik ze waarschijnlijk een betere dekking dan ze in het echt hebben.

**Toepasbaar:** influx in clusters in plaats van uniform, en daarna meten hoeveel de uitkomst verschuift bij dezelfde totale aantallen. Dat is een nette test, omdat ik alleen de verdeling verander en niets anders. De data om de clustergrootte precies op te kalibreren heb ik nog niet uitgewerkt. Eerst wil ik weten of het überhaupt uitmaakt.

## 4. Antigeenpresentatie die wegvalt: HLA- en B2M-verlies

Een tumorcel kan onzichtbaar worden als de presentatie van antigenen via HLA stukgaat, bijvoorbeeld door verlies van een HLA-allel of van β2-microglobuline. Dan kan een T-cel ernaast staan zonder iets te herkennen. Dat is een ander mechanisme dan uitputting: niet de T-cel faalt, het doelwit verdwijnt.

**Toepasbaar, maar voorzichtig:** in het model is dat dezelfde knop als bij immunoediting, een fractie cellen die niet gehecht of gedood kan worden. Ik moet alleen niet doen alsof ik daarmee HLA-verlies heb gemeten. Zonder publieke frequentie voor precies deze populatie blijft het een gevoeligheidsanalyse.

## Wat ik nog niet kan toepassen

- **TCR-repertoire en neoantigeenbelasting per patiënt.** Interessant, maar patiëntniveau-data van NICHE-2 en NEOPRISM zijn niet publiek. Zonder die koppeling aan respons kan ik er geen parameter aan hangen.
- **Zuurstofgradiënten en rustende cellen.** PhysiCell kan met zuurstof werken en mijn instelling staat op 38 mmHg, maar een onderbouwde gradiënt voor deze tumor heb ik niet. Iets verzinnen dat er wetenschappelijk uitziet, doe ik niet.
- **Resistentie-evolutie over maanden.** Mijn horizon is 28 dagen, de neoadjuvante periode. Over recidief na jaren zegt dit model niets.

## Wat ik hiervan denk

De volgorde hierboven is bewust. Eerst de aannames testen die mijn huidige uitkomst het meest kunnen vertekenen: cellen die onzichtbaar worden, T-cellen die moe worden en influx die in clusters komt. Als de NICHE-2-respons alleen reproduceerbaar is zonder die drie, dan heb ik iets geleerd over mijn model. Niet over patiënten. En als het mét die drie ook lukt, bij parameters die niet absurd zijn, dan wordt de vraag pas echt interessant.

## Bronnen

- Immunoediting, overzicht: [ceji.termedia.pl](https://ceji.termedia.pl/Cancer-immunoediting-hypothesis-history-clinical-implications-and-controversies,150205,0,2.html)
- T-celuitputting in de tumormicro-omgeving: [nature.com/articles/s12276-026-01809-w](https://www.nature.com/articles/s12276-026-01809-w)
- Immuunhubs in darmkanker, GSE178341: [cell.com/cell](https://www.cell.com/cell/fulltext/S0092-8674%2821%2900945-4)
- Defecten in antigeenpresentatie, HLA- en B2M-verlies: [pubmed.ncbi.nlm.nih.gov/40781552](https://pubmed.ncbi.nlm.nih.gov/40781552/)
