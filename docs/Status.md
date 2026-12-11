# Status

Last updated: 2026-12-11, end of Sprint 2 (P4): user tests compiled. Sprint 1 goal met (review 4 Dec); Sprint 2 planned 7 Dec.
Job: where the group stands **right now** and what to do next. Rewritten, not appended; keep under ~100 lines.

## Current state

- Group of 6; SM = Marius Ellingsen. See `docs/project/Team.md`.
- **Design Sprint done** (Dokumentasjon 1 delivered 27 Nov). Prototype v1 (React, `mariusaellingsen/Boligvelger_prototypev1`) tested by 4 people, plus written feedback from a property-development student; summary in `docs/research/PrototypeV1Feedback.md`. The testers weren't asked about pre-qualification, checkout or Min bolig, so Q1 and Q5 are open.
- Concept: **"Best of both worlds"**: building view → filter to top 3 → sun/view/plan per unit → compare → **meld interesse**; optional pre-qualification unlocks a Tesla-style quick checkout at salgsstart. The storyboard is the initial portal flow. Overview: `docs/design-sprint/README.md`.
- Sprint questions chosen by the decider: no tutorial needed (Q3), as easy as buying a Tesla (Q1), keep buyers updated through a changing project (Q5). `docs/design-sprint/Goals.md`.
- Decisions 24 Nov (Marius E): direct purchase, not ansiennitet; interest first, checkout only at salgsstart for voluntarily pre-qualified users (consent to salary info + credit check, lånebevis upload); sun stays core because round-1 interviewees were mostly not new-build seekers; Should/Could/Not now set in `docs/design-sprint/Priorities.md`.
- **Decisions 30 Nov** (group, reported by the user): rebuild the prototype from scratch; advanced filters; sun in several views. Epics and stories for the rebuild live in Scrumwise. The rebuild gets its own public repo `kremflote/BorettslagetPrototype2` (local `Prototype2/`) with an agent setup in its `AGENTS.md` (1 Dec).
- Drafts by Claude, not agreed: Must list and test plan (`docs/design-sprint/Priorities.md`), wireframes (`docs/design-sprint/Wireframes.md`), models (`docs/design-sprint/Models.md`), architecture (`docs/project/Architecture.md`).
- Product goal (24 Nov): remove the need for megler contact; buyers should be sure enough to buy digitally. Savings = saved megler fees.
- Remaining conflict: pre-qualification asks for income data that round-1 interviewees would not share (C3 in `docs/design-sprint/README.md`); test it with target users.
- Earlier drafts still stand as background: `docs/research/Findings.md`, `docs/research/Malgrupper.md`, `docs/project/Proposal.md`.
- **Sprint 2** (`docs/meetings/11-2026-12-07-sprint2-planning.md`): goal is a rudimentary full order flow (find a unit, register interest), comparison, and the landing page with a 3D model and sun. 42 items, 198 points in Scrumwise (`exports/2026-12-07-scrumwise-sprint2.csv`), against 72 points in Sprint 1. The export is the sprint backlog (user, 7 Dec); the meeting notes list a slightly different set of items (see their header). Order and dependencies, including 20 links inferred by Claude and not yet checked by the group: `docs/project/Sprint2Dependencies.html`.
- **PO:** EIER AS is not available during the sprints, so Marius Kristensen acts as vara-PO (`docs/project/Team.md`). The DoD requires a review by the PO. Risk register: `docs/project/Risks.md`; R2, R4, R6 and R8 were reviewed at the Sprint 1 retro (4 Dec). Not agreed yet: team agreement.

## Next steps

1. Run Sprint 2 by the retro commitments: refinement and acceptance criteria before starting work (MK); dependency chains with one person (ME); move cards and log time as you go so the burndown is accurate (`docs/meetings/10-2026-12-04-sprint1-retrospective.md`).
2. Check the sprint scope against Sprint 1: 198 points is almost three times the 72 delivered, and 13 items are estimated 8, which L2 p. 34 marks as a size to split [L2 p. 34] (R1 in `docs/project/Risks.md`). Interpretation by Claude, not a group decision.
3. Fill in the missing parts of the planning minutes (acceptance criteria section, points, assignees) before they go into Dok 3.
4. User tests run (64323, 64324, 63933): 3 real + 3 AI-simulated testers, compiled in `docs/research/Sprint2UserTests.md`. **Decided 11 Dec:** take forward U2 (find the 3D model), U4 (comparison, renamed "Sammenlign"), U5 (sun date), U7 (Min bolig preview, maybe a generated thumbnail once an interior-model PBI exists; not planned yet), U10 (browse intro), remember the map/3D toggle in local storage, and a simple outside 3D render on the unit page. Still to do: create these PBIs in Scrumwise; decide how to report the simulated tests; the way to Kjøp and the lånebevis result are fixed in later versions, so retest "ready to buy" end to end; recruit new-build seekers for Sprint 3 (R3).
5. Review and retro with minutes, then submit Dokumentasjon 3 as one PDF by **Fri 11 Dec 15:00** (`docs/course/CourseReference.md` section 5).
6. **Sprint 3 (14–18 Dec) is the last week; everything is due Fri 18 Dec** [RP p. 4]: result report and process report (separate PDFs, each with AI declaration, table of contents and reference list), group reflection note (≥ 400 words) and a 15–20 min video in Wiseflow; individual reflection notes (≥ 150 words) in Canvas [RP pp. 4–8]. Plus a **leveransetest** before the reports [LT p. 3]. Plan per day in `docs/Timeline.md` P5; checklist and evidence maps in `docs/project/FinalDelivery.md` (draft). Before Monday: choose and book the leveransetest tester (EIER AS, another group, or the vara-PO); check the deadline time in Wiseflow.

## Open questions

- Which long-term goal did the decider choose? (suggestion in `Goals.md`)
- Keep the raw Miro CSV in the repo? (`docs/Suggestions.md` S-009)
- Are all unmarked interview write-ups real? (S-007)

## Known issues and gotchas

- Repo is public: the textbook PDF and `docs/research/raw/` are git-ignored. Drive links are not copied into the repo. Think before committing case material, Scrumwise exports, or personal data.
- The Design Sprint method comes from the group's Miro board, not from course material. Exam brief (EXAM), leveransetest (LT) and report/presentation slides (RP) are in `sources/`; only the deadline's time of day and the AI declaration form are still unknown.
- The example process report (EX) is another group's work: git-ignored, and an example only, not a template.
