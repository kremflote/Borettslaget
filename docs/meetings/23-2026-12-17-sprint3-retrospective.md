# Meeting 23: Sprint 3 retrospective

- Date: 2026-12-17 (Thu)
- Author: Peder (referent); timekeeper Marius E
- Copied verbatim on 2026-12-17 from the Word file "17. Des Sprint Retrospective.docx" (main copy on Drive). Converted to Markdown; text unchanged.
- Notes from the Maintainer (the minutes below are unchanged): "Rubin (2012, s. 391)" is the same passage the process report cites in 3.4 (checked in `docs/project/SourceCheck.md`). The table in section 5 is what the group would carry into a Sprint 4; there is none.

---

# Sprint Retrospective – Sprint 3

Boligvelgeren · PRO203 Smidig prosjekt

Dato: 17. desember 2026

Referent: Peder

Tidtaker: Marius E

Deltakere: Utviklingsteamet, Vara-Product-owner og Scrum-Master.

Tema: Hvordan vi har jobbet sammen i sprint 3.

## 1. Hva fungerte bra

- Bendik & Marius E: KI-visualiseringen av PBI-ene, avhengighetene og dagsfristene fungerte bra til å orientere oss i sprinten.
- Vi planla sprinten nøye, og det ga frukter ettersom uken gikk ganske sømløst.
- Tiltaket fra sprint 2 om dagsfrister ble fulgt opp gjennom visualiseringen: hver dag hadde sitt fokus (man. prototype, tir. resultatrapport, ons. prosjektrapport, tor. refleksjon).
- Vi tok en beslutning om produktfrys mandag kveld og flyttet all filming til tirsdag morgen. Da kunne resten av uka gå til rapportene. Mobilfiksene ble ferdige og merget før frysen.

## 2. Hva hindret oss eller tok mer tid enn nødvendig

- Rapportene fantes i to kopier (Drive og repo), som drev fra hverandre. Endringer måtte flyttes for hånd mellom dem.
- Tiltakene fra sprint 2-retroen ble ikke lagt inn i sprint backloggen i Scrumwise. Rubin (2012, s. 391) advarer om at tiltak da lett blir nedprioritert.

## 3. Risikostyring

- R1 - For mye scope: Vi fulgte tiltaket fra forrige retro og planla 166 poeng mot 187 levert i sprint 2. Tre PBI-er på 13 poeng lot vi bevisst stå hele, fordi flere måtte gjøre dem sammen.
- R2 - Eksamener og frister: Inntruffet. Hele sprinten var leveranse, og kvalitetssjekken havnet dagen før innlevering. De bookede tidene for review og retro holdt.
- R8 - Forhastet kode: Produktfrysen før leveransetesten gjorde at bare kritiske funn ble rettet, og at vi ikke ødela prototypen rett før innlevering.

## 4. Samarbeid med AI-verktøy

- Rendering: KI er brukt til rendering av eksisterende 3D-modeller gjennom Blender og Python-skript.
- Planlegging: Claude visualiserte sprint 3-PBI-ene med avhengigheter og foreslåtte dager, slik som i sprint 2.
- Koding: KI implementerte de siste produkt-PBI-ene før frysen, blant annet mobiltilpasning, at siden husker kart/3D-valget og bilder til tilvalgene. Alt gikk gjennom review og testene før merge.

## 5. Forbedringer vi forplikter oss til i sprint 4

| Forbedring | Hva vi gjør | Ansvarlig |
| --- | --- | --- |
| Kvalitetssjekk tidlig | Kildesjekk og gjennomgang mot vurderingskriteriene blir egne PBI-er midt i sprinten, med en ferdig-dag, ikke dagen før fristen. | Bendik |
| En hovedkopi | Hvert dokument har ett sted der det redigeres (Drive). Repoet får en kopi først når versjonen er ferdig. | Peder |
| Tiltak og planendringer i Scrumwise | Retrotiltak legges inn som oppgaver i sprint backloggen, og den som flytter en frist, oppdaterer PBI-ene samme dag. | Marius E (SM) |
| KI-logg løpende | All KI-bruk, også simulerte testere, føres i en felles logg når den skjer, og KI-erklæringen oppdateres samtidig. | Marius K |

Det blir jo ingen neste sprint, men dette er forbedringene vi identifiserte skulle det vært en fortsettelse av prosjektet.
