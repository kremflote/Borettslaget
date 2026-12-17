# Timeline

Job: what each **phase** of the course project is meant to achieve, its concrete steps, and its status. Phases are this repo's "waves". Dates from L1 p. 6 and the exam brief [EXAM pp. 1–2] (may change; check Canvas/TimeEdit/Wiseflow).

Status values: PLANNED | IN PROGRESS | DONE | DROPPED

## Rules

- Only the current phase and the next 2–3 carry full detail. A DONE phase collapses to a short outcome.
- Steps reference course docs and Scrumwise; they don't copy them. The backlog itself lives in Scrumwise.
- Steps marked **[req]** come from the course or case; the rest are **[suggestion]** and can be dropped.
- Updated by the Maintainer role (see `docs/roles/Maintainer.md`).

## Current phase

P5: Sprint 3 + submission

## Phases

### P0: Group setup [DONE]

Outcome: group of 6 formed, case Boligvelgeren (EIER AS) chosen, SM = Marius Ellingsen, tools chosen (Scrumwise, GitHub, Drive, Discord), daily stand-ups agreed. Ref: `docs/meetings/01-first-meeting.md`. Loose end: group registration and the composition rule, carried into P1.

### P1: Pre-project preparation [DONE]

Ended by date on 22 Nov. Outcome: case and team set up, interview round 1 processed (`docs/research/Findings.md`, draft `docs/research/Malgrupper.md`), draft proposal (`docs/project/Proposal.md`). Not reported to the repo: PO contact, Canvas registration/composition rule, DoD, team agreement, Scrumwise backlog, risk register, evidence log. These carry into P2–P3; check them at the start of Sprint 1.

### P2: Design Sprint, 23–27 Nov [DONE]

Outcome: concept "Best of both worlds" with sprint questions Q3, Q1, Q5, of which Q1, and Q3 in part, were taken forward (`docs/design-sprint/README.md`); prototype v1 built in React (`mariusaellingsen/Boligvelger_prototypev1`) strictly from the Miro sprint work, on purpose; tested by 4 people plus feedback from a property-development student (`docs/research/PrototypeV1Feedback.md`); Dokumentasjon 1 delivered 27 Nov [EXAM p. 1]. Group's reading: later iterations build mainly on tester feedback. Loose ends: the test didn't ask about pre-qualification, checkout or Min bolig (Q1, Q5 open); testers' new-build interest unknown; Must list, DoD, risk register and team agreement not agreed before Sprint 1.

### P3: Sprint 1, 30 Nov–4 Dec [DONE]

Outcome: planning Tue 1 Dec (`docs/meetings/05-2026-12-01-sprint1-planning.md`); sprint goal = the epics Technical foundation (62158), Flow and navigation (62255), Advanced search and filter (62291) and Unit page (62316), 15 stories, 72 points; met (review, `docs/meetings/09-2026-12-04-sprint1-review.md`). Stand-ups 2–4 Dec (`06`–`08`), retro 4 Dec (`10-2026-12-04-sprint1-retrospective.md`): Marius Kristensen acts as vara-PO; retro commitments for Sprint 2 are refinement (MK) and keeping dependency chains with one person (ME). Dokumentasjon 2 was due Fri 4 Dec 15:00 [EXAM p. 1]; whether it was submitted is not recorded here.

### P4: Sprint 2, 7–11 Dec [DONE]

Outcome: sprint goal met (review, `docs/meetings/16-2026-12-11-sprint2-review.md`): the order flow from finding a unit to a receipt, the comparison, and the landing page with a 3D model, facade and sun. 198 points planned, 187 delivered, 115 hours (`docs/project/Sprint2Results.md`). User tests with 3 real and 3 AI-simulated testers; 7 findings taken forward (`docs/research/Sprint2UserTests.md`). Stand-ups, review and retro: `docs/meetings/12`–`17`. Dokumentasjon 3 was written; whether it was submitted by Fri 11 Dec 15:00 is not recorded here. Retro commitments for Sprint 3: a "done by" day on every PBI (Bendik), and closer contact between developers who share dependencies (Jakob).

### P5: Sprint 3 + submission, 14–18 Dec [IN PROGRESS]

**Sprint goal** (set 14 Dec, after the planning meeting; wording drafted by Claude, chosen by the user):

> Etter denne sprinten har vi en ferdig og godkjent Boligvelger, og alt som skal leveres til eksamen er levert innen fredag 18. desember. Vi retter de viktigste funnene fra brukertestene og får sidene til å fungere på mobil før vi fryser produktet mandag kveld. Deretter får vi løsningen godkjent i en leveransetest, og viser resultatet og prosessen i to rapporter, en video og refleksjonsnotater.

What the course requires: final increment, a **leveransetest** [req, LT p. 3], and the final submission on **Fri 18 Dec** [RP p. 4]: result report and process report (separate PDFs), group reflection note and video in Wiseflow; individual reflection notes in Canvas [RP pp. 4–8]. Rules: `docs/course/CourseReference.md` section 5. Checklist, evidence maps, test and video plan: `docs/project/FinalDelivery.md` (draft). No process document for Sprint 3; it goes into the process report.

**Group's plan** (planning 14 Dec, `docs/meetings/18-2026-12-14-sprint3-planning.md`; the filled-in minutes have the goal and a day per item): Mon prototype PBIs, Tue result report, Wed process report, Thu video and reflection note. Changed later the same day (user): product freeze Mon evening, all filming Tue from 08:00. Where it differs from the steps below, the group's plan counts; the clashes are listed in `docs/project/DeliveryPBIs.md`.

Steps (suggested; owners per item are in `docs/project/Backlog.md`). The deadline is Friday, so the sprint's review and retro have to happen by Thursday:
1. **Mon 14:** sprint planning with the leveransetest, both reports, both reflection notes and the video as sprint backlog items, each with an owner; the course says to split anything estimated 8 or more [L2 p. 34]; the group keeps four such items whole, with its reasons in `docs/project/Team.md`. Book the leveransetest tester (EIER AS, another group, or the vara-PO, stated in the docs) [LT pp. 3–4]. Check the deadline time in Wiseflow. Agree what the AI declaration says [RP p. 4].
2. **Mon:** finish the increment, including the user-test PBIs chosen 11 Dec. Plan the video. Dry-run the leveransetest script and cut it to ~15 min [LT pp. 2, 4–5]. **Product freeze Mon 14 Dec in the evening** (user, 14 Dec); the plan per day is in `docs/project/DeliveryPBIs.md`. Start the process report now: sections 1–2 can be written from existing docs.
3. **Tue–Wed:** record the whole video from 08:00 on Tuesday (user, 14 Dec): 15–20 min, 8–10 min demo, product and process, everyone takes part [RP p. 8]. Run the leveransetest Wed on the frozen version; note + / −; get PO approval [LT pp. 3, 5]. Fix critical findings only, since the version is frozen.
4. **Wed–Thu:** write the result report (solution, leveransetest, own assessment, described appendices) [RP p. 5]. Edit the video.
5. **Thu 17:** sprint review and retro with minutes [L4 slide 45]; group reflection note (≥ 400 words) [RP p. 7]. Each member writes their own note (≥ 150 words) [RP p. 7].
6. **Fri 18:** final pass on both reports (table of contents, reference list, AI declaration, citations to course material) [RP p. 4]; submit the reports, video and group note in Wiseflow; everyone submits their individual note in Canvas.

Done when: every row in `FinalDelivery.md` section 1 is submitted.

Status 17 Dec: product frozen Mon evening after the mobile fixes; video filmed Tue; leveransetest run Wed 16 Dec on commit 9b4a65a and approved by the vara-PO (result report, appendix A). Stand-ups 15–17 Dec: on track (`docs/meetings/19`–`21`). Review 17 Dec: the group is on track for the goal, which can only be judged after Friday's delivery; wishes: more deliberate use of colour, a 3D model of the interiors; no new PBIs (`22`). Retro 17 Dec (`23`): the day plan and the dependency visualisation worked, and the Sprint 2 "done by" commitment was kept; the reports drifted between Drive and the repo, and the Sprint 2 retro actions again weren't put in Scrumwise. Four improvements for a Sprint 4 that won't happen: early quality check (Bendik), one main copy on Drive (Peder), retro actions and plan changes in Scrumwise (Marius E), a running AI log (Marius K).
