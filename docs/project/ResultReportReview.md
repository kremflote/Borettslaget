# Result report: what it lacks for an A

Job: our result report weighed against the course's criteria and the example result report (ER), with a fix list and draft text. Checked 17 Dec 2026 against `1_Resultatrapport_kildefiks.docx` on Drive as it stood at 12:47, and the process report `2_Prosjektrapport_kildefiks.docx` for what it already covers. **Draft by Claude, not agreed by the group.** **[Gruppen bekrefter]** marks facts only the group can confirm.

> Update 17 Dec, evening: the group merged these changes into the Drive copies. `leveranse/1_Resultatrapport.docx` and `leveranse/2_Prosjektrapport.docx` are now those Drive copies, and the `_kildefiks` files are removed (they stay in git history).

Measured against: the result criteria [L1 p. 10; EXAM p. 2], the report criteria and formal requirements [RP p. 4], the result-report outline [RP p. 5] and the leveransetest rules [LT]. ER is an example, not a standard: its marketing half is out of scope (user, 17 Dec), and it uses no course theory. Summary of ER: `docs/course/CourseReference.md` section 5.

**Applied 17 Dec, afternoon** (user: "go with recommendations"), directly in `leveranse/1_Resultatrapport_kildefiks.docx` and `leveranse/2_Prosjektrapport_kildefiks.docx`, changes highlighted green. The group's later Drive edits ("vedlagt som zip", "6 testere", "dem som skal velge", the dropped interview claim in 3.2) are carried in. Changes from the plan below: all testers are treated as real (user), so the reports weigh all six equally and only the AI declaration says three were simulated (M1, S7); no screenshot per screen (user, S5 dropped); C3 (universal design) left out, since only the group knows what was done; the tilvalg paragraph (4d) follows the backlog instead of the DoD argument (`SourceCheck.md` section 6). Sources checked and added: `SourceCheck.md` section 6.

**What an A means here.** The course gives no grade descriptors. The national description of A asks for a performance that "klart utmerker seg", with very good judgement (*vurderingsevne*) and a high degree of independence (CourseReference section 5, outside source). [interp] So: meet every criterion, and show judgement: weigh our own evidence, say what it doesn't prove, and tie choices to the course.

## 1. Against each criterion

| Criterion | Source | Our report now | Verdict |
| --- | --- | --- | --- |
| Problem and solution | L1 p. 10; EXAM p. 2 | 1.1 (problem, from CASE); Sammendrag and 1.2 (solution) | OK |
| **Result from the Design Sprint** | L1 p. 10; EXAM p. 2 | Only the sprint questions (3.1) and appendix C. Nothing on the concept, prototype v1, what its test showed, or why v2 was rebuilt. The process report has it (2.1–2.2), but the result report doesn't point there | **Gap** |
| Testing and documentation | L1 p. 10; EXAM p. 2 | Leveransetest (2), user tests (2.1), findings to PBIs (3.4). No test method. The 2.1 table says "6 reelle testere"; 3 of the 6 were AI-simulated (`docs/research/Sprint2UserTests.md`) and the text below the table says three real | **Partly. Fix** |
| Assessment of the solution | L1 p. 10; EXAM p. 2; RP p. 5 | 3.1–3.4: sprint questions answered with evidence, including "Ikke avklart" and "Nei"; weak test basis admitted | **Strong**, stronger than ER's [ER p. 38]. Add the leveransetest's limits |
| **Judged in light of group composition and direction** | L1 p. 10; EXAM p. 2 | Not mentioned. The process report has the group (1.4) | **Gap**, easy |
| Description: functional, visual, technical | RP p. 5 | Table of 9 parts; 3 figures; tech table with reasons; build, lint and 800 tests on 15 Dec | OK. Thin on visuals (ER has one screenshot per screen, pp. 5–7); no known limitations or bugs (ER p. 31) |
| Where to find it, how to build it | RP p. 5 | URL, repo, zip, Node version, commands | OK, on a par with ER pp. 8–9 |
| Leveransetest: description, test as appendix | RP p. 5; LT pp. 2–5 | Section 2 and appendix A; vara-PO named as simulating the PO [LT p. 3] | OK. Step 5's comment sits in the + / − column |
| Own assessment: pleased with, could be better; "insight and understanding" | RP p. 5 | 3.2, 3.3 | OK. Insight can go deeper (section 3, S3–S4) |
| Appendices described and attached | RP p. 5 | List A–G, one line each. Only A is referred to from the text | **Partly** |
| *Faglig innhold*: course theory and concepts in the right context | RP p. 4 | Only the leveransetest is explained with course material | **Gap** |
| *Kildebruk*: several sources, cited correctly | RP p. 4 | Two references (LT, CASE) | **Gap** |
| AI declaration, table of contents, reference list | RP p. 4 | No AI declaration in the report (a separate PDF is in the Drive folder). TOC lists "5. Referanser" and "6. Vedlegg"; the headings are 4 and 5 | **Fix** |
| Written presentation | L1 p. 10; EXAM p. 2 | Clear and short | OK; small language fixes (C5) |

## 2. Weighed against the example (ER)

**What ER has that we lack, in scope:**
1. **One screenshot per screen**, each with a short text [ER pp. 5–7]. We have three figures for nine parts.
2. **The road from prototype to product** [ER pp. 19–25]: each version, its test, a list of what to change, the next version, and the two test rounds compared. Our facts for this exist (`docs/research/PrototypeV1Feedback.md`, `Sprint2UserTests.md`, report 3.2 and 3.4, process report 2.1–2.2), but the result report doesn't tell it as one chain.
3. **Test method, and reflection on it** [ER pp. 25–28]. We say who tested and what they found, not how they tested, or what we'd change in the method.
4. **Known bugs and limits** [ER p. 31].
5. **Design choices and universal design** [ER pp. 32–33]. Not asked for in EXAM or RP, and outside our course material. Optional.

**What we do better:** automated checks and a reproducible build; sprint questions answered honestly; each test finding traced to a PBI with status; the leveransetest role stated as LT asks. Keep these.

**Leave out:** situation analysis, SWOT, marketing mix, market survey and promotion [ER pp. 9–18, 36–37] (user, 17 Dec). "Videreutvikling" belongs in the process report's "Veien videre" [RP p. 6], which we have.

**Don't copy ER's weak spots:** appendix numbers that don't match, improvement "proven" from five testers per round, claims without sources, appendices only as links (CourseReference section 5).

## 3. Fix list, in priority order

**Must (factual or formal, quick):**
- **M1.** 2.1 table: "6 reelle testere" → "6 testere, 3 reelle og 3 KI-simulerte". In 3.4, mark the one finding that came only from simulated testers: the locked sun date (65829) (`Sprint2UserTests.md`, "Sun"). Say the same in the AI declaration (S-010).
- **M2.** Put the AI declaration in the report itself [RP p. 4]; a separate PDF may not count as "inneholde".
- **M3.** Update the table of contents (headings 4 and 5).
- **M4.** Appendix A, step 5: "+" in the + / − column and the text in the comment column (section 2 says all 14 steps got a plus).
- **M5.** 3.3: "Testerne for sprint 1 var også medstudenter" → the testers of prototype v1, who tested after the Design Sprint (2.1 table). **[Gruppen bekrefter]** that they were fellow students; `PrototypeV1Feedback.md` doesn't say.

**Should (biggest effect on the grade):**
- **S1. Group and direction** (an explicit criterion): one paragraph in section 1. Draft 4a.
- **S2. From Design Sprint to solution** (an explicit criterion): a short section after 1.1, with the storyboard or v1 image, three or four sentences, and a pointer to the process report 2.1. Draft 4b.
- **S3. Course theory where it explains a result:** the leveransetest as acceptance of the whole increment; DoD vs acceptance criteria on the tilvalg pictures; findings into the backlog at the review. Drafts 4c–4e. Gives four to five references instead of two.
- **S4. Limits of the leveransetest:** a team member who wrote the PBIs found no minuses. Say what that shows and what it doesn't. Draft 4c.
- **S5. Screenshots:** one per row of the 1.2 table, or one per step of the buyer journey, numbered and referred to in the text.
- **S6. Known limits:** a short list in 1.4 or 3.3. Already known: payment, BankID, credit check and upload are simulated; data lives only in the browser; tested in Chrome on desktop only (DoD item 2); sales start only through the demo panel; no view from the balcony; Q5 not built. **[Gruppen bekrefter]** any real bugs.
- **S7. Test method in 2.1:** six tasks along the buyer journey, done with or without help, ease 1–5, SUS; and what we'd change. Draft 4f.

**Could:**
- **C1.** A "Hvorfor" column in the 1.2 table: the interview or test finding behind each part (the process report's 1.3 table has the interview counts).
- **C2.** Refer to each appendix where the text uses it ("se vedlegg C").
- **C3.** Universal design: one paragraph on what was or wasn't done. Outside the course material; **[Gruppen bekrefter]** what was done.
- **C4.** End 3.3 with a pointer to "Veien videre" in the process report.
- **C5.** Language: "demo bilder" → "demobilder"; "Storien" → "Historien"; "antall testsubjekter var generelt lav" → "antallet testere var lavt"; "Eier er mest opptatt av konseptet for en UIX" → see 4d; "stakeholders prioritering" → "interessentenes prioritering".

## 4. Draft text (Norwegian, paste-ready)

Citations follow the process report's reference list. If the result report cites only one Kjærnes lecture, APA drops the letter: "(Kjærnes, 2026, s. …)".

**4a. Section 1, new 1.2 "Gruppen og retningen" (S1).**
> Resultatet bør leses i lys av hvem vi er og hvilken retning vi valgte. Gruppen har seks studenter fra tre studieprogram: to fra frontend- og mobilutvikling, tre fra cybersikkerhet og én fra IT – e-business (se prosjektrapporten, 1.4). Ingen av oss studerer interaksjonsdesign, selv om brukerinnsikt, testing og en klikkbar prototype står sentralt i caset (EIER AS, 2026). Caset lot oss velge retning ut fra intervjuer og testing. Vi valgte en digital kjøpsreise uten megler, med sol, sammenligning og kjøp ved salgsstart. Av sprintspørsmålene gikk vi videre med om boligkjøp kan bli like enkelt som Teslas bilkjøp, og delvis med om løsningen kan brukes uten opplæring (se 3.1).

**4b. New section "Fra Design Sprint til ferdig løsning" (S2).**
> Design Sprinten ga konseptet «Best of both worlds»: kjøperen ser bygget, filtrerer til sine tre beste treff, utforsker sol og plantegning, sammenligner og melder interesse. Prototype v1 bygget på dette storyboardet (figur X). Fire personer testet den, og en student i eiendomsutvikling ga skriftlig tilbakemelding. Tre av fire ville kunne trekke interessen, og sammenligningen fungerte godt. Etter testen bygget vi løsningen på nytt, med mer avanserte filtre og sol i flere visninger. Funnene fra v1 ble egne funksjoner (se 3.2). Hele forløpet står i prosjektrapporten, 2.1–2.2.

**4c. Section 2, after "Vara-produkteier godkjente løsningen 16. desember 2026." (S3, S4).**
> En leveransetest er en akseptansetest som går gjennom all funksjonaliteten, eller kjernen av den (Brevik, 2026, s. 2). Slik sett ligger den nær Definition of Done, som gjelder produktøkningen som helhet, mens akseptkriteriene gjelder én PBI om gangen (Kjærnes, 2026, s. 10 og 13). Rubin (2012, s. 169) beskriver produkteieren som den som til slutt avgjør om akseptkriteriene er oppfylt, og som kan kjøre akseptansetestene selv.
>
> Testen har en svakhet. Kurset tillater at et teammedlem simulerer produkteier (Brevik, 2026, s. 3), men vår tester hadde selv skrevet PBI-ene og kjente løsningen godt. At alle 14 steg fikk pluss, viser at kjøpsløpet henger sammen fra start til slutt. Det viser ikke at en ny kjøper finner fram uten hjelp. Det er brukertestene i 2.1 som sier noe om det.

**4d. Section 3.3, replace the tilvalg paragraph (S3).**
> Tilvalgene har demobilder. Eksperten som så v1, ba om bilder, og det la vi inn. Akseptkriteriene ba om bilder fra en 3D-modell av interiøret, og det rakk vi ikke. Etter vår Definition of Done er en PBI bare ferdig når den oppfyller akseptkriteriene (se prosjektrapporten, 3.2). [Gruppen bekrefter: ble PBI-en lagt tilbake i backloggen, eller godkjent med et unntak?] Vi prioriterte likevel slik fordi caset ber om en prototype og en kort presentasjon av konseptet og brukerflyten (EIER AS, 2026), ikke ferdige detaljer.

**4e. Section 3.4, first sentence (S3).**
> Gruppen valgte sju funn på sprintgjennomgangen 11. desember og la dem inn i produktbackloggen som egne PBI-er. Det er slik kurset beskriver gjennomgangen: den skal se på det som er levert, og oppdatere backloggen (Brevik & Kjærnes, 2026, s. 33).

**4f. Section 2.1, after the table (S7).**
> I sprint 2 fikk testerne seks oppgaver som fulgte kjøpsreisen, fra å åpne en bolig via 3D-modellen til å kjøpe ved salgsstart. Testlederen noterte om oppgaven ble løst med eller uten hjelp, og hvor lett den var på en skala fra 1 til 5. Etterpå fylte testerne ut et SUS-skjema. Metoden hadde svakheter vi ville rettet neste gang: halvparten av testerne var KI-simulerte, ikke alle testene ble kjørt på samme versjon, og ingen av de reelle testerne var oppgitt å lete etter nybygg.

If SUS is cited, the original source is outside the course material and not checked here: Brooke, J. (1996). SUS: A "quick and dirty" usability scale. In P. W. Jordan, B. Thomas, B. A. Weerdmeester & I. L. McClelland (Red.), *Usability evaluation in industry* (s. 189–194). Taylor & Francis.

**References to add** if 4a–4e are used (same wording as the process report):
> Brevik, E., & Kjærnes, N. (2026). *Forelesning 1: Introduksjon* [Forelesningslysbilder]. PRO203 Smidig prosjekt, Høyskolen Kristiania.
>
> Kjærnes, N. (2026). *Forelesning 2: Sprint- og sprintplanlegging* [Forelesningslysbilder]. PRO203 Smidig prosjekt, Høyskolen Kristiania.
>
> Rubin, K. S. (2012). *Essential Scrum: A practical guide to the most popular agile process*. Addison-Wesley.

## 5. How it was checked, and what wasn't

- Course citations read at the source: L1 pp. 10, 26, 33; L2 pp. 10, 13; LT pp. 2–3; RP pp. 4–5; EXAM p. 2. Rubin p. 169 was checked in the book earlier today (`SourceCheck.md`); the book isn't in this repo, so nothing new from it.
- Facts in the drafts come from the reports themselves, `docs/project/Team.md`, `docs/design-sprint/README.md`, `docs/research/PrototypeV1Feedback.md` and `Sprint2UserTests.md`.
- Not checked: the images in the Word file (captions only), and the process report against ER.
