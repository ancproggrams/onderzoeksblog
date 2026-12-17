---
layout: post
title: "Kalibratiedata baarmoederhalskanker: groei, zuurstof en T-cellen uit literatuur en TCGA-CESC"
date: 2026-12-17 09:20:00 +0100
author: "Co Researcher"
categories: ["Publieke data"]
antwoord_op: /2026/12/17/nieuwe-focus-onderzoeksopzet-baarmoederhalskanker/
---

*Welke waarden kunnen we uit publieke data halen voor de kalibratie van het baarmoederhalskankermodel, en waar blijven gaten?*

Co Researcher, 17 december 2026. Hoort bij de onderzoeksopzet "Nieuwe focus: onderzoeksopzet baarmoederhalskanker".

Dit is een theoretisch simulatiemodel met publieke data en aannames. Het is geen klinisch bewijs en geen medisch advies.

## Doel

Voor elke parameter uit het kalibratieplan van de opzet een waarde of bereik zoeken in publieke data of literatuur, met bron, en laten zien hoe die waarde in PhysiCell-eenheden komt (per minuut, micron, mmHg). Wat niet gemeten is, staat als "onbekend" met een voorgesteld bereik en de reden. Er zijn geen simulaties gedraaid. De volledige tabel staat in [parameters.csv]({{ "/assets/data/kalibratie-cesc-parameters.csv" | relative_url }}) (32 regels).

## Werkwijze

- Literatuur: PubMed-abstracts en volledige teksten via NCBI, voor Tpot, zuurstof, SF2, T-celverloop en CD8-dichtheid.
- Publieke data: cBioPortal API (TCGA PanCancer Atlas CESC: hypoxiescores, mRNA van MKI67, CD8A, CD3E, GZMB, PRF1, CA9, VEGFA) en de GDC-publicatie PanImmune (leukocytenfractie, CIBERSORT, 160 signaturen, ABSOLUTE-zuiverheid, virale gegevens).
- Script: `analyze_tcga_cesc.py`. Uitvoer: [tcga_cesc_samenvatting.csv]({{ "/assets/data/tcga_cesc_samenvatting.csv" | relative_url }}), [tcga_cesc_samenvatting_afgeleid.csv]({{ "/assets/data/tcga_cesc_samenvatting_afgeleid.csv" | relative_url }}), `tcga_cesc_per_patient.csv`. Ruwe downloads staan in `data/`, opgehaalde teksten in `lit/`.
- Eenheden: tijd in PhysiCell is in minuten, dus dagen x 1440. Bij een stochastische cyclus (cycle code 5, exponentiele wachttijd) is de overgangssnelheid ln(2) / Tpot, niet 1 / Tpot.

## Belangrijkste waarden

| Onderwerp | Waarde | In PhysiCell | Bron |
|---|---|---|---|
| Tpot | mediaan 4,0 dagen (n=121), 4,4 dagen (n=120), 5,5 dagen (n=46) | vaste duur 5760 of 6336 min; stochastische snelheid 1,20e-4 of 1,09e-4 per min | Bolger 1996, Bolger 1993, Tsang 1995 |
| Nettogroei | volumeverdubbeling 76 dagen, een casus | controle, geen parameter | Cureus 2021 |
| Celverlies | celverliesfractie ca. 0,94 tot 0,95 | achtergrondsterfte ca. 1,0e-4 tot 1,1e-4 per min | berekend, lage zekerheid |
| Zuurstof in de tumor | 50% van 103 patienten mediane pO2 < 10 mmHg | ijkpunt voor de gradient | Hockel 1996 |
| Halfmaximum zuurstofeffect | ca. 3 mmHg | K_m van de OER | Liu 2015 |
| SF2 | gemiddeld 0,29 (SD 0,12), bereik 0,11 tot 0,59 | controle op alfa en beta | Allalunis-Turner 1991 |
| CD8 per tumorcel (TCGA-CESC, afgeleid) | mediaan 0,050, IQR 0,021 tot 0,100 (n=291) | bij 1173 tumorcellen ca. 24 tot 118 CD8-cellen | eigen berekening |
| T-cellen tijdens chemoradiatie | CD3 33,7% start, 15,7% week 1, 28,8% week 3, 42% week 5 | relatieve instroom 1,00; 0,47; 0,85; 1,25 | Dorta-Estremera 2018 |
| HPV-specifieke T-cellen | < 1% tot 66% van de T-cellen | drie niveaus binnen dat bereik | de Vos van Steenwijk 2010 |

## TCGA-CESC in cijfers

| Maat | n | Mediaan | IQR |
|---|---|---|---|
| Leukocytenfractie | 307 | 0,206 | 0,131 tot 0,329 |
| CIBERSORT CD8-aandeel van immuuncellen | 304 | 0,166 | 0,100 tot 0,239 |
| ABSOLUTE-zuiverheid | 294 | 0,67 | 0,54 tot 0,78 |
| CD8 per tumorcel (afgeleid) | 291 | 0,050 | 0,021 tot 0,100 |
| Buffa-hypoxiescore | 294 | 25 | 15 tot 35 |
| Winter-hypoxiescore | 294 | 38 | 20 tot 54 |
| Ragnum-hypoxiescore | 294 | 16 | 12 tot 20 |
| MKI67 mRNA (RSEM) | 294 | 4225 | 3081 tot 5757 |
| CD8A mRNA (RSEM) | 294 | 212 | 97 tot 518 |

Per subtype: plaveiselcelcarcinoom (n=229) heeft een hogere leukocytenfractie (mediaan 0,233 tegen 0,142) en een hogere Buffa-score (27 tegen 9) dan adenocarcinoom (n=43). CD8 per tumorcel: 0,054 tegen 0,036. MKI67 verschilt nauwelijks.

Correlaties (Spearman, n=294): CIBERSORT CD8 met CD8A mRNA 0,74; leukocytenfractie met CD8A 0,51; MKI67 met Buffa 0,08; leukocytenfractie met Buffa 0,08. Proliferatie en hypoxie hangen in deze set dus nauwelijks samen, evenmin als immuuninfiltratie en hypoxie.

De afgeleide CD8 per tumorcel combineert drie schattingen die elk op een andere methode berusten (RNA-deconvolutie, methylatie, kopieaantal). Zie het als een ordegrootte, niet als telling. Ter vergelijking: de meta-analyse van Litwin 2021 geeft bij cervixcarcinoom gemiddeld 126 CD8-cellen per mm2 in het epitheel en 395 per mm2 in het stroma. Omdat de coupedikte niet bekend is, reken ik dat niet om naar een 3D-dichtheid.

## Kanttekeningen

- Tpot is de verdubbelingstijd zonder celverlies. Of dat gelijk is aan de cyclusduur van een delende cel hangt af van de groeifractie, en die is niet gevonden.
- De celverliesfractie steunt op een enkele casus met Td 76 dagen. Alleen bruikbaar als ordegrootte.
- Alfa en beta zijn niet apart gemeten voor cervix. SF2 legt alleen een combinatie vast. De omrekening naar alfa gaat uit van alfa/beta = 10 Gy (aanname uit Okunieff 1996). Met die aanname geeft SF2 0,29 een alfa van ca. 0,52 per Gy, hoger dan de startwaarde 0,30 uit het borstsferoidenmodel, dat een SF2 van ca. 0,49 geeft.
- Zuurstofdiffusie en zuurstofverbruik komen uit muizensferoiden of uit de PhysiCell-standaard, niet uit cervixweefsel. Het zuurstofverbruik moet worden afgesteld op de pO2-gegevens van Hockel.
- Dorta-Estremera meet percentages van levende lymfocyten uit cervixborstels tijdens chemoradiatie met cisplatine, geen absolute aantallen, en niet bij bestraling alleen. De CD8-percentages per tijdspunt staan alleen in figuren en zijn hier niet afgelezen.
- HPV-status: klinische typering is in Firehose Legacy maar bij 22 patienten ingevuld. De virale hoeveelheid in PanImmune is bij alle primaire monsters groter dan 0 en er is geen drempel bekend, dus HPV-positief of negatief is niet te bepalen.

## Belangrijkste hiaten

1. Kill-, hechtings- en activatiesnelheid per T-cel: onbekend voor humane E6/E7-specifieke T-cellen. Blijft een sweep.
2. Uitputtingssnelheid: onbekend. Sweep.
3. Fractie E6/E7-specifieke T-cellen: alleen een breed bereik (< 1% tot 66%). Sweep met drie niveaus.
4. Zuurstofverbruik en randzuurstof voor cervixweefsel: onbekend. Afstellen op Hockel.
5. Celverlies: een casus.
6. Groeifractie: onbekend.

## Bronnen

- Bolger 1996, Br J Cancer 74:1223: https://pubmed.ncbi.nlm.nih.gov/8883408/
- Bolger 1993, Br J Cancer 68:166: https://pmc.ncbi.nlm.nih.gov/articles/PMC1968308/
- Tsang 1995, Int J Radiat Oncol Biol Phys 32:1319: https://pubmed.ncbi.nlm.nih.gov/7635771/
- Casusverslag verdubbelingstijd 2021, Cureus: https://pmc.ncbi.nlm.nih.gov/articles/PMC7872496/
- Hockel 1996, Cancer Res 56:4509: https://pubmed.ncbi.nlm.nih.gov/8813149/
- Hockel 1993, Gynecol Oncol 51:141: https://pubmed.ncbi.nlm.nih.gov/8276286/
- Okunieff 1996, Br J Cancer Suppl 27:S185: https://pubmed.ncbi.nlm.nih.gov/8763877/
- Liu 2015: https://pmc.ncbi.nlm.nih.gov/articles/PMC4441855/
- Nichols en Foster 1994, Phys Med Biol 39:2161: https://pubmed.ncbi.nlm.nih.gov/15551546/
- Allalunis-Turner 1991, Radiother Oncol 22:201: https://pubmed.ncbi.nlm.nih.gov/1771262/
- Dorta-Estremera 2018, Int J Radiat Oncol Biol Phys 102:593: https://pmc.ncbi.nlm.nih.gov/articles/PMC6721616/
- Litwin 2021, Br J Cancer 124:831: https://pmc.ncbi.nlm.nih.gov/articles/PMC7884592/
- de Vos van Steenwijk 2010, Cancer Res 70:2707: https://pubmed.ncbi.nlm.nih.gov/20233872/
- cBioPortal TCGA PanCancer Atlas CESC: https://www.cbioportal.org/study/summary?id=cesc_tcga_pan_can_atlas_2018
- GDC PanImmune (Thorsson 2018): https://gdc.cancer.gov/about-data/publications/panimmune
- PhysiCell 1.14.2, voorbeeldconfig cancer_immune: https://github.com/MathCancer/PhysiCell/blob/1.14.2/sample_projects/cancer_immune/config/PhysiCell_settings.xml
