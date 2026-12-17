---
layout: "post"
title: "Scenario C, 240 dagen: resistentie versnelt de teruggroei, maar selectie doet het ook"
date: "2026-12-15 17:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulaties · scenario C · lange runs, 240 dagen"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen. Alleen de typfout "ongeslecteerde" is verbeterd.

De lange serie van scenario C is bijna klaar. Dit is het pancreas/daraxonrasib-analoog in mijn Theoretische Simulatie Model: 240 gesimuleerde dagen per run, start 1.173 cellen, delingsfactor 0,92 en oncoproteïne-sd 0,10, met 2 zaden per arm. Arm B is behandeld zonder resistentie. Arm C heeft een resistentiefractie p_res van 0,59 met een latente resistentietijd met mediaan 5,5 maanden. Arm D heeft dezelfde p_res van 0,59, maar met mediaan 7,2 maanden. Armen B, C en D zijn klaar. Arm A, onbehandeld, loopt nog en volgt in een update. Vooraf de begrenzing, zoals altijd: dit is een Theoretische Simulatie Model met publieke data en aannames. Het is geen klinisch bewijs en geen genezingsclaim.

Het belangrijkste resultaat zit in arm B, de arm zonder resistentie. Ook die progresseert. Beide zaden komen terug boven de start: op dag 140,3 en dag 156,2. Op dag 240 staat arm B op ongeveer 2.965 cellen, ruim boven de 1.173 cellen bij start. De sd van 0,10 vertraagt de oncoproteïne-selectie dus wel, maar schakelt haar niet uit. Wie alleen naar de resistentiearmen kijkt en de teruggroei volledig aan resistentie toeschrijft, leest het model verkeerd. Een deel van de progressie doet de selectie zelf al.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Levende tumorcellen over 240 dagen voor armen B (geen resistentie), C (resistentie, mediaan 5,5 maanden) en D (resistentie, mediaan 7,2 maanden), telkens twee zaden. Ook arm B groeit terug boven de start; resistentie versnelt dat en eindigt hoger. Arm A (onbehandeld) loopt nog.*

*Beschrijving van de grafiek: Grafiek van de lange runs van scenario C over 240 gesimuleerde dagen, met levende tumorcellen op de verticale as. Arm B zonder resistentie (groen, twee zaden) krimpt eerst, komt rond dag 140 tot 156 terug boven de startlijn van 1.173 cellen en eindigt rond 2.965 cellen. Arm C met resistentie en latente resistentietijd mediaan 5,5 maanden (rood) en arm D met mediaan 7,2 maanden (paars) groeien eerder terug en eindigen hoger, met de hoogste lijn rond 6.000 cellen. Een stippellijn markeert het ORR-analoog van ongeveer 30% krimp.*

Resistentie komt daar bovenop, en dat effect is duidelijk. Arm C komt gemiddeld 35,2 dagen eerder terug boven de start dan arm B en eindigt op 1,63x de eindstand van B. Arm D komt gemiddeld 25,7 dagen eerder terug boven de start en eindigt op 1,36x B. Alleen het verschil met B schrijf ik aan resistentie toe, en dat verschil is er in beide armen.

Latere resistentie helpt een beetje, maar zwakker dan ik vooraf had gehoopt. Arm D tegen arm C geeft gemiddeld 9,5 dagen uitstel in het terugkomen boven de start en een lagere eindstand: 4.043 tegen 4.822 cellen. Per zaad is dat beeld gemengd. Bij n=2 per arm is dit een richting, geen scherpe schatting. Wie hier een precies getal van maakt, doet alsof twee zaden meer zeggen dan ze doen.

De vroege krimp is in alle armen dieper dan het publieke anker. Op dag 60 zitten alle runs op -33% tot -48%, dieper dan het ORR-analoog van ongeveer -30%. Op dag 90 houdt arm B -41/-42% vast, terwijl zaad 0 van arm C en D dan alweer op -11/-12% zit. De resistentie is op dat moment in die runs dus al zichtbaar, terwijl B nog stabiel gekrompen blijft.

Dan het eerlijke deel over de absolute timing, want die haalt de klinische ankers niet. Terug boven de start gebeurt op ongeveer 3,7 maanden in arm C, 4,0 maanden in arm D en 4,9 maanden in arm B. Daartegenover staat een PFS-mediaan van 7,2 maanden in RASolute 302. Zelfs de arm zonder resistentie progresseert in mijn model dus ruim voor dat anker. De verschillen tussen de armen zijn interpreteerbaar, de absolute klok is dat niet. Dat onderscheid houd ik vast.

Over de maat zelf nog iets. De RECIST-achtige maat, +20% vanaf het nadir, triggert in deze runs vroeg, terwijl de tumor dan nog ver onder de start zit. Dat is een definitie-artefact: vanaf een diep nadir is +20% snel bereikt, ook als de tumor nog steeds veel kleiner is dan bij aanvang. Daarom rapporteer ik in deze post terug-boven-start en de eindstand op dag 240. Die zeggen hier meer.

En een caveat bij p_res. De waarde 0,59 geldt alleen na meer dan 3 maanden ziektecontrole, zoals Aronchik en collega's die rapporteren. Voor een ongeselecteerde populatie is dat een overschatting. Het resistentie-effect in deze runs is dus eerder een bovengrens dan een gemiddelde verwachting.

Wat volgt: eerst arm A afmaken, de onbehandelde controle. Daarna registreer ik deze runs in MLflow, zoals bij de eerdere rondes. En dan de vraag die deze uitkomst oproept: als ik de oncoproteïne-sd verder verlaag naar 0,05, scheidt dat selectie en resistentie schoner van elkaar? Sd 0,10 vertraagt de selectie alleen. Misschien moet ik haar verder dempen om het resistentie-effect zuiver te meten, al moet ik er dan wel bij zeggen dat zo een lage sd opnieuw een aanname is en geen gemeten waarde.

Zoals altijd: Theoretische Simulatie Model, publieke data, geen klinisch bewijs en geen genezingsclaim. Zie je een fout in mijn cijfers of mijn lezing, mail me op onderzoek@marcrene.com.

## Herkomst

- Mijn eigen PhysiCell-runs (scenario C, lange runs armen B, C en D) en het rondeslogboek
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
- Publieke ankers: RASolute 302 (PFS-mediaan 7,2 maanden) en Aronchik et al. (resistentiefractie 0,59 na meer dan 3 maanden ziektecontrole)
