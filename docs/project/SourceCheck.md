# Source check for the two reports (PBI 65916)

Job: every course or literature claim in the result report and the process report, checked against the source itself, plus textbook (Rubin) passages and draft Norwegian text for PBI 65916 "Strengthen the theory and sources". Checked 17 Dec 2026 against the Word drafts in `leveranse/` as they stood that morning. **Draft by Claude; the report text below is a proposal, not agreed by the group.**

> Update 17 Dec, evening: the group merged these changes into the Drive copies. `leveranse/1_Resultatrapport.docx` and `leveranse/2_Prosjektrapport.docx` are now those Drive copies, and the `_kildefiks` files are removed (they stay in git history).

**Applied 17 Dec** to new copies for pasting into Drive: `leveranse/1_Resultatrapport_kildefiks.docx` and `leveranse/2_Prosjektrapport_kildefiks.docx`. Every change is highlighted yellow. The user chose to cite the lecture (L3) for the SM/PO rule, so in APA order the Kjærnes 2026 references are now a = L2, **b = L3**, **c = L4**; all former "2026b" citations (L4) became "2026c".

How it was checked: text extracted from each source and read at the cited page. Page and slide numbers are physical positions in the file. In L4 the number printed on the slide is one higher than its position (position 17 shows "18"); PowerPoint's slide panel shows the position, so cite that. Rubin is cited by printed page (PDF page = printed + 45, see `docs/course/EssentialScrum.md`).

Verdicts: **OK** = the source says it at that place. **Partly** = some of the claim is there. **Wrong place** = the claim is true, but not on the cited page. **Fix** = change the report.

## 1. Process report (2_Prosjektrapport)

| # | Section | Claim in the report | Cited | Verdict | Where the source says it |
| --- | --- | --- | --- | --- | --- |
| P1 | 1.1 | The task: buyers should find, compare and choose a home and feel safe enough to take the next step | EIER AS, 2026 | OK | CASE §2, first line: "finne, sammenligne og velge riktig bolig ... føle seg trygge nok til å ta neste steg" |
| P2 | 1.1 | The company let us choose the direction from interviews and testing | (same paragraph) | OK | CASE §2, last paragraph before "Forventet leveranse": "vi ønsker at dere utforsker det som viser seg mest verdifullt i intervjuene og testingen" |
| P3 | 3.1 | The PO is the customer's voice and prioritises the backlog | Brevik & Kjærnes, 2026, s. 21–22 | OK (p. 21) | L1 p. 21: "Kundens stemme!", "Definerer krav og ønsker gjennom produktbackloggen", "Prioriterer ut fra markedsverdi/bruksverdi" |
| P4 | 3.1 | The Scrum Master can't hold both roles | Brevik & Kjærnes, 2026, s. 21–22 | **Wrong place. Fix** | Not in L1 pp. 21–22 (p. 22 only lists SM duties). It is in L3 slide 19: SM "Kan kombineres med andre roller ... ikke produkteier!", and in Rubin p. 181 ("a bad idea for the same person to be both the product owner and the ScrumMaster") and p. 193 |
| P5 | 3.2 | DoD applies to the whole increment; acceptance criteria to one story | Kjærnes, 2026a, s. 10–13 | OK | L2 p. 10: DoD "Brukes på produktøkningen ... som helhet, ikke én enkelt brukerhistorie". L2 p. 13: acceptance criteria "gjelder for én brukerhistorie/PBI". Pp. 11–12 are discussion questions and a picture; "s. 10 og 13" is more exact |
| P6 | 3.4 | The retrospective should give concrete actions that take effect next sprint | Kjærnes, 2026b, lysbilde 44 | OK | L4 slide 44: "Følge opp de avtalte handlingene. De må tre i kraft umiddelbart (neste spurt). Legg dem til i sprintetterslepet" |
| P7 | 3.4 | A board that isn't updated daily is a known problem in the course | Kjærnes, 2026b, lysbilde 17 | OK, in the notes | L4 slide 17 asks why week-1 burndowns look odd in PRO203. The answer is in the **speaker notes** only: "Not updating board — Chart doesn't reflect real progress — Update daily". Suggest "(Kjærnes, 2026b, lysbilde 17, notater)" |
| P8 | 3.5 | The PO is the customer's contact | Brevik & Kjærnes, 2026, s. 21 | OK | L1 p. 21: "For ditt prosjekt: en kontaktperson i bedriften (eller delegert assistent i Kristiania)" |
| P9 | 3.5 | Stories of 8 and 13 points are split | Kjærnes, 2026a, s. 34 | OK | L2 p. 34, table: 8 "må deles i mindre items", 13 "må deles i mindre items" |
| P10 | 3.5 | Planning happens at sprint start | Kjærnes, 2026a, s. 26 | OK | L2 p. 26: "Når? Før hver sprint starter" |
| P11 | 3.5 | Scope is fitted to capacity and velocity | Kjærnes, 2026a, s. 26–30 | **Partly. Fix** | L2 p. 28 asks "Hvor mye bør inkluderes i spurten?" and about team make-up; "kapasitet" appears only on L2 p. 8 (holidays); **velocity/hastighet is not in L2**. Use Rubin pp. 340–342 (capacity guides what the team can deliver; start from last sprint's velocity) |
| P12 | 3.5 | The review can have external stakeholders | Kjærnes, 2026b, lysbilde 22 | OK | L4 slide 22: "Eksterne interessenter kan inviteres fra tid til annen. Eksterne brukere og kunde" |
| P13 | 3.6 | Alblas sees Scrum itself as the risk management; each risk is handled by a role, an event or the DoD | Alblas, 2018 | OK | scrum.org, Jasper Alblas, 11 July 2018 (fetched 17 Dec): "Scrum is all about risk management". Financial risk → PO (and SM); business risk → PO and Sprint Review; technical risk → Definition of Done. "Tid" for "financial" is our adaptation (`docs/project/Risks.md`) |
| P14 | 5 | Reference list | | **Fix** | L1, L2, L4 titles and authors match the title slides. Rubin is a placeholder; add it (section 4). If L3 is cited, it needs its own entry (see P4) |

## 2. Result report (1_Resultatrapport)

| # | Section | Claim in the report | Cited | Verdict | Where the source says it |
| --- | --- | --- | --- | --- | --- |
| R1 | 1.1 | EIER AS asks how buyers can find, compare and choose, and feel safe | EIER AS, 2026 | OK | CASE §2, first line |
| R2 | 1.1 | Today buyers get a PDF price list and static plans; differences are hard to see; they must call a megler | (same paragraph) | OK | CASE §2, second paragraph: "prisliste i PDF, statiske plantegninger", "må ringe megler for enkle spørsmål" |
| R3 | 2 | The leveransetest is an acceptance test where the PO goes through the functionality point by point and notes plus and minus | Brevik, 2026, s. 2–3 | OK | LT p. 2: "leveransetest (akseptansetest)", "Lag en punktvis liste", all (or core) functionality. LT p. 3: "Gjennomfør testen og noter feedback + og –" |
| R4 | 2 | The test should take about 15 minutes | Brevik, 2026, s. 5 | OK | LT p. 5: "maksimalt ta 30 minutter! Selve testen ca. 15 min" |
| R5 | 2 | The PO should approve the result | Brevik, 2026, s. 5 | OK | LT p. 5: "PO bør underskrive/godkjenne resultatet ... Det holder også at gruppen kommenterer at PO godkjente" |
| R6 | 2, App. A | "Testen ble derfor kjørt av produkteier Marius K." | | **Fix** | LT p. 3: if a team member simulates the PO, "gjør dette klart i dokumentasjonen". The result report says "produkteier"; the process report says "vara-produkteier". Say he simulated the PO, in §2 and in Appendix A ("Rolle") |
| R7 | 1.3 | Polish was put behind key features "(sprint review, 4. desember)" | | **Fix** | Own minutes, not course material. 4 Dec was the **Sprint 1** review, while the sentence talks about Sprint 2. Check the wording against the minutes |

Not about sources, found on the way: the test leader's surname is spelled differently in §2 and on the title page; the result report's headings go from 3 to 5 (no 4).

## 3. Textbook passages for PBI 65916

Each choice below is tied to a passage read in the book (Rubin, 2012). Short quotes only (copyright).

| Choice in our report | Rubin | What the book says | Fit |
| --- | --- | --- | --- |
| A. Vara-PO from the team (3.1, 3.5) | p. 183 | A **product owner proxy** is enlisted and empowered by the real PO, who keeps the ultimate responsibility. Giving the PO role to someone who isn't empowered to make final decisions fills it "ineffectively and confusingly" | Weakness: the book has no answer for a customer who isn't there at all |
| B. SM and vara-PO kept apart (3.1) | pp. 181, 193 | Same person as PO and SM is "a bad idea"; the roles counterbalance each other | Supports our choice; also fixes P4 |
| C. Developers filled in acceptance criteria (3.2) | p. 169; p. 110 | The PO is responsible for acceptance criteria but may enlist development team members; they must exist before the item reaches sprint planning. Clear acceptance criteria are on the example Definition of Ready (p. 110) | Our compromise is inside the book; the sprint 1 timing wasn't |
| D. Switched to Fibonacci (3.1) | p. 130 | Modified Fibonacci (1, 2, 3, 5, 8, 13 ...) is the most used scale; the aim is "accurate and not overly precise"; no "4" bin | Supports our reason |
| E. Points vs time; 13-pointers kept whole (3.5) | p. 128; p. 92 | Story points measure relative "bigness" (complexity and size). Stories in a sprint should be small because of the risk of not finishing, and size depends on when the story is worked on | Conflicts with L2 p. 34, which ties points to days. Already in `CourseReference.md` section 10 |
| F. 198 points after 75 (3.5) | p. 342; pp. 134–135 | Start capacity from last sprint's velocity ("yesterday's weather"), then adjust. A new team forecasts; discard the forecast once an actual velocity exists; plan with a range, built from history | Weakness: three one-week sprints never give that history |
| G. Retro actions with an owner (3.4) | pp. 375, 391 | The most important part happens after the retro, when people follow through. Put actions in the sprint backlog; a separate improvement plan loses: "don't separate; integrate!" | Ties 3.4 to the book |
| H. Review without outsiders (3.5) | p. 365 | At least periodically include external stakeholders, for direct rather than proxy feedback | User tests as the substitute |

## 4. Draft text for the reports (Norwegian, paste-ready)

Placed by section. **[Gruppen bekrefter]** marks wording that interprets our own experience; check it before use.

**Prosjektrapport 3.1, Roller.** Replace the first sentence with:
> Produkteieren er kundens stemme og prioriterer backloggen, og Scrum Master og produkteier skal ikke være samme person (Brevik & Kjærnes, 2026, s. 21; Kjærnes, 2026b, lysbilde 19).

(Applied version: cites L3, per the user. Rubin p. 181 says the same if a book citation is wanted.)

Add after the paragraph:
> Rubin (2012, s. 183) åpner for en stedfortreder for produkteieren, en «product owner proxy», men bare når en ekte produkteier har gitt stedfortrederen myndighet og selv beholder det endelige ansvaret. Vår vara-produkteier ble ikke utpekt av EIER AS. Her strekker ikke teorien til: boken beskriver hvordan produkteier-rollen kan deles, men ikke hva et team skal gjøre når kunden ikke er tilgjengelig i det hele tatt. Brukertestene ga oss tilbakemelding på om løsningen var lett å bruke, men ikke på hva EIER AS selv verdsetter.

**Prosjektrapport 3.1, Estimering.** Add:
> Rubin (2012, s. 130) anbefaler en slik skala fordi målet er å være nøyaktig uten å være overdrevent presis. Det finnes ingen 4, så en historie må plasseres som 3 eller 5.

**Prosjektrapport 3.2.** Add after "Hver utvikler fylte ut manglende akseptkriterier ...":
> Ifølge Rubin (2012, s. 169) har produkteieren ansvaret for akseptkriteriene, men kan be utviklerne om hjelp. Kriteriene skal være på plass før historien tas inn i sprintplanleggingen. At utviklerne skrev dem, er derfor innenfor teorien. Tidspunktet var det ikke i sprint 1, og det var dette retrospektivet pekte på (se 3.4 og 3.7).

**Prosjektrapport 3.4.** Add before "Etter sprint 1 forpliktet vi oss til to:" (applied there so the sentence still leads into the table):
> Rubin (2012, s. 391) advarer mot å ha forbedringene i en egen plan ved siden av sprintarbeidet, fordi de da blir nedprioritert. Tiltakene bør inn i sprint backloggen. Det gjorde vi ikke. Ingen av tiltakene ble lagt inn i sprint backloggen i Scrumwise. Etter Rubins argument risikerte vi dermed at de ble nedprioritert.

(Confirmed by the user 17 Dec: the actions were not put in Scrumwise.)

**Prosjektrapport 3.5, table.** Change the citation in the capacity row to "(Kjærnes, 2026a, s. 28; Rubin, 2012, s. 340–342)". Add below the table:
> Rubin (2012, s. 342) anbefaler å ta utgangspunkt i forrige sprints hastighet når man anslår kapasiteten. Det ville gitt rundt 75 poeng i sprint 2. Han skriver også at et nytt team må anslå hastigheten, og at anslaget skal byttes ut med faktiske tall så snart de finnes (s. 135). Sprint 1 var vårt eneste datapunkt, og mandagen gikk med til å bygge backloggen. Rubin anbefaler å planlegge med et intervall bygget på flere sprinter (s. 134). Med tre ukeslange sprinter får man aldri den historikken. Teorien forutsetter team som jobber sammen over tid, og passer dårlig for et prosjekt på tre uker.
>
> Kurset knytter poeng til tid: 8 poeng er «rundt en uke» og skal deles (Kjærnes, 2026a, s. 34). Rubin (2012, s. 128) beskriver derimot historiepoeng som et relativt mål på størrelse, der kompleksitet og omfang slås sammen. Han begrunner små historier med risikoen for ikke å bli ferdig (s. 92), ikke med en fast poenggrense. De tre PBI-ene på 13 poeng i sprint 3 lot vi bevisst stå hele, selv om kurset anbefaler å dele dem, fordi oppgavene måtte gjøres sammen. I andre lignende tilfeller laget vi i stedet flere kopier av PBI-en, hver med færre poeng, ut fra hvordan vi ville fordele arbeidet.
>
> (Wording confirmed by the user 17 Dec.)
>
> Rubin (2012, s. 365) anbefaler å ta med eksterne interessenter i alle fall av og til, fordi de gir direkte tilbakemelding. Brukertestene var vår måte å få slik tilbakemelding på.

**Prosjektrapport 3.6.** Add:
> Alblas (2018) svarer på kritikken om at Scrum mangler en risikologg, med at Scrum i seg selv er risikostyring. Han forutsetter en produkteier med ekte interessenter som styrer forretningsrisikoen. Det hadde ikke vi. Vi førte derfor et eget register og gikk gjennom det i hvert retrospektiv.

**Prosjektrapport 5, Referanser.** Add L3 and change L4 to 2026c:
> Kjærnes, N. (2026b). *Forelesning 3: Scrum-roller* [Forelesningslysbilder]. PRO203 Smidig prosjekt, Høyskolen Kristiania.
>
> Kjærnes, N. (2026c). *Forelesning 4: Sprintutførelse, gjennomgang og retrospektiv* [...]

Replace the placeholder with:
> Rubin, K. S. (2012). *Essential Scrum: A practical guide to the most popular agile process*. Addison-Wesley.

(The copyright page says © 2013 Pearson, but the Library of Congress data and the course [L1 p. 11] use 2012.)

**Resultatrapport 2.** Replace "Testen ble derfor kjørt av produkteier Marius K." with:
> Testen ble derfor kjørt av vara-produkteier Marius Kristensen, som simulerte produkteier (Brevik, 2026, s. 3).

Optional, ties the test to the book:
> Rubin (2012, s. 169) beskriver produkteieren som den som til slutt avgjør om akseptkriteriene er oppfylt, og som kan kjøre akseptansetestene selv.

In Appendix A, change "Rolle: Produkteier" to "Rolle: Vara-produkteier (simulerer PO)".

## 5. Status against the acceptance criteria (65916)

- At least three choices discussed with Rubin and page numbers: **text ready** (A–H, section 4); in the reports once pasted.
- At least one weakness in the theory: **text ready** (vara-PO, velocity history, points vs time, Alblas).
- Every page and slide number checked: **done** for all claims in sections 1–2. Two fixes (P4, P11) and one role wording fix (R6), all applied in the `_kildefiks` copies. Also applied: "lysbilde 17, notater" (P7), "s. 10 og 13" (P5), result report headings renumbered 4 and 5, "vara-produkteier" throughout the result report's test text and Appendix A. Also applied after the user's answers (17 Dec): the two confirmed passages above, the surname spelled "Næss" throughout, and R7 as "(review av sprint 1, 4. desember)" (the decision is in `docs/meetings/09-2026-12-04-sprint1-review.md`, section 6). **Not** applied: the optional Rubin sentence in the result report.

## 6. Second pass and new sources (17 Dec, afternoon)

Checked against the reports on Drive as they stood at about 13:00 (`1_Resultatrapport_kildefiks.docx`, `2_Prosjektrapport_kildefiks.docx`). Applied in place in `leveranse/*_kildefiks.docx`, every change highlighted green. The gaps behind the result-report changes: `docs/project/ResultReportReview.md`.

**Existing citations, re-read at the source:** L1 pp. 21–22; L2 pp. 10, 13, 26, 28, 34; L3 slide 19; L4 slides 17 (notes), 22, 44; LT pp. 2–5; CASE. All still **OK**. Alblas (2018) re-fetched: "Scrum is all about risk management"; PO for financial and business risk, DoD tied to technical risk; a risk log only as others' criticism. **OK.** Rubin pages were not re-read: the book isn't in this environment, so they rest on the morning check above.

**New citations added**, each read at the source:

| Where | Claim | Source | Checked |
| --- | --- | --- | --- |
| Result 1.1 | A product goal is a future state of the product the team plans against | Schwaber & Sutherland (2020) | scrumguides.org, Nov 2020 version: "The Product Goal describes a future state of the product which can serve as a target for the Scrum Team to plan against" |
| Result 1.3; process 2.1 | A Design Sprint is a five-day process to answer business questions through design, prototyping and testing ideas with customers | GV (n.d.), gv.com/sprint | Page text, fetched 17 Dec. Cited instead of Knapp et al. (2016), which hasn't been read |
| Result 1.3 | Scrum is iterative and incremental | L1 p. 19 | "Scrum er et iterativt, inkrementelt smidig rammeverk" |
| Result 1.6; process 3.2 | The course's example DoD checklist has code review, unit testing, acceptance criteria and PO acceptance | L1 p. 34 | Slide text |
| Result 2 | The PO accepts or rejects the result | L1 p. 21 | "Godta eller avvis resultatet" |
| Result 2 | Rubin p. 169 on the PO and acceptance tests | ES p. 169 | From the morning check (section 4, "optional"); not re-read |
| Result 2.1 | SUS | Brooke (1996) | Author, year, title and book confirmed (UCL ConstructDB, Wikipedia); pages 189–194 from the UCL BibTeX. Editors' initials differ between sources ("I. L." / "A. L." McClelland); check before submitting |
| Result 3.4 | The review looks at what was delivered and updates the backlog | L1 p. 33 | "Gjennomgå leveransen", "Oppdater produktrestansen" |
| Process 2.2 | Stories must be small enough for one sprint, much smaller than epics | L1 p. 30 | Slide text |
| Process 3.1 | Planning poker: all show cards at once, discuss, re-estimate | L2 p. 35 | Slide text |
| Process 3.2 | DoD gives a shared understanding of what is done | Schwaber & Sutherland (2020) | "creates transparency by providing everyone a shared understanding of what work was completed" |
| Process 3.4 | The course teaches the stand-up as three questions; the Scrum Guide's purpose is progress toward the sprint goal | L1 p. 32; Schwaber & Sutherland (2020) | Slide text; "inspect progress toward the Sprint Goal and adapt the Sprint Backlog" |
| Process 3.4 | A burndown shows progress against remaining work | L2 p. 17 | Slide text |

**Conflict found and resolved:** the result report said the tilvalg pictures' acceptance criteria asked for pictures from an interior 3D model. PBI 64581's criteria (export of 14 Dec) let the group choose the kind of picture; the dependency on the interior model (65825) came from the 10 Dec stand-up. The fixed copy follows the backlog: the plan was pictures from the model, and the pictures are AI-generated.

**AI declaration:** the form on Drive answers "Nei" to text generation, literature review and data analysis. The reports now contain Claude-drafted text and source checks, and the interview and user-test tables come from Claude's analysis. An updated text for the form is in `leveranse/6_Egenerklaering_KI_tekst.docx`.
