# DIGISKILLS Contextmaker · ROC van Amsterdam (DigComp 3.0)

Een 100% zelfstandige, direct deelbare HTML-webapplicatie waarmee MBO-docenten alle **75 generieke praktijkopdrachten** uit het **Lespakket DIGISKILLS** ([Xerte Talnet #8635](https://xerte.talnet.nl/play.php?template_id=8635)) met één klik omzetten naar hun eigen beroepscontext.

## Wat zit erin?
- **Volledige dekking van Xerte 8635**: alle **5 DigComp 3.0-pijlers × 5 lessen × 3 MBO-niveaus (Niveau 2, 3 en 4) = 75 opdrachten**, inclusief de officiële leerdoelen, beoordelingsrubrieken (0/1) en directe links naar de Xerte voorkennis-oefeningen, e-learnings, handleidingen en originele PDF's.
- **14 ROCvA / MBO College Westpoort beroepsprofielen** (elk met 2 praktijkscenario's) + **Eigen opleiding / Maatwerk** én een vrij veld voor een eigen KD-werkproces of stagebedrijf.
- **Direct klaar voor de les (PGL)**:
  - **Studentopdracht**: bewerkbaar A4-werkblad met praktijksituatie (casus), stappenplan, invultabel, inleverproduct, AI-spelregels en rubriek.
  - **Docentkaart & Lesfase 2**: digibordklare klassikale startcasus (±10 min) met 3 bespreekvragen en differentiatie-overzicht N2/N3/N4.
  - **Copilot-prompt**: kant-en-klare masterprompt voor Microsoft Copilot (met alle originele Xerte-gegevens en leerdoelen).
  - **Origineel Xerte & Kwaliteitscheck**: directe vergelijking met de originele Xerte-PDF inclusief automatische correctie van 5 bekende kopieerfouten in de live Xerte-bestanden.

## Alles in HTML & direct deelbaar
1. **Studentenlink & offline QR-code**: deel een directe link (`?mode=student&...`) of toon de ingebouwde QR-code groot op het digibord — opent een afleidingsvrij, interactief studentenwerkblad (met afvinkbare stappen, invulbare tabel, `localStorage` auto-save en Print/PDF-knop voor Canvas).
2. **Los deelbaar `.html`-werkblad**: download elke gecontextualiseerde opdracht — óf een **complete Pijler van 5 weken** — als één zelfstandig `.html`-bestand om direct te delen via Teams, e-mail of Canvas.
3. **Canvas LMS & Word**: 1-klik kopieerknop voor **Canvas Opdracht-HTML**, kant-en-klare **`<iframe>`-embedcode** (`?embed=true`) en export naar **Word (`.doc`)** en **PDF**.

## Canvas `<iframe>`-embedcode (voor docentenmodule)
```html
<iframe src="https://meuwsene-rocva.github.io/Digcomp3.0/?embed=true" width="100%" height="960" style="border:1px solid #DCE2EA;border-radius:12px;" title="DIGISKILLS Contextmaker — ROC van Amsterdam" loading="lazy"></iframe>
```

## Bevindingen Xerte 8635-controle
Tijdens de analyse van alle 75 PDF's en 5 docentenhandleidingen in Xerte 8635 zijn onderstaande aandachtspunten aangetroffen en in de Contextmaker transparant opgelost:
- **Opdracht 1.4 Niveau 4**: bevat in de PDF nog de ontwikkelaarsnotitie `"(3 casusses moeten nog worden gemaakt)"`.
- **Opdracht 2.3 Niveau 2**: de opdrachtbeschrijving is per ongeluk gekopieerd van Opdracht 2.2 Niveau 4, terwijl titel en stappenplan over samenwerken in een gedeeld document gaan.
- **Opdracht 4.1 Niveau 2**: stappen 1 en 2 zijn per ongeluk gekopieerd uit Opdracht 2.1 (WhatsApp/Outlook), terwijl het inleverproduct vraagt om een screenshot van apparaat-updates.
- **Opdracht 4.4 Niveau 3**: de opdrachtbeschrijving is gekopieerd van Niveau 2 (digitale schoonmaak), terwijl het stappenplan over productie-CO2 en apparaat-levensduur gaat.
- **Opdracht 5.2 Niveau 2**: koptekst vermeldt nog `OPDRACHT 5.1`.
- **Handleidingen & Rubrieken**: de handleidingen van Les 3.5 en 5.5 staan in Xerte nog op *"Nog niet klaar!"* en voor een deel van Pijler 3 en 5 ontbreken aparte rubriek-PDF's; in de Contextmaker zijn deze aangevuld op basis van de officiële opdrachten en leerdoelen (duidelijk gemarkeerd).
