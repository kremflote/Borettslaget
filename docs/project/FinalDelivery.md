# Final delivery (draft)

Job: our working checklist for Sprint 3 and the final submission: what to deliver, where our evidence for each part already sits, and how to run the leveransetest. Course requirements themselves live in `docs/course/CourseReference.md` section 5; this file points there and doesn't restate them. Draft by Claude (11 Dec), **not agreed by the group**.

## 1. What goes in

| Deliverable | Requirement | Owner | Status |
| --- | --- | --- | --- |
| Leveransetest, run and approved | CourseReference §5 "Leveransetest" [LT pp. 2–5] | ? | Not started |
| Project result report | [EXAM p. 2] | ? | Not started |
| Project process report | [EXAM p. 2] | ? | Not started |
| Reflection video of the solution | [EXAM p. 2]; length not given | ? | Not started |
| Shared reflection note | [L1 p. 10]; whether it is part of the process report is not stated | ? | Not started |
| Individual reflection note, one each, own flow | [EXAM p. 2] | Everyone | Not started |
| Retro minutes for Sprint 3 | [L4 slide 45] | SM | Not started |

Deadline: "according to Wiseflow" [EXAM p. 2]; L1 p. 6 puts submission in 14–18 Dec. **Check Wiseflow first thing in Sprint 3.**

## 2. Process report: evidence map

Outline borrowed from the example report (EX), which is only an example [CourseReference §5]. Process weighs ~50% [L1 p. 10], so every section should show a decision, why it was made, and what changed afterwards.

| Section | Our evidence |
| --- | --- |
| Introduction: customer, problem, target group, vision | `docs/project/Case.md`; product goal in `docs/Status.md`; `docs/research/Malgrupper.md` |
| About us: members, programmes, roles | `docs/project/Team.md` (incl. vara-PO arrangement and the composition risk) |
| Steering documents: risks, agreements, DoD | `docs/project/Risks.md`; working agreements in `Team.md`. GAP: team agreement and full DoD wording are not in the repo |
| Research before the Design Sprint | `docs/research/Findings.md`, `InterviewGuide.md` |
| Design Sprint: ideas, choices, what we'd change | `docs/design-sprint/README.md`; Dokumentasjon 1 |
| Sprint 1 | `docs/meetings/` files 04–10; Dokumentasjon 2; `docs/research/PrototypeV1Feedback.md` |
| Sprint 2 | `docs/meetings/11-2026-12-07-sprint2-planning.md`; `exports/2026-12-07-scrumwise-sprint2.csv`; `docs/research/Sprint2UserTests.md`; Dokumentasjon 3. GAP: Sprint 2 review and retro minutes are not in the repo yet |
| Sprint 3 | Leveransetest result; Sprint 3 minutes (to come) |
| Method: how we used Scrum, how it changed | `docs/project/SprintRoutine.md`, `Tools.md`; retro commitments (refinement, dependency chains, story-point scale change in `Team.md`) |
| Reflection, learning, what we'd do differently | Retro minutes; Sprint 1 vs Sprint 2 scope (72 vs 198 points); simulated vs real testers (S-010) |
| Sources and appendices | Cite course sources and Rubin (2012); attach Dok 1–3, burndowns, prototype links |

Assessment hooks to cover explicitly [L1 p. 10]: risk assessment, Scrumwise use, version-control use (`kremflote/BorettslagetPrototype2`), collaboration, time and resource planning.

## 3. Leveransetest plan

Steps in order; the rules are in CourseReference §5 [LT pp. 2–5].

1. **Decide the tester today or Monday**: EIER AS (book now), another group acting as PO, or the vara-PO. Write down which [LT p. 3].
2. **Write the script** from what is Done in Scrumwise: one numbered step per function, in the order a buyer would use them (find the building → filter → unit page → compare → meld interesse → …). Each step: what to do, what should happen, a + / − column, a comment column [LT pp. 2, 4].
3. **Dry-run it in the team** on the version to be tested; cut it to ~15 minutes [LT pp. 4–5].
4. **Run it**: one person guides, one notes + / − and comments, on a separate copy [LT p. 4].
5. **Get approval**: PO signs the filled-in copy, or record in minutes that the PO approved [LT p. 5].
6. **Fix and record**: fixes after the test are allowed [LT p. 3]; put them as PBIs in Scrumwise and say in the report which were fixed.
