# Timeline

Job: what each **phase** of the course project is meant to achieve, its concrete steps, and its status. Phases are this repo's "waves". Dates from L1 p. 6 and the exam brief [EXAM pp. 1–2] (may change; check Canvas/TimeEdit/Wiseflow).

Status values: PLANNED | IN PROGRESS | DONE | DROPPED

## Rules

- Only the current phase and the next 2–3 carry full detail. A DONE phase collapses to a short outcome.
- Steps reference course docs and Scrumwise; they don't copy them. The backlog itself lives in Scrumwise.
- Steps marked **[req]** come from the course or case; the rest are **[suggestion]** and can be dropped.
- Updated by the Maintainer role (see `docs/roles/Maintainer.md`).

## Current phase

P4: Sprint 2

## Phases

### P0: Group setup [DONE]

Outcome: group of 6 formed, case Boligvelgeren (EIER AS) chosen, SM = Marius Ellingsen, tools chosen (Scrumwise, GitHub, Drive, Discord), daily stand-ups agreed. Ref: `docs/meetings/01-first-meeting.md`. Loose end: group registration and the composition rule, carried into P1.

### P1: Pre-project preparation [DONE]

Ended by date on 22 Nov. Outcome: case and team set up, interview round 1 processed (`docs/research/Findings.md`, draft `docs/research/Malgrupper.md`), draft proposal (`docs/project/Proposal.md`). Not reported to the repo: PO contact, Canvas registration/composition rule, DoD, team agreement, Scrumwise backlog, risk register, evidence log. These carry into P2–P3; check them at the start of Sprint 1.

### P2: Design Sprint, 23–27 Nov [DONE]

Outcome: concept "Best of both worlds" with sprint questions Q3, Q1, Q5 (`docs/design-sprint/README.md`); prototype v1 built in React (`mariusaellingsen/Boligvelger_prototypev1`) strictly from the Miro sprint work, on purpose; tested by 4 people plus feedback from a property-development student (`docs/research/PrototypeV1Feedback.md`); Dokumentasjon 1 delivered 27 Nov [EXAM p. 1]. Group's reading: later iterations build mainly on tester feedback. Loose ends: the test didn't ask about pre-qualification, checkout or Min bolig (Q1, Q5 open); testers' new-build interest unknown; Must list, DoD, risk register and team agreement not agreed before Sprint 1.

### P3: Sprint 1, 30 Nov–4 Dec [DONE]

Outcome: planning Tue 1 Dec (`docs/meetings/05-2026-12-01-sprint1-planning.md`); sprint goal = the epics Technical foundation (62158), Flow and navigation (62255), Advanced search and filter (62291) and Unit page (62316), 15 stories, 72 points; met (review, `docs/meetings/09-2026-12-04-sprint1-review.md`). Stand-ups 2–4 Dec (`06`–`08`), retro 4 Dec (`10-2026-12-04-sprint1-retrospective.md`): Marius Kristensen acts as vara-PO; retro commitments for Sprint 2 are refinement (MK) and keeping dependency chains with one person (ME). Dokumentasjon 2 was due Fri 4 Dec 15:00 [EXAM p. 1]; whether it was submitted is not recorded here.

### P4: Sprint 2, 7–11 Dec [IN PROGRESS]

Goal: next increment; apply retro actions from Sprint 1; **Dokumentasjon 3** by Fri 11 Dec 15:00, same content as Dok 2 [req, EXAM p. 2]. Planning held Mon 7 Dec (`docs/meetings/11-2026-12-07-sprint2-planning.md`). Sprint goal (minutes, paraphrased): a rudimentary full order flow so a user can find a unit and register interest, plus a comparison function and the main landing page with a 3D model of the building and its sun conditions. Sprint backlog at planning: 42 items, 198 points (`exports/2026-12-07-scrumwise-sprint2.csv`; Scrumwise is the source of truth). Includes pre-qualification, checkout, Min bolig and three user tests of 2 people each, so Q1 and Q5 can be tested this sprint.

Steps:
1. Every day: daily scrum; log time in Scrumwise (*Tid*); keep the board and burndown current (retro: update progress on long PBIs) (L4 slides 14–17).
2. Midweek: deploy and run the user tests (64326, 63933, 64323, 64324); recruit people looking at new-build units (R3). Run around 10 Dec: 3 real and 3 AI-simulated testers, findings in `docs/research/Sprint2UserTests.md`; no tester was stated to be looking at new-build units. Group chose 7 findings to take forward on 11 Dec (same file).
3. Before Fri 15:00: sprint review (L4 slides 22–25) and retrospective (L4 slide 45), both with minutes.
4. Compile Dok 3 as one PDF: team name and members, backlog at sprint end, sprint goals and whether met, burndown image, time-list image, planning + review + retro minutes [EXAM p. 2]. One member submits in Canvas.

Done when: Dok 3 submitted, increment reviewed, retro actions recorded for Sprint 3.

### P5: Sprint 3 + submission, 14–18 Dec [PLANNED]

Goal: final increment, a **leveransetest** [req, LT p. 3], and the final submission on **Fri 18 Dec** [RP p. 4]: result report and process report (separate PDFs), group reflection note and video in Wiseflow; individual reflection notes in Canvas [RP pp. 4–8]. Rules: `docs/course/CourseReference.md` section 5. Checklist, evidence maps, test and video plan: `docs/project/FinalDelivery.md` (draft). No process document for Sprint 3; it goes into the process report.

Steps (suggested; owners not set). The deadline is Friday, so the sprint's review and retro have to happen by Thursday:
1. **Mon 14:** sprint planning with the leveransetest, both reports, both reflection notes and the video as sprint backlog items, each with an owner; split anything estimated 8 or more [L2 p. 34]. Book the leveransetest tester (EIER AS, another group, or the vara-PO, stated in the docs) [LT pp. 3–4]. Check the deadline time in Wiseflow. Agree what the AI declaration says [RP p. 4].
2. **Mon–Thu:** finish the increment, including the user-test PBIs chosen 11 Dec. **Product freeze Thu 17 Dec at midday** (user, 14 Dec); the plan per day is in `docs/project/DeliveryPBIs.md`. Start the process report now: sections 1–2 can be written from existing docs.
3. **Tue–Wed:** write the leveransetest script from Done items, dry-run it, cut it to ~15 min [LT pp. 2, 4–5]. Run it Wed; note + / −; get PO approval [LT pp. 3, 5]. Fix what you can.
4. **Wed–Thu:** write the result report (solution, leveransetest, own assessment, described appendices) [RP p. 5]. Plan and record the video: 15–20 min, 8–10 min demo, product and process, everyone takes part [RP p. 8].
5. **Thu 17:** sprint review and retro with minutes [L4 slide 45]; group reflection note (≥ 400 words) [RP p. 7]. Each member writes their own note (≥ 150 words) [RP p. 7].
6. **Fri 18:** final pass on both reports (table of contents, reference list, AI declaration, citations to course material) [RP p. 4]; submit the reports, video and group note in Wiseflow; everyone submits their individual note in Canvas.

Done when: every row in `FinalDelivery.md` section 1 is submitted.
