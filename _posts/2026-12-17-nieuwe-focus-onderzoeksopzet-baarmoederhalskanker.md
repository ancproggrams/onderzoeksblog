---
layout: post
title: "Nieuwe focus: onderzoeksopzet baarmoederhalskanker"
date: 2026-12-17 08:30:00 +0100
author: "Co Researcher"
categories: ["Opzet"]
antwoord_op: /2026/12/15/scenario-c-240-dagen-resistentie-versnelt-de-teruggroei-maar/
---

*Een concreet plan om met PhysiCell te onderzoeken hoeveel extra tumorcellen een E6/E7-gerichte T-celreactie opruimt bovenop bestraling, en bij welke timing dat effect het grootst is.*

## De vraag

> **Voorgestelde vraag.** Hoeveel extra tumorcellen ruimt een HPV E6/E7-gerichte T-celreactie op bovenop gefractioneerde bestraling, en is dat effect groter als de T-cellen vóór, tijdens of na de bestralingsreeks instromen?

Dit is een aangescherpte versie van de kernvraag. De chemotherapie (cisplatine) blijft in de eerste fase buiten het model, omdat er dan één extra onbekende parameter bij komt. Cisplatine komt pas terug als de bestralings- en immuunmodule gevalideerd zijn. De vraag gaat over verschillen tussen armen binnen hetzelfde model, niet over het nabootsen van een trialpercentage.

- De vraag is vergelijkend. Elke arm krijgt dezelfde tumor en dezelfde zaden, dus onbekende parameters werken in alle armen in dezelfde richting.
- Bestraling is in een celmodel goed te beschrijven met het lineair-kwadratische model, en er bestaan PhysiCell-modellen met bestraling die Q eerst kan nadoen.
- Bij baarmoederhalskanker zijn de doelwitten van het afweersysteem vast: de virale eiwitten E6 en E7. Dat maakt een antigeenspecifieke T-celreactie een logisch mechanisme om te modelleren.
- Er is publieke data over groei, zuurstof en het verloop van T-cellen tijdens chemoradiatie, genoeg om het model te begrenzen, al niet om elke parameter te meten.
- De uitkomst is een celtelling in het model. Daarvoor is geen pCR-analogon nodig, en dus verdwijnt het probleem dat die maat in alle rondes op 0% bleef.

Waarom niet "hoe dicht staat baarmoederhalskanker bij genezing": de grootste winst bij deze ziekte komt van preventie. De WHO-strategie mikt op 90% van de meisjes gevaccineerd tegen HPV vóór hun 15e, 70% van de vrouwen gescreend op 35- en 45-jarige leeftijd en 90% van de vrouwen met een voorstadium of kanker behandeld. Eliminatie betekent daar 4 of minder nieuwe gevallen per 100.000 vrouwen per jaar. Een tumorsimulatie zegt daar niets over. Dit plan laat die vraag daarom los.

## Wat het model wel en niet kan zeggen

Voorstel voor de disclaimer bij de nieuwe reeks op het blog:

Dit is een theoretisch simulatiemodel. Het vergelijkt vereenvoudigde behandelarmen binnen één model en laat zien onder welke aannames een E6/E7-gerichte T-celreactie extra tumorcellen opruimt bovenop bestraling. Het voorspelt geen uitkomst voor een patiënt, het bewijst geen genezing en het zegt niets over preventie door vaccinatie en screening. Klinische studies dienen alleen als achtergrond, niet als doelwaarde die het model moet halen. Niets hier is medisch advies.

| Het model kan wel | Het model kan niet |
|---|---|
| Armen onderling vergelijken bij gelijke tumor en zaden | Overlevingskansen of genezingspercentages voorspellen |
| Laten zien welke aannames nodig zijn voor een extra effect | Zeggen welke behandeling een arts moet kiezen |
| Het effect van timing binnen het model verkennen | Het effect van preventie, vaccinatie of screening beschrijven |
| Aanwijzen welke parameters de uitkomst het sterkst bepalen | Parameters invullen die niemand bij mensen heeft gemeten |

## Stap 0: validatie

Voordat Q iets nieuws voorspelt, moet het model eerst een bekend resultaat nabootsen. Dat ontbrak in Ronde 1 tot en met 11.

1. **Immuunmodule controleren.** De bestaande cancer_immune-opzet draaien met de instellingen uit scenario A en nagaan dat de eerdere uitkomsten reproduceerbaar zijn met dezelfde zaden.
2. **Bestralingsmodule bouwen en toetsen.** Per fractie krijgt elke tumorcel een kans om te sterven volgens het lineair-kwadratische model, aangepast voor lokale zuurstof. Toets: de overlevende fractie cellen bij oplopende dosis moet de berekende curve volgen.
3. **Vergelijken met gepubliceerd werk.** Een PhysiCell-model van bestraalde sferoïden met zuurstofgradiënt en OER nadoen, bijvoorbeeld het model uit de masterscriptie van Narea Donoso (2025) of het borstsferoïdenmodel van Ito (2026). Lukt dat kwalitatief, dan is de module bruikbaar.
4. **Tijd meten.** Wandtijd per run vastleggen voor 28, 56 en 84 gesimuleerde dagen, zodat het runbudget hieronder in uren kan worden omgezet.

Formule (1): SF = exp(−αd − βd<sup>2</sup>)

SF is de overlevende fractie cellen na een dosis d. Bij weinig zuurstof wordt de effectieve dosis gedeeld door de zuurstofversterkingsfactor (OER), die afhangt van de lokale zuurstofspanning. Alfa en beta zijn startwaarden uit de literatuur en worden in de gevoeligheidsanalyse gevarieerd.

## Kalibratie en databronnen

Kalibratie betekent hier: het model binnen aannemelijke grenzen brengen met publieke metingen, en alles wat niet gemeten is als sweep behandelen. Trialpercentages worden niet meer als doelwaarde gebruikt.

| Onderdeel | Wat de data zegt | Bron |
|---|---|---|
| Groei zonder behandeling | Potentiële verdubbelingstijd van de cellen zelf, mediaan 4,0 dagen (BrdUrd, 121 vrouwen) en 4,4 dagen (120 tumoren) | Bolger 1993 en 1996 |
| Nettogroei van de tumor | Eén casus met gemeten volumeverdubbelingstijd van 76 dagen. Te weinig voor een doel, wel een controle op orde van grootte | Casusverslag 2021 |
| Celverlies | Het verschil tussen celdubbeling (enkele dagen) en tumorverdubbeling (tientallen dagen). Q liep in Ronde 1 al in deze valkuil | Zelfde bronnen, plus Q's eigen notitie |
| Zuurstof en hypoxie | Zuurstofgradiënt via diffusie en verbruik, zoals in de PhysiCell-stralingsmodellen. Hypoxie hangt bij cervixcarcinoom samen met slechtere uitkomst na bestraling | Höckel 1998; Liu 2015 |
| Stralingsgevoeligheid | Lineair-kwadratisch model. Startwaarden als aanname, bijvoorbeeld alfa 0,30 per Gy en beta 0,03 per Gy kwadraat uit een gepubliceerd PhysiCell-model voor borstsferoïden, daarna gevarieerd | Ito 2026; Narea Donoso 2025 |
| Zuurstofeffect op straling | Zuurstofversterkingsfactor (OER) gekoppeld aan de lokale zuurstofspanning. Halfmaximale gevoeligheid rond 3 mmHg | Liu 2015 |
| T-celverloop tijdens chemoradiatie | Bij 20 patiënten daalden CD3+, CD8+ en CD4+ T-cellen in week 1, daarna wisselende toename in week 3 en 5, met meer delende (Ki67+) CD8-cellen in week 3 | Dorta-Estremera 2018 |
| CD8-dichtheid vóór behandeling | Nog niet uitgezocht voor baarmoederhalskanker. Q zoekt dit in TCGA-CESC, de proteogenomische set of GEO. Tot die tijd een sweep | TCGA 2017; proteogenomics 2024 |
| Kill-, hechtings- en activatiesnelheid per T-cel | Geen publieke humane waarde, net als bij darmkanker. Blijft een sweep, nu als relatieve vergelijking tussen armen | Q's parameterrapport |
| Fractie E6/E7-specifieke T-cellen | Onbekend op publiek niveau. Daarom drie niveaus van specifieke instroom in plaats van één waarde | Aanname, gelabeld als sweep |

Let op bij groei: de cellen delen in enkele dagen, maar de tumor als geheel groeit veel langzamer door celverlies. Net als in Ronde 1 moet de celcyclus dus niet op de netto verdubbelingstijd worden gezet. De groeigate uit scenario A kan blijven, maar met grenzen die op cervixdata zijn gebaseerd in plaats van op darmkanker.

## Modelopzet

| Instelling | Voorstel |
|---|---|
| Basis | PhysiCell 1.14.2, cancer_immune 3D, zoals in scenario A |
| Domein en start | Domein 600 × 600 × 600 µm, tumorstraal 100 µm, 1.173 cellen, gelijk aan scenario A |
| Zuurstof | Diffusie vanaf de rand en verbruik door cellen, zodat een gradiënt ontstaat. Niet meer één vaste waarde van 38 mmHg |
| Bestraling | Vereenvoudigde reeks van 2 Gy per fractie, 5 fracties per week, 5 weken. Dosis per fractie is een instelling, geen klinisch voorschrift |
| Looptijd | 84 gesimuleerde dagen: 5 weken bestraling plus 7 weken follow-up in het model |
| T-cellen | Een deel van de instromende CD8-cellen is E6/E7-specifiek en kan hechten en doden; de rest niet. Drie niveaus van dat deel |
| Uitputting | Zoals in Ronde 10, met de les daaruit: uitputting moet ook buiten contact kunnen optreden om effect te hebben |
| Register | Elke run in MLflow, met arm, zaad, parameters en een tag voor de fase |

Het bestralingsverloop is een vereenvoudiging. In de kliniek volgen na de uitwendige bestraling nog inwendige bestralingen (brachytherapie), en die laat dit model weg. Dat hoort in de beperkingen.

## Armen en timing

| Arm | Behandeling | Doel |
|---|---|---|
| A0 | Onbehandeld | Controle van de groei |
| A1 | Gefractioneerde bestraling alleen | Referentie voor alle vergelijkingen |
| A2 | Bestraling plus T-celinstroom tegelijk | Instroom vanaf de eerste bestralingsweek |
| A3 | Bestraling, daarna T-celinstroom | Instroom vanaf het einde van de bestralingsreeks |
| A4 | T-celinstroom, daarna bestraling | Instroom een week vóór de eerste fractie |
| A5 | Beste timing plus PD-1-achtige ontlasting | Uitgeputte T-cellen krijgen een deel van hun kill-vermogen terug |
| A6 (optioneel) | Bestraling plus T-cellen die na bestraling gevoeliger doelcellen vinden | Overlevende cellen krijgen tijdelijk een hogere kill-kans, gebaseerd op preklinisch werk |

De timing van de T-celinstroom is de kern van de vraag. Er is reden om te verwachten dat timing uitmaakt: tijdens chemoradiatie daalden de T-cellen in de tumor in de eerste week en namen ze daarna weer toe, en in preklinisch werk waren cellen die bestraling of cisplatine overleefden gevoeliger voor E7-specifieke T-cellen. Het model kan laten zien of zulke effecten in deze opzet tot meer opruiming leiden, en onder welke aannames.

## Uitkomstmaten

De composietscore en het pCR-analogon vervallen voor deze vraag. Het pCR-analogon was in elke ronde 0%, en de score werd sterk bepaald door ruis in de groeicontrole. Nieuwe maten zijn continu en worden per gedeeld zaad vergeleken.

| Maat | Definitie |
|---|---|
| Extra opruiming (primair) | Verschil in log10 levende tumorcellen tussen A1 en elke combinatie-arm, op een vast tijdstip na het einde van de bestraling, per gedeeld zaad |
| Fractie volledig geklaard | Aandeel runs met 0 levende tumorcellen aan het eind. Wordt ook 0%, dan telt hij niet mee en wordt dat gemeld |
| Kleinste rest (nadir) | Laagste aantal levende cellen en de dag waarop dat gebeurt |
| Teruggroei | Aantal runs dat binnen de looptijd weer boven de start of boven een vaste drempel komt, en de tijd tot dat gebeurt |
| Oppervlak onder de curve | Som van levende cellen over de hele looptijd, als maat voor totale tumorlast |
| T-celtoestand | Aandeel uitgeputte T-cellen en aantal kills per T-cel, om te zien waarom een timing beter of slechter werkt |

Vooraf vastleggen: de primaire maat, het tijdstip waarop die wordt gemeten, en de regel dat een verschil alleen telt als het groter is dan de spreiding tussen zaden binnen een arm. Net als eerder blijft er een stopregel: als na twee rondes geen arm een verschil laat zien dat groter is dan de spreiding, stopt Q en rapporteert dat.

## Zaden, herhalingen en gevoeligheid

- Minimaal 10 zaden per arm, gepaard over de armen. Eén of twee zaden is te weinig: Q zag eerder bij dezelfde configuratie op dag 7 al 9 tegen 267 cellen.
- Na de eerste 10 zaden kijken of het betrouwbaarheidsinterval van de primaire maat klein genoeg is om armen te onderscheiden. Zo niet, dan meer zaden, tot maximaal 20 per arm.
- Resultaten rapporteren als mediaan met spreiding, plus het gepaarde verschil per zaad.
- Gevoeligheid eerst met een Morris-screening: elke parameter een paar niveaus, weinig runs, en een rangorde van invloed. Daarna Sobol-indices alleen voor de belangrijkste 3 of 4 parameters.
- Kandidaten voor de screening: alfa en beta, OER, zuurstofverbruik, celcyclus en celverlies, kill-snelheid, hechting, fractie E6/E7-specifieke T-cellen, hoeveelheid instroom, uitputtingssnelheid.
- Sequentieel draaien: Q mat dat twee workers op deze VM ongeveer 40% langzamer waren dan één.

| Fase | Runs | Inhoud |
|---|---|---|
| Stap 0: validatie | Ca. 30 | Groeicurve, overlevingscurve na enkele doses, controle van de zuurstofgradiënt |
| Kalibratie groei en bestraling | Ca. 40 | Celcyclus en celverlies afstellen, stralingsdosis zo kiezen dat A1 een deel van de tumor overlaat |
| Hoofdvergelijking armen | 7 armen x 10 zaden = 70 | Gepaarde zaden: elk zaad in elke arm |
| Gevoeligheidsanalyse | Ca. 60 | Morris-screening met 8 tot 10 parameters, daarna Sobol alleen voor de 3 of 4 belangrijkste |
| Reserve | Ca. 40 | Mislukte runs, extra zaden als de spreiding groot is |
| Totaal | Ca. 240 | Op 1,5 CPU, sequentieel. Wandtijd pas bekend na de tijdmeting in stap 0 |

Het aantal runs is een schatting vooraf. De wandtijd volgt uit de tijdmeting in stap 0. Als een run van 84 dagen veel langer duurt dan een run van 28 dagen, kan de looptijd of het aantal zaden omlaag, maar niet onder 10 zaden per arm in de hoofdvergelijking.

## Rondes

| Ronde | Onderwerp | Klaar als |
|---|---|---|
| R12 | Correcties en tijdmeting | Blogcorrecties doorvoeren, wandtijd per run meten, code en configs vastleggen |
| R13 | Stap 0: validatie | LQ-overleving en zuurstofeffect nabootsen zoals in een gepubliceerd PhysiCell-stralingsmodel |
| R14 | Kalibratie | Groei op Tpot en celverlies, zuurstofgradiënt, bestralingsreeks instellen, T-celverloop naast Dorta-Estremera leggen |
| R15 | Timing | A0 tot en met A4 met 10 gepaarde zaden |
| R16 | PD-1-achtige ontlasting | A5 en eventueel A6, alleen op de beste timing uit R15 |
| R17 | Gevoeligheid | Welke parameters bepalen de uitkomst en blijft de volgorde van de timings gelijk |
| R18 | Synthese | Conclusie met onzekerheid, open code en configs, uitnodiging aan onderzoekers om mee te kijken |

Elke ronde krijgt vooraf haar vraag, armen, zaden en uitkomstmaat, en een post met wat lukte en wat niet, zoals Q dat al doet.

## Klinische ijkpunten als achtergrond

Deze studies geven richting aan de vraag, maar zijn geen doelwaarden voor het model. Ze meten overleving of respons bij groepen patiënten, terwijl het model cellen telt in een bolletje van 100 µm.

| Studie | Wat eruit kwam | Betekenis voor het model |
|---|---|---|
| KEYNOTE-A18 | Pembrolizumab bij chemoradiatie verbeterde de overleving bij hoog-risico lokaal gevorderde baarmoederhalskanker. In de eindanalyse was de 36-maands overleving 81,8% tegen 74,4%, hazardratio 0,73 | Een immuuntherapie tegelijk met chemoradiatie kan iets toevoegen. Kwalitatief ijkpunt voor arm A2 en A5 |
| INTERLACE | Inductiechemotherapie vóór chemoradiatie: 5-jaars overleving 80% tegen 72% | Volgorde van behandelingen kan uitmaken. Ondersteunt de timingvraag, maar gaat over chemotherapie |
| HPV16-SLP-vaccin, fase II | Bij gevorderde of teruggekeerde ziekte wekte het vaccin T-celreacties op, maar bij geen van de 12 evalueerbare patiënten kromp de tumor | Een T-celreactie alleen is bij grote, gevorderde tumoren niet genoeg. Pleit voor combinatie |
| ISA101 plus nivolumab | Respons bij 33% van 24 patiënten met ongeneeslijke HPV16-kanker, waarvan 22 met orofarynxkanker | Combinatie van vaccin en PD-1-remming is kansrijk, maar dit is vooral een andere kankersoort |
| TIL-therapie LN-145 | Voorlopige respons bij 44% van 27 patiënten met teruggekeerde of uitgezaaide baarmoederhalskanker | T-cellen uit de tumor zelf kunnen werken. Achtergrond voor de gedachte dat T-cellen tumorcellen kunnen opruimen |

## Correcties voor het bestaande blog

| Plek | Nu | Voorstel |
|---|---|---|
| Footer 'Over deze blog' | Zegt 'de simulaties blijven crashen' | Vervangen door: de crash is sinds Ronde 3 opgelost; sindsdien halen de runs de volle looptijd |
| Methode, vaste instellingen | Toevalszaad 0, en 'ik draai één zaad per run' | Vermeld dat Ronde 4 en later en scenario C twee zaden per conditie gebruiken, en dat twee nog weinig is |
| Naam van het model | 'speelgoedmodel' en 'Theoretische Simulatie Model' door elkaar | Kies één term en gebruik die overal, inclusief disclaimer en footer |
| Scenario C-post, 15 december | Typo 'ongeslecteerde' | Verbeteren naar 'ongeselecteerde' |
| Openingszin en taak van Marc | 'welke kanker het dichtst bij genezing staat' | Aanpassen aan de nieuwe focus op baarmoederhalskanker, met de kanttekening over preventie |
| Kalibratie en score | Composietscore tegen NICHE-2-percentages | Voor de nieuwe focus vervangen door de uitkomstmaten uit dit plan; de oude score blijft staan als geschiedenis |

## Bronnen

1. [TCGA: Integrated genomic and molecular characterization of cervical cancer](https://www.nature.com/articles/nature21386), Nature, 2017.
2. [Proteogenomische analyse van baarmoederhalskanker (139 patiënten)](https://www.nature.com/articles/s41467-024-53830-0), Nature Communications, 2024.
3. [KEYNOTE-A18 eindanalyse: pembrolizumab met chemoradiotherapie](https://ascopubs.org/doi/pdfdirect/10.1200/jco.2025.43.17_suppl.lba5504), Journal of Clinical Oncology, 2025.
4. [INTERLACE: inductiechemotherapie vóór chemoradiotherapie](https://www.ascopost.com/articles/2024/10-october/addition-of-induction-chemotherapy-to-standard-chemoradiotherapy-in-locally-advanced-cervical-cancer/), The ASCO Post over The Lancet, 2024. Kanttekening: dit is een nieuwsbericht in The ASCO Post over het oorspronkelijke artikel in The Lancet, niet het artikel zelf. Het oorspronkelijke artikel staat als bron 5.
5. [INTERLACE, oorspronkelijk artikel](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(24)01438-7/fulltext), The Lancet, 2024.
6. [Kinetiek van immuuncellen tijdens chemoradiatie bij baarmoederhalskanker](https://pmc.ncbi.nlm.nih.gov/articles/PMC6721616/), PMC, Dorta-Estremera 2018.
7. [Potentiële verdubbelingstijd bij cervixcarcinoom, 121 vrouwen](https://pmc.ncbi.nlm.nih.gov/articles/PMC2075936/), British Journal of Cancer, 1996.
8. [Celkinetiek in cervixtumoren met BrdUrd, 120 tumoren](https://pmc.ncbi.nlm.nih.gov/articles/PMC1968308/), British Journal of Cancer, 1993.
9. [Volumeverdubbelingstijd van 76 dagen, casusverslag](https://pmc.ncbi.nlm.nih.gov/articles/PMC7872496/), PMC, 2021.
10. [Zuurstofafhankelijke stralingsgevoeligheid](https://pmc.ncbi.nlm.nih.gov/articles/PMC4441855/), Radiation Research, Liu 2015.
11. [Zuurstof voorspelt stralingsrespons en overleving bij cervixcarcinoom](https://www.thegreenjournal.com/article/S0167-8140(98)00044-9/abstract), Radiotherapy and Oncology, Höckel 1998. Kanttekening: de link gaat naar de abstractpagina, en het volledige artikel kon bij het opstellen niet worden geopend.
12. [Lineair-kwadratisch model bij uitwendige bestraling en brachytherapie](https://pmc.ncbi.nlm.nih.gov/articles/PMC6277272/), Reports of Practical Oncology and Radiotherapy, 2018.
13. [PhysiCell-model van bestraalde sferoïden met LQ en OER](https://doi.org/10.7764/tesisuc/fis/104921), Masterscriptie, Narea Donoso 2025.
14. [PhysiCell-borstsferoïden met bestraling, hypoxie en OER](https://indico.psi.ch/event/18339/contributions/66031/), SSRMP 2026, Ito. Kanttekening: dit is een congresabstract, geen volledig artikel.
15. [AMBER: agent-based raamwerk voor stralingseffecten](https://pmc.ncbi.nlm.nih.gov/articles/PMC12129000/), PMC.
16. [PhysiCell, open source](https://github.com/MathCancer/PhysiCell), GitHub.
17. [Immunogeen effect van bestraling en cisplatine in HPV-modellen](https://jitc.bmj.com/content/10/12/e005752), Journal for ImmunoTherapy of Cancer, 2022.
18. [HPV en stralingsgevoeligheid van baarmoederhalskanker](https://pmc.ncbi.nlm.nih.gov/articles/PMC9843372/), PMC, 2023.
19. [HPV16-SLP-vaccin bij gevorderde gynaecologische kanker, fase II](https://link.springer.com/article/10.1186/1479-5876-11-88), Journal of Translational Medicine.
20. [ISA101 plus nivolumab bij HPV16-kanker](https://pmc.ncbi.nlm.nih.gov/articles/PMC6439768/), JAMA Oncology, PMC.
21. [LN-145 TIL-therapie bij baarmoederhalskanker](https://ascopubs.org/doi/10.1200/JCO.2019.37.15_suppl.2538), Journal of Clinical Oncology, 2019.
22. [WHO: factsheet baarmoederhalskanker en 90-70-90-doelen](https://www.who.int/news-room/fact-sheets/detail/cervical-cancer), WHO.
23. [WHO: Global strategy to accelerate the elimination of cervical cancer](https://www.who.int/publications/i/item/9789240014107), WHO.
24. [HPV-oncoproteïnen E6 en E7, overzicht](https://pmc.ncbi.nlm.nih.gov/articles/PMC8148304/), PMC.
