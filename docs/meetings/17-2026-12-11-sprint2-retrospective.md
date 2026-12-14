# Meeting 17: Sprint 2 retrospective

- Date: 2026-12-11 (Fri)
- Author: Peder (referent); timekeeper Marius E
- Copied verbatim on 2026-12-14 from the Word file "11. Des Sprint Retrospective.docx" (main copy on Drive). Converted to Markdown; text unchanged.
- Notes from the Maintainer (the minutes below are unchanged): "200 poeng" is rounded; Scrumwise had 198 at planning. "75 levert" is 72 points planned in Sprint 1 plus one 3-point item added later (`docs/project/Sprint2Results.md`).

---

# Sprint Retrospective – Sprint 2

Boligvelgeren · PRO203 Smidig prosjekt

Dato: 11. desember 2026

Referent: Peder

Tidtaker: Marius E

Deltakere: Utviklingsteamet, Vara-Product-owner og Scrum-Master.

Tema: Hvordan vi har jobbet sammen i sprint 2.

## 1. Hva fungerte bra

- Tiltaket vi forpliktet oss til rundt avhengighetsrekker fungerte, og gruppen opplevde mye mindre venting på andre utviklere.
- Tiltaket for refinement fungerte også, PBIene var mer konsekvente denne sprinten og vi trengte mindre refinement underveis enn i forrige sprint.
- Brukertesting fungerte bra, det var verdifulle tilbakemeldinger som genererte flere potensielle PBI-er til neste sprint.
- Bruk av taskboard var bedre denne sprinten. Vi følte det var lett å orientere seg på teamets fremgang ved bruk av task boardet og burndown grafen.

## 2. Hva hindret oss eller tok mer tid enn nødvendig

- PBI-en for generering og rendering av modell tok lengre tid enn forventet, delvis pga at rendering tar mye tid i seg selv. Og fordi det var dårlig planlagt, i at vedkommende måtte rendere 3D-modellen på nytt ettersom 2D-modellen som ble gjort etterpå endret på layouten og kravene til 3D-modellen.
- Burndown graf: Starten av uken hang gruppen noe bakpå, delvis på grunn av flere som hadde jobb og andre forpliktelser i uken. Dette forårsaket en “crunch” periode mot slutten av uken hvor gruppen måtte jobbe hardere for å nå sprintmålet.

## 3. Risikostyring

Vi gikk gjennom risikoregisteret (docs/project/Risks.md) og så på hvilke risikoer som slo til eller endret seg i sprint 2.

R1 – For mye scope (tid): Sprint 2 hadde 200 poeng mot 75 levert i sprint 1, og 13 PBI-er var estimert til 8. Til tross for dette oppnådde vi sprintmålet, så risikoen var ikke så reell. Tiltak: i sprint 3 planlegger vi ut fra faktisk velocity fra sprint 1–2 og deler opp store PBI-er før sprinten starter. ![Team velocity in Scrumwise](../project/img/sprint2-velocity.png)

R2 – Eksamener og dokumentfrister: Inntruffet som forventet. Review, retro og innlevering av Dok 3 falt på samme dag (11. des). Vi hadde booket tidene på forhånd, så det gikk. Tiltaket beholdes for sprint 3.

R6 / R8 – React-erfaring og kodekvalitet: Ingen problemer denne sprinten.

R4 – Ingen ekstern PO: Uendret. Vara-PO (Marius K) prioriterte backloggen, også funnene fra brukertestene.

## 4. Samarbeid med AI-verktøy

- Modelling og rendering: AI er brukt til rendering og 3D modellering gjennom Blender og Python scripts.
- Visualisering: Eksporterte PBI fra ScrumWise ble analysert og visualisert av Claude Opus 5.5. Verktøyet var nyttig for å se hvilke PBIs som skulle bli gjort når, og hva som var avhengig av andre teammedlemmer. AI foreslo også avhengigheter som teamet hadde oversett under Sprint Planning. Et naturlig utfall gitt omfanget av PBI-er og hvor god AI er på mønstergjenkjenning. I denne filen ser man forskjell på pilene basert på om det var forhold gruppen hadde identifisert på forhånd, eller antatt av Claude.
- Koding: AI er brukt til implementering av nødvendig kode for PBI-er.

## 5. Forbedringer vi forplikter oss til i sprint 3

| Forbedring | Hva vi gjør | Ansvarlig |
| --- | --- | --- |
| Spesifisere nærmere frister for PBIs gjennom uken for å sikre at alle medlemmer har fjernet blockers tidsnok til avtalte aktiviteter. | PBIs for artifaktet og eksamens-dokumentasjonen blir definert med en dag de må være ferdig innen. | Bendik |
| Bedre kommunikasjon mellom utviklere med delte avhengigheter | Nærmere og hyppigere kommunikasjon dem imellom rundt når de forventer å være ferdig eller trenger fra de andre. | Jakob |
