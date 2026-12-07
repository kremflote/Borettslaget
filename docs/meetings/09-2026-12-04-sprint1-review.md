# Meeting 09: Sprint 1 review

- Date: 2026-12-04 (Fri)
- Author: Bendik (referent); timekeeper Marius K
- Copied verbatim on 2026-12-07 from the Word file "04. Des Sprint Review.docx" (main copy on Drive). Converted to Markdown; text unchanged.

---

# Sprint Review – Sprint 1

Boligvelgeren · PRO203 Smidig prosjekt

Dato: 4. desember 2026

Referent: Bendik

Tidtaker: Marius K

Deltakere: Utviklingsteamet, Vara-Product Owner(MK) og Scrum-Master (ME). Ingen eksterne stakeholders deltok.

## 1. Formål

- Gå gjennom alt som er gjort og ferdig denne sprinten, og vise prototypen i bruk.
- Vurdere om sprintmålet vi satte tirsdag er nådd.
- Vurdere hvordan resultatet svarer på sprintspørsmålene fra Design Sprinten: gjør filtrene og «3 beste treff» faktisk boligvalget mer effektivt?
- Samle tilbakemeldinger og gå ut av møtet med en oppdatert og forbedret backlog.

Avklaring om sprintmål. MK spurte om et sprintmål bør formuleres som en user story eller som en teknisk spesifikasjon. ME: Det trenger ikke være en story, men et vanlig, overordnet mål på formen «etter denne sprinten har vi x og y».

## 2. Demo av sprintens leveranse

- Grunnleggende liste over alle enheter, med mockdata for de viktigste feltene: rom, pris og status.
- Enkel detaljside for leilighetene, med mockdata for pris, sparing og plantegning. Plantegningene har ulike layouter.
- Stegene øverst på siden kan klikkes gjennom.
- Fire innredningsforslag lagt inn av ME, rettet mot ulike behov: hjemmekontor, bo med barn og mye besøk. Felles enighet om å beholde løsningen.

## 3. Sprintmål

Nådd. Teamet vurderte at sprintmålet ble oppnådd.

## 4. Tilbakemeldinger og endringer

- «3 beste treff»: fungerer ikke optimalt. Vektingene «litt viktig», «viktig» og «svært viktig» gir identisk resultat.
- Sortering: ønske om sortering, f.eks. på soverom og pris.
- Boder: variabelen for bod utenfor leiligheten er fjernet, siden enhetene i caset har bod inne i leiligheten.
- Mockdata: forblir en egen PBI og utvides med flere variabler.
- Layoutfeil: innholdet forskyver seg sideveis i tidslinjen når man går fra «Velg bolig» til «Interesse». Lager PBI av det på mandag, blir trolig nedprioritert pga lav stakeholder value.

## 5. Nye PBI-er til backlog

Legges inn før neste sprint:

| PBI | Merknad |
| --- | --- |
| Refaktorere CSS til Tailwind | Meldt inn på daily stand-up |
| Fikse innhold som forskyver seg sideveis | Skjer i tidslinjen fra «Velg bolig» til «Interesse». Meldt inn på daily stand-up |
| Forbedre vektingen i «3 beste treff» | «Litt viktig», «viktig» og «svært viktig» gir i dag identisk resultat. Må utredes |
| Sortering | F.eks. på antall soverom og pris |
| Utvide mockdata | Forblir egen PBI, utvides med flere variabler |

## 6. Retning for neste sprint

Prioritet: nøkkelfunksjonalitet, ikke polering eller stilistiske detaljer.

Kandidater til sprintmål (rekkefølge ikke bestemt):

- Prosjektside / landingsside - så snart som mulig. Plantegningen er klar til å legges inn, og det må være mulig å melde interesse.
- Fullføre «Velg bolig» og hele ordreflyten.
- Sammenligningsfunksjon.
- 3D-modell - essensiell for løsningen. Kan eventuelt ligge under prosjektsiden.

PBI-størrelse: Neste sprint blir tyngre, med større PBI-er per person. PBI-ene bør være mest mulig uavhengige av hverandre, slik at alle alltid har noe å jobbe med.

## 7. Oppfølging

- Legge inn de nye PBI-ene i Scrumwise før neste sprint.
- Bestemme endelige sprintmål til mandag.
