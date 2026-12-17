# Final delivery (draft)

Job: our working checklist for Sprint 3 and the final submission on **Fri 18 Dec**: what to deliver, where our evidence for each part already sits, and how to run the leveransetest. The requirements themselves live in `docs/course/CourseReference.md` section 5 (from RP and LT); this file points there and doesn't restate them. Draft by Claude (11 Dec), **not agreed by the group**.

## 1. What goes in, and where

| Deliverable | Flow | Requirement | Owner | Status |
| --- | --- | --- | --- | --- |
| Result report (PDF) | Wiseflow | [RP pp. 4–5] | Bendik, Peder (per item: `Backlog.md`) | Not started |
| Process report (PDF) | Wiseflow | [RP pp. 4, 6] | Jakob, Marius K (per item: `Backlog.md`) | Not started |
| Video, 15–20 min incl. 8–10 min demo | Wiseflow, with the reports | [RP p. 8] | Kaspar; everyone takes part | Not started |
| Group reflection note, min. 400 words | Wiseflow, one member submits | [RP p. 7] | Marius E | Not started |
| Individual reflection note, min. 150 words | **Canvas**, each member | [RP p. 7] | Everyone | Not started |
| Leveransetest, run and approved | Goes into the result report | [LT pp. 2–5; RP p. 5] | Bendik | Tester not chosen |
| Sprint 3 retro minutes | Process report appendix | [L4 slide 45] | SM | Not started |

Both reports need an AI-use declaration, a table of contents and a reference list [RP p. 4]. Time of day for the deadline: check Wiseflow.

**AI declaration:** this repo, the test compilations and several drafts were written with Claude, and 3 of 6 Sprint 2 testers were AI-simulated (S-010). Agree as a group what to declare, and say it the same way in both reports. [interp]

## 2. Result report: evidence map [RP p. 5]

| Section | Our evidence |
| --- | --- |
| 1. The solution: functional, visual, technical; where to find it; how to build it | `kremflote/BorettslagetPrototype2` (README, `AGENTS.md`); `docs/project/Architecture.md` (draft); deployed URL if there is one |
| 2. Leveransetest result | Section 4 below; filled-in script as appendix |
| 3. Own assessment: pleased with / could be better | Sprint reviews; `docs/research/Sprint2UserTests.md`; sprint questions Q1, Q3, Q5 answered or not (`docs/design-sprint/Goals.md`) |
| 4. Appendices, each **described** | Source code; the leveransetest; Design Sprint sketches and storyboard (`docs/design-sprint/`); wireframes and models; prototype v1 and its test (`docs/research/PrototypeV1Feedback.md`); interviews (`docs/research/Findings.md`, `Malgrupper.md`) |

The draft as of 17 Dec, weighed against the criteria and an example result report: `docs/project/ResultReportReview.md`.

## 3. Process report: evidence map [RP p. 6]

| Section | Our evidence |
| --- | --- |
| 1. Introduction: assignment, vision, goals, target group | `docs/project/Case.md`; product goal in `docs/Status.md`; `docs/research/Malgrupper.md` |
| 2. Iterations: Design Sprint (main results + images) | `docs/design-sprint/README.md`; Dokumentasjon 1 as appendix |
| 2. Iterations: each Scrum sprint, short | Dokumentasjon 2 and 3; `docs/meetings/` (Sprint 3: `18`–`23`); Sprint 3 goal in `docs/Timeline.md` P5 |
| 3. Process: how we used Scrum and how it changed | `docs/project/Team.md` (vara-PO, Fibonacci points, working agreements), `SprintRoutine.md`, `Tools.md`; retro commitments |
| 3. Process: choices and **deviations from recommendations, and why** | Fibonacci 8/13 items kept whole vs L2 p. 34, including three at 13 in Sprint 3 that need several members together (`docs/project/Team.md`, "Split limit"); 198 points planned in Sprint 2 vs 75 delivered in Sprint 1 (R1); team member as vara-PO; reviews in all three sprints with the team only, because EIER AS was not available (user, 16 Dec); AI-simulated testers; one Ebusiness student vs L3 slide 34 |
| 3. Process: attach backlogs, burndowns, user stories, DoD, git use, time use | Scrumwise (snapshot: `docs/project/Backlog.md`); Sprint 2 burndown, velocity and hours in `docs/project/Sprint2Results.md`, *Tid* images in Dok 3; DoD in `docs/project/Team.md`; PR history in the prototype repos. Sprint 1 burndown (Dok 2 p. 6, now figure 4 in the process report; `docs/project/img/sprint1-burndown.png`) and hours (41). GAP: Sprint 3 burndown and final hours, and the team agreement |
| 4. The road ahead | Should/Could/Not now in `docs/design-sprint/Priorities.md`; open items in `docs/project/Backlog.md` |

Graded on use of course theory and several cited sources [RP p. 4]: tie each choice to the course material (Rubin 2012, L1–L4) and cite it.

## 4. Leveransetest plan

The rules are in CourseReference section 5 [LT pp. 2–5]. The result and the script go in the **result report** [RP p. 5].

1. **Decide the tester by Monday:** EIER AS (book now), another group acting as PO, or the vara-PO. Write down which [LT p. 3].
2. **Write the script** from what is Done in Scrumwise: one numbered step per function, in the order a buyer would use them (find the building → filter → unit page → compare → meld interesse → …). Each step: what to do, what should happen, a + / − column and a comment column [LT pp. 2, 4].
3. **Dry-run it in the team** on the version to be tested; cut it to ~15 minutes [LT pp. 4–5].
4. **Run it:** one person guides, one notes + / − and comments on a separate copy [LT p. 4].
5. **Get approval:** the PO signs the filled-in copy, or record in minutes that the PO approved [LT p. 5].
6. **Fix and record:** fixes after the test are allowed [LT p. 3]; add them as PBIs in Scrumwise and say in the result report which were fixed.

## 5. Video plan

The demo can follow the leveransetest script, so it is rehearsed and shows the same flow [suggestion]. Cover what we made and how we made it, aimed at the examiners, not EIER [RP pp. 8, 10]. Record only after the product is frozen; leave a day to edit.
