# Meeting 04: Sprint 1 planning (proposed agenda)

- Date: 2026-11-30, whole team (6), no PO. No fixed end time; estimates below add up to ~3 h.
- Status: **proposal** by the Advisor, 2026-11-30. Replace the skeleton at the bottom with the minutes after the meeting.
- Based on: exam description `[EXAM]` (`sources/Prosjekteksamen i emnet PRO203 ... .pdf`), the tester feedback on prototype v1 (`sources/Tilbakemelding – test av boligvelgeren.pdf`, 4 testers), `docs/Status.md`, `docs/design-sprint/Priorities.md`.
- Product code: `mariusaellingsen/Boligvelger_prototypev1` (React), decided as the Sprint 1 base.

## Why this meeting matters for grading

**Dokumentasjon 2 is due Fri 4 Dec 15:00**, one PDF [EXAM p. 1]. It must contain:

| Required in Dok 2 [EXAM p. 1] | Where it comes from | Start it |
| --- | --- | --- |
| Team name and all members | Agree the team name today | Today |
| Product backlog at sprint end | Scrumwise | Today |
| Sprint goals, and whether they were met | Item 7 below | Today |
| Burndown chart image | Scrumwise; needs tasks with hour estimates, updated daily [L4 slides 15–17] | Today |
| **Time list** (Scrumwise menu *Tid*) showing time per task | Everyone logs time in Scrumwise | **Today, including this meeting** |
| Minutes: sprint planning + review meeting(s) | Minute-taker today; review before Fri 15:00 | Today |
| Minutes: retrospective | Retro before Fri 15:00 | Thursday/Friday |

Dok 3 is due Fri 11 Dec 15:00 with the same content [EXAM p. 2]. Process is ~50% of the grade and lists understanding of Scrum, planning time and resources, **risk assessment**, use of Scrumwise and version control, collaboration and reflection notes [EXAM p. 2].

## Agenda

| # | Est. | Item | Output |
| --- | --- | --- | --- |
| 1 | 10 | Check-in, minute-taker, time logging | Minute-taker named; everyone logs time in Scrumwise; team name for the reports |
| 2 | 15 | **Who acts as PO** | Decision + name |
| 3 | 30 | Tester feedback on prototype v1 | Top problems agreed; candidate backlog items |
| 4 | 25 | Working basics: DoD, sprint week, team agreement | Agreed DoD; event days and times; capacity per person |
| 5 | 15 | Risk register, first version | 5–8 risks with likelihood, impact, owner, action |
| 6 | 40 | Product backlog in Scrumwise | Product goal; ordered stories with acceptance criteria and 0–5 estimates |
| 7 | 40 | Sprint 1 planning | Sprint goal; sprint backlog; tasks with hour estimates and owners |
| 8 | 5 | Wrap-up | Action list; who compiles Dok 2 |

## Notes per item

**1. Check-in.** The SM writes the minutes by team agreement (`docs/project/Team.md`); confirm or hand it to someone else, since the SM also facilitates. Time spent on this meeting belongs in the time list; create a task such as "Sprint planning" so it can be logged [interp]. Whether non-product work goes in the sprint backlog is a discussion question in the course with no answer given [L4 slide 7]. Dok 2 needs time per task, which favours putting it in [interp].

**2. Who acts as PO.** In this course the PO is the company contact or a delegated Kristiania assistant [L1 p. 21]. The SM cannot also be PO [L1 p. 22], so not Marius E. **Conflict:** EIER is now unavailable for the rest of the project, so the course's default can't be met. Options:

| Option | For | Against |
| --- | --- | --- |
| A. One team member is stand-in PO (orders the backlog, accepts or rejects "Done", runs the review) | Clear accountability; a stand-in who ticks off "Done" is a lecture tip [L4 slide 23]; easy to describe in the process report | That person has less dev capacity and judges the team's own work |
| B. Claude as PO | Always available, can draft the backlog | Can't attend the review or the retro; the group must own its decisions (AGENTS.md); harder to defend as Scrum understanding [interp] |
| C. A (human PO) + Claude as the PO's assistant: drafts stories, acceptance criteria and ordering for the PO to approve | Keeps a human decider, saves the PO time | Have to be open in the report about what Claude drafted |

[suggestion] Option C. Also ask the lecturer whether a Kristiania assistant can be PO, and write down that EIER dropped out. The process report needs that for its risk and reflection sections.

**3. Tester feedback.** Summary of the 4 testers (anonymised; counts out of 4):

| Theme | Feedback | Count |
| --- | --- | --- |
| Withdraw interest | No way to undo a registered interest | 4 |
| Confirm before sending | Want to see which units the interest covers before the form is sent | 2 |
| Interest on several units at once / from the building view | Registering one by one is tedious; want to register from "Velg bolig" without opening each unit | 2 |
| Favourites vs comparison | Confusing as two things; merge them or put one under the other. Named as **fix first** by 1–2 | 2 |
| Remove button in comparison | Hard to see | 2 |
| Filter | Units outside the filter and sold units can still be clicked; "bare ledige" works oddly; want more advanced filters | 2–3 |
| Too many steps | Many steps before you can see inside a unit | 2 |
| Landing page | Felt odd or unnatural; one suggests replacing the slider there | 2 |
| Sun | **Split**: 2 liked it (one wants sun per room and more angles), 2 found it pointless; one cares only about sun for their own unit | 2 vs 2 |
| Works well | Comparison, overview once inside a unit, design; worked on mobile Safari; no bugs found | — |

What the test did **not** cover [interp]:
- Pre-qualification, quick checkout and "Min bolig" were in the prototype but the form didn't ask about them, so sprint questions **Q1** (as easy as buying a Tesla) and **Q5** (keep buyers updated) are still open. Q3 (no tutorial needed) is mostly supported, except for the landing page.
- We don't know if the testers are looking at new-build projects. The day-4 plan asked for that (`docs/design-sprint/Priorities.md`). Conflict C3 (income data) is still untested.
- 4 testers, not the ~5 planned.

Decision to make: does sun stay core? It was kept on 24 Nov because round-1 interviewees weren't new-build seekers; this feedback is split. Options: keep it as is; move it into the unit page only ("for my unit"); or test it again with new-build seekers before changing it. That is the group's call.

**4. Working basics.** None of these are agreed yet.
- **DoD**: one for the whole increment; each story gets its own acceptance criteria [L2 pp. 10–13]. Draft to discuss [suggestion]: *code on `main` via a reviewed pull request; meets the acceptance criteria; runs without errors on desktop Chrome and Firefox; tested by someone who didn't build it; Scrumwise updated.*
- **Sprint week**: draft in `docs/project/SprintRoutine.md`. **Change needed:** the draft puts review and retro on Friday, but Dok 2 is due **Fri 15:00** and needs both sets of minutes [EXAM p. 1]. Options: review and retro Thursday afternoon, or Friday morning, then compile the PDF before 15:00.
- **Daily scrum**: fixed time, 15 min [L4 slide 11].
- **Capacity**: hours per person this week. You need it to plan [L1 p. 27].
- **Team agreement**: decision rule, and what to do about lateness or absence [L4 slide 10].

**5. Risk register.** It's assessed [EXAM p. 2] and the course gives no method (S-002). Candidate risks: no PO; testers who aren't the target group; scope too big for 3 one-week sprints; little React experience among cybersec/e-business members; Dok deadlines colliding with the review and retro; personal data in the public context repo [suggestion]. A simple table is enough: risk, likelihood, impact, action, owner.

**6. Product backlog.** Scrumwise is empty. Sources: the Must/Should lists (`docs/design-sprint/Priorities.md`) and the feedback in item 3. Write stories with acceptance criteria and estimate them 0–5; anything above 5 gets split (`docs/project/Team.md`). The PO (item 2) orders them. [suggestion] Make the tester fixes stories of their own, so the backlog shows that you inspect and adapt.

**7. Sprint 1 planning.** Sprint goal + sprint backlog from PO priorities, capacity and the current product [L1 p. 27; L2 pp. 26–30]. Suggested goals, to choose from or rewrite:
- *"A buyer can find, compare and register interest in the right units without help, and can change their mind."* Covers the interest flow, merging favourites and comparison, filter behaviour and fewer steps. The direct answer to the feedback.
- Or the same, plus *"…and we have tested pre-qualification and Min bolig with new-build seekers"*: adds test round 2 for Q1/Q5.

Break items into tasks with hour estimates so the burndown works; it tracks remaining hours [L4 slide 15]. Avoid the known week-1 burndown problems: split large tasks, start coding early, test during the week [L4 slide 17]. Pick tasks outside your comfort zone too [L4 slide 12]. The cybersec members could own the privacy side of pre-qualification (consent, lånebevis upload, credit check) [suggestion].

**8. Wrap-up.** Action list with owner and date. Name who compiles Dok 2 and when the PDF draft is ready (e.g. Thu evening).

---

## Minutes (fill in during the meeting)

- Present:
- Minute-taker:
- Team name:
- PO decision:
- Feedback decisions (incl. sun):
- DoD:
- Sprint week (daily time, review, retro):
- Capacity:
- Risks recorded:
- Sprint goal:
- Sprint backlog (stories, points):
- Actions (who, what, by when):
