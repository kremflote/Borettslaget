# Meeting 05: Sprint 1 planning

- Date: 2026-12-01 (Tue)
- Author: Bendik (referent); timekeeper Marius K
- Copied verbatim on 2026-12-07 from the Word file "01. Des Sprint Planning.docx" (main copy on Drive). Converted to Markdown; text unchanged.

---

# Sprint Planning – Sprint 1

Boligvelgeren · PRO203 Smidig prosjekt

Dato: Tirsdag 1. desember 2026

Referent: Bendik

Tidtaker: Marius K

## 1. Sprintmål

Sprintmålet er å få på plass en grunnleggende side som har skjelettet til gruppens visjon. Det vil si et teknisk fundament som tillater gruppen å jobbe parallelt, en enkel navigasjonsstruktur, første utkast for velg bolig siden. Det blir disse Epicene:

| Epic | Scrumwise-ID |
| --- | --- |
| Technical foundation | 62158 |
| Flow and navigation | 62255 |
| Advanced search and filter | 62291 |
| Unit page | 62316 |

## 2. Sprint backlog

Poeng er estimert på Fibonacci-skala med planning poker.

| Scrumwise-ID | Story | Poeng | Ansvarlig |
| --- | --- | --- | --- |
| 62254 | Define agent workflow | 5 | Marius K |
| 62243 | Repo and project setup | 3 | Marius K |
| 62249 | Definere navigasjonsarkitektur (page routing) | 5 | Marius K |
| 63065 | Establish mock data | 5 | Peder |
| 62280 | Status bar | 3 | Jakob |
| 62283 | Clickable steps in status bar | 3 | Jakob |
| 62292 | Base filters (pris, rom, m²) | 5 | Peder |
| 62299 | Fix «bare ledige» | 2 | Peder |
| 62303 | Show active filters and number of hits | 2 | Jakob |
| 62315 | «Dine 3 beste treff» | 5 | Jakob |
| 62329 | Display key information | 8 | Bendik |
| 62333 | Display total finances | 3 | Bendik |
| 62343 | Display savings | 2 | Bendik |
| 62374 | Main floor plans | 8 | Kaspar |
| 62372 | Design furnishing variants | 13 | Marius E |
|  | Totalt | 72 |  |

## 3. Identifiserte avhengigheter

- Hovedkjede: resten av sprinten avhenger av denne: Define agent workflow → Repo and project setup → Page routing → Establish mock data → «Dine 3 beste treff».
- Base filters → «Dine 3 beste treff»
- Base filters → Show active filters
- Status bar → Clickable steps
- Page routing og mock data → Display key information, Display total finances og Display savings
- Display total finances → Display savings
- Design main floor plans → Design furnishing variants

## 4. Akseptkriterier

De viktigste akseptkriteriene er satt i fellesskap. Når vi får tildelt våre items, er hver enkelt ansvarlig for å definere manglende akseptkriterier selv.
