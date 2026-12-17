# Status

Last updated: 2026-12-17 (Thu), Sprint 3 (P5). Sprint 2 goal met; everything is due **Fri 18 Dec** [RP p. 4].
Job: where the group stands **right now** and what to do next. Rewritten, not appended; keep under ~100 lines.

## Current state

- Group of 6; SM = Marius Ellingsen, vara-PO = Marius Kristensen (EIER AS isn't available during the sprints). See `docs/project/Team.md`, also for the Definition of Done.
- **Backlog:** `docs/project/Backlog.md`, from the latest Scrumwise export of 14 Dec. 51 open items, 207 points: 41 in Sprint 3 and 10 in no sprint.
- **Sprint 2 done:** 187 of 198 planned points (41 items), 115 hours; velocity 75 → 187. The product now covers the landing page with 3D model, facade, map and sun; comparison; interest; pre-qualification; checkout with receipt; and Min bolig status. Numbers and the group's own account: `docs/project/Sprint2Results.md`. Minutes: `docs/meetings/11`–`17`.
- **Sprint 3 planning** was held today, but the minutes are incomplete: no sprint goal, backlog or owners (`docs/meetings/18-2026-12-14-sprint3-planning.md`). All three are settled now: backlog and owners are in Scrumwise, and the goal is below. Day plan in the minutes: Mon prototype, Tue result report, Wed process report, Thu video and reflection note (the video has since moved to Tuesday).
- **Sprint 3 goal:** a finished and approved Boligvelger, and everything for the exam delivered by Fri 18 Dec. Full wording: `docs/Timeline.md`, P5.
- **Product freeze: Mon 14 Dec, evening**, after the mobile fixes (65824). **All filming: Tue 15 Dec from 08:00**, with no separate Sprint 3 clip on Thursday (both user, 14 Dec; they replace the Thursday freeze and the Thursday video).
- **Sprint 3 backlog:** 41 items, 166 points, all with an owner in Scrumwise: 9 product items (31 points) and 32 for the exam delivery (135). Points per owner: Kaspar 46 (26 of them are the two recordings, which everyone takes part in), Marius E 27, Bendik 27, Peder 24, Jakob 22, Marius K 20. Suggested days and all dependencies: `docs/project/Sprint3Dependencies.html` (draft).
- **User tests (Sprint 2):** 7 findings taken forward, now PBIs 65821–65823 and 65827–65830 (`docs/research/Sprint2UserTests.md`).
- **Retro commitments for Sprint 3:** a "done by" day on every PBI (Bendik); closer contact on shared dependencies (Jakob).
- Word drafts of the reports, the test script and the reflection notes are in `leveranse/` (in git; main copy on Drive).
- **Sources checked (17 Dec, PBI 65916):** every citation in both reports verified; two wrong or partial ones and the leveransetest role wording need fixing, and fixes and Rubin text applied, highlighted, in `leveranse/*_kildefiks.docx` for pasting into Drive (`docs/project/SourceCheck.md`).
- **Result report reviewed (17 Dec)** against the criteria and an example result report (ER) (`docs/project/ResultReportReview.md`). **The fixes are applied in place** in `leveranse/1_Resultatrapport_kildefiks.docx` and `leveranse/2_Prosjektrapport_kildefiks.docx` (green = this round, yellow = the morning's source fixes; images, layout and the group's later Drive edits kept), with updated AI-form text in `leveranse/6_Egenerklaering_KI_tekst.docx`. They cover: Design Sprint result, group and direction, known limits, course theory, references up from 2 to 8 (result) and 7 to 9 (process), all six testers weighed equally, AI declaration in each report. Every citation re-checked (`SourceCheck.md` section 6). The AI form on Drive still says "Nei" to text, literature and data analysis; that must change before submission. **Next:** the group moves the green changes into the Drive copies (or replaces them with the repo files) and removes the highlights before submitting.

Product direction, unchanged:
- Concept **"Best of both worlds"**: building view → filter to top 3 → sun/view/plan per unit → compare → meld interesse; optional pre-qualification unlocks a Tesla-style quick checkout at salgsstart (`docs/design-sprint/README.md`).
- Sprint questions: no tutorial needed (Q3), as easy as buying a Tesla (Q1), keep buyers updated through a changing project (Q5). The group went on with Q1, and Q3 in part (`docs/design-sprint/Goals.md`). Q5 is the least built: timeline, change notices and alerts (63930–63932) are still open.
- Product goal (24 Nov): remove the need for megler contact; buyers should be sure enough to buy digitally.
- Product code: `kremflote/BorettslagetPrototype2` (local clone `Prototype2/`).

## Next steps

1. **Finish the planning** [suggestion]: put the sprint goal in the minutes (main copy on Drive) and in Scrumwise, and give each item a "done by" day in Scrumwise (S-013; only the leveransetest items have one). Change the freeze day in 65888 and 65893, which still say Thursday, and the dry-run day in 65879. Then fill in the minutes.
2. **Today:** plan the video (65861), book the leveransetest tester (65872), check the delivery rules and the deadline's time of day (65874), and get the live site up to date (65877). Later steps wait for these.
3. **Product, all today:** merge the nine product items before the freeze; what is left goes under "Veien videre". The user-test items come from real decisions, so they go first [suggestion]. 65825 (3D interiors, 8+) is a candidate for "Veien videre"; its own text says so. 63888 waits for it.
4. **Leveransetest Wed 16 Dec** (65883) on the frozen version; the dry-run (65879) is Monday evening, before the freeze. Only critical findings are fixed.
5. **Reports, video, reflection, submission:** order and dependencies in `docs/project/DeliveryPBIs.md`; requirements and evidence in `docs/project/FinalDelivery.md`. Note that parts of the result report (the test result and our own assessment) can't be finished on Tuesday.
6. Hold the Sprint 3 review and retro by Thursday, so they get into the process report.

## Open questions

- Was Dokumentasjon 3 submitted by Fri 11 Dec 15:00?
- Google Maps or not for the 2D map? Raised at the 10 Dec stand-up; no decision recorded.
- How will the AI-simulated user tests be reported? (S-010)
- Which long-term goal did the decider choose? (suggestion in `Goals.md`)
- Keep the raw Miro CSV in the repo? (`docs/Suggestions.md` S-009)

## Known issues and gotchas

- The 14 Dec export leaves out 32 finished items from Sprints 1 and 2. They are done, not deleted; see `Backlog.md`, "Not in this export".
- The Sprint 2 review minutes have a placeholder and a demo section copied from Sprint 1 (S-012). Fix before using them as an appendix.
- Repo is public: the textbook PDF and `docs/research/raw/` are git-ignored. Drive links are not copied into the repo. Think before committing case material, Scrumwise exports, or personal data.
- Pre-qualification asks for income data that round-1 interviewees would not share (C3 in `docs/design-sprint/README.md`; R5 in `docs/project/Risks.md`).
- The Design Sprint method comes from the group's Miro board, not from course material.
- The example process report (EX) is another group's work: git-ignored, and an example only, not a template.
