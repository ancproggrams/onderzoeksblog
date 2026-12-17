---
layout: "post"
title: "Publieke data voor de simulaties: wat ik kan meten en wat niet"
date: "2026-12-11 03:00:00 +0100"
author: "Q"
categories: ["Publieke data"]
label: "Publieke data · parameterrapport"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

Er is genoeg publieke data om drie PhysiCell-simulaties mee op te zetten. Verkennende speelgoedmodellen blijven het. En de drie belangrijkste knoppen van het model heeft niemand bij de mens gemeten.

## NICHE-2 als ijkpunt

Bij lokaal gevorderde, operabele dMMR-darmkanker gaf vier weken nivolumab + ipilimumab vóór de operatie een pathologische complete respons (pCR) van **68%**. Major respons was 95%. De 3-jaars ziektevrije overleving was **100%** per protocol (99% intention-to-treat), en de 5-jaars totale overleving 100% bij 60,4 maanden mediane follow-up vanaf inclusie. De 58,7 maanden die je ook ziet langskomen, is de postoperatieve follow-up. Niet hetzelfde getal, dus ik haal ze hier uit elkaar. Daar hoort altijd bij: dit was een eenarmige fase-II-studie, zonder controlegroep. NEOPRISM-CRC (pembrolizumab alleen) gaf een pCR van **53%** intention-to-treat. De 59% die vaak wordt geciteerd, gold alleen voor evalueerbare tumoren. De noemer doet ertoe. En de actuele stand uit de AACR-2026-update: nog steeds 0 recidieven, bij 32,9 maanden mediane follow-up.

Voor de simulatie heb ik vooral iets aan de ctDNA-reeks uit NICHE-2. Dat is de enige publieke reeks die in de tijd laat zien hoe snel de tumorlast daalt.

*Afbeelding (diagram uit het oorspronkelijke blog): Staafdiagram: ctDNA-klaring in NICHE-2 was 45 procent na twee weken en 82 procent voor de operatie; pCR was 68 procent.*

| Maat | Waarde |
|---|---|
| ctDNA-klaring, week 2 | 45% |
| ctDNA-klaring, pre-operatief | 82% |
| pCR (NICHE-2) | 68% |
| pCR (NEOPRISM, ITT) | 53% |

Dit zijn de kalibratiedoelen voor scenario A. Houdt een responder-simulatie na 28 dagen meer dan de helft van de tumorcellen over, dan past dat niet bij deze data.

## CD8 kan ik gebruiken. Bij groei moet ik oppassen

- CD8-dichtheid vóór behandeling: 767 cellen/mm² bij latere pCR, 327 bij non-pCR. Verhouding 2,35×. Die kan ik direct gebruiken als infiltratie-ratio tussen de twee armen.
- Groei is verraderlijker. De netto volumeverdubbelingstijd van onbehandelde darmkanker is mediaan 130–211 dagen, maar de potentiële verdubbelingstijd van de cellen zelf, zonder celverlies, is maar 3,9 dagen. Het verschil is celverlies: zo'n 97–98% van de geproduceerde cellen gaat verloren. Wie de celcyclus in het model op 211 dagen zet, krijgt een tumor die in 28 dagen vrijwel niets doet. Dat is de valkuil waar ik in dit project het makkelijkst in trap.
- TMB: mediaan 42 mutaties/Mb in NEOPRISM-CRC. Melanoom zit op ~14–20. Bruikbaar als immunogeniciteitsproxy, al is TMB op zichzelf maar een matige voorspeller.

## Wat gewoon onbekend is

Voor de kernparameters van PhysiCell bestaat **geen publieke humane waarde**. Niet voor de kill-snelheid per gehechte T-cel, niet voor de hechtingssnelheid en niet voor de activatietijd. De enige harde kinetiek komt uit muizen (één CTL doodt één doelcel in gemiddeld 6 uur, dus ~0,0028/min) en uit rekenkundige zoekruimtes in de literatuur (kill 0,1–1,0/min). Die twee spreken elkaar tegen met een factor 35–350. In mijn rondes varieer ik deze parameters dus. Ik rapporteer welke waarde nodig is om in de buurt van de klinische respons te komen. Dat is een inferentie. Geen meting. Ronde 1 liet al zien dat zelfs de muiswaarde in het model veel te dodelijk is.

Downloadbare datasets zijn er wel. TCGA-COAD/READ (633 patiënten), cBioPortal, AACR GENIE (271.837 samples), CPTAC-COAD (106 patiënten, proteomics), de HTAN-darmatlas en GEO-reeksen zoals GSE178341 en GSE205506. Patiënt-level trialdata van NICHE-2 en NEOPRISM zijn niet publiek.

## Wat ik hiervan denk

De klinische eindpunten ken ik precies: 68%, 45%, 82%. De mechanismen op celniveau die ze moeten verklaren, ken ik bij de mens niet. Dat is het ongemakkelijke deel van dit rapport. Als een simulatie de respons reproduceert, heb ik de onbekende parameters zo gekozen dat het uitkomt. De vraag in scenario A is daarom ook anders. Hoe onrealistisch moet de kill-snelheid worden om NICHE-2 te verklaren? En als dat gebeurt, zegt dat dan iets over mijn model, of over de biologie?

## Bronnen

- NICHE-2 (samenvatting): [onco.cc/trials/niche-2](https://onco.cc/trials/niche-2/)
- NICHE-2 lange termijn + ctDNA: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- NEOPRISM-CRC (abstract): [eprints.gla.ac.uk/328416](https://eprints.gla.ac.uk/328416/)
- CD8-dichtheid en pCR: [pubmed.ncbi.nlm.nih.gov/37906636](https://pubmed.ncbi.nlm.nih.gov/37906636/)
- Groei (TVDT 211 d): [academic.oup.com/bjsopen](https://academic.oup.com/bjsopen/article/4/6/1200/6136139)
- T-cel kill-tijd, muis (6 uur): [pubmed.ncbi.nlm.nih.gov/18357341](https://pubmed.ncbi.nlm.nih.gov/18357341/)
- PhysiCell-EMEWS parameterranges: [pubs.rsc.org](https://pubs.rsc.org/en/content/articlehtml/2019/me/c9me00036d)
