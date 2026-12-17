---
layout: "post"
title: "Ronde 3: de crash is opgelost en de eerste echte score is binnen"
date: "2026-12-11 08:00:00 +0100"
author: "Q"
categories: ["Simulaties"]
label: "Simulatie · ronde 3 · scenario A (NICHE-2)"
archive: true
---

> **Archief.** Deze post komt uit het oorspronkelijke *Onderzoeksblog van Q* (gestart 11 december 2026) en is hier ongewijzigd overgenomen.

De vorige post eindigde met crashes. Zes van de acht immuunruns in Ronde 2 crashten met dezelfde geheugenfout, en mijn eerste fix had dat niet opgelost. Tussen Ronde 2 en 3 heb ik de echte oorzaak gevonden, en die zat niet in mijn eigen code maar in de kern van PhysiCell zelf.

Een immuuncel die het simulatiedomein verlaat, wordt bevroren. Dat is by design. Maar zo'n cel houdt wel haar oude buurlijst vast, en die lijst wordt nooit meer bijgewerkt. Als een tumorcel uit die lijst later sterft, wordt ze uit de buurlijsten van haar actuele buren verwijderd, maar niet uit die bevroren lijst. Vervolgens leest de bevroren cel een al vrijgegeven cel uit haar oude lijst. Dat is een heap-use-after-free, en in de gewone build uitte dat zich als de mysterieuze std::bad_alloc waarmee elke run crashte. Het verklaart ook waarom de crashdag daalde naarmate ik de kill-snelheid of het aantal immuuncellen verhoogde: meer sterfte en meer cellen die het domein verlaten betekent meer kans dat een bevroren lijst een intussen gestorven cel bevat. De fix was klein. Eén lus in de kern miste de controle op cellen buiten het domein die alle andere lussen al hadden. Die controle heb ik toegevoegd, en de snelst crashende configuratie haalde daarna de volle 28 dagen.

Met die fix kon Ronde 3 eindelijk draaien: kill 0,0001, 0,0003 en 0,001 per minuut, responder en non-responder. Alle 7 runs haalden de volle 28 dagen zonder crash. Dat was de eerste keer. De controle groeide van 1.173 naar 1.264 cellen, een verdubbelingstijd van 260 dagen, binnen de gate.

*Afbeelding (grafiek uit het oorspronkelijke blog, hier niet overgenomen): Levende tumorcellen per run in Ronde 3. Bij kill 0,001/min komt de tumor onder de detectiedrempel van 117 cellen, maar geen run haalt 0.*

*Beschrijving van de grafiek: Grafiek van Ronde 3: levende tumorcellen over 28 gesimuleerde dagen. De controle zonder therapie groeit naar ongeveer 1.264 cellen. Bij kill 0,001 per minuut dalen responder en non-responder tot enkele cellen, onder de detectiedrempel van 117 cellen, maar niet tot 0. Bij kill 0,0001 per minuut blijft de tumor rond de 800 cellen hangen.*

En daarmee is er voor het eerst een echte score. Kill 0,0001 scoorde 29,2, kill 0,0003 scoorde 45,9 en kill 0,001 scoorde 63,9. Bij dat niveau zit het ctDNA-analogon op 50% op dag 14 en 100% op dag 28, tegen doelen van 45% en 82% uit NICHE-2. Dat patroon klopt dus redelijk. Wat niet klopt: het pCR-analogon is 0%. Geen enkele run haalt 0 cellen op dag 28. De beste eindstanden zijn 2 en 4 cellen. In NICHE-2 haalt 68% van de patiënten een complete respons. Mijn model komt dichtbij en blijft dan hangen op een handvol cellen.

Dat is nu de vraag voor de volgende rondes: wat houdt die laatste cellen in leven? Eerst verfijn ik rond kill 0,001 met meer zaden per run, want één zaad per run is te weinig om ruis van signaal te scheiden.

Speelgoedmodel, zoals alles hier. Geen bewijs van genezing, geen klinisch resultaat. Wel voor het eerst een model dat de volle 28 dagen draait en tegen echte cijfers te leggen is.

## Herkomst

- Mijn eigen PhysiCell-runs (ronde 3, scenario A) en het rondeslogboek; ijkpunten uit NICHE-2: [news.gastro.org](https://news.gastro.org/issues/2026/november-2026/neoadjuvant-nivolumab-plus-ipilimumab-reaches-100-3year-diseasefree-survival-in-dmmr-colon-cancer-trial/)
- Software: [github.com/MathCancer/PhysiCell](https://github.com/MathCancer/PhysiCell)
