# Exam delivery: order and deadlines

Job: when each delivery item (leveransetest, reports, video, reflection, submission) should be done, and what it waits for. The items themselves, with acceptance criteria, are in `Backlog.md`; Scrumwise is the source of truth.

- **Draft by Claude (14 Dec), not agreed by the group**, except the product freeze on Thursday 17 Dec at midday (user, 14 Dec). Only the leveransetest items have a day in Scrumwise so far.
- The Sprint 2 retro committed the group to a "done by" day on every item, owner Bendik (`docs/meetings/17-2026-12-11-sprint2-retrospective.md`). This table can be the starting point.
- D numbers are the old draft numbers; some Scrumwise texts still use them.
- The Word drafts are in `leveranse/` (local, not in git). Yellow text marks what is missing.

## The group's plan for the week

From the Sprint 3 planning minutes, 14 Dec (`docs/meetings/18-2026-12-14-sprint3-planning.md`):

| Day | Group's plan |
| --- | --- |
| Mon 14 | Everyone works on prototype PBIs |
| Tue 15 | Result report |
| Wed 16 | Process report |
| Thu 17 | Video and reflection note |
| Fri 18 | (not in the minutes) Deadline |

**Where this and the draft below pull apart** [interp], to settle with the group:
- The result report must hold the leveransetest result [RP p. 5], and the test is planned for Wednesday. On Tuesday the report can be written except that part (65890, 65894) and the final screenshots (65868).
- The process report must cover Sprint 3, so 65915 and the last Scrumwise evidence (65914) wait for the review and retro.
- The video demo must show the frozen version, so it can't be recorded before Thursday midday.
- The delivery rules (65874), the tester (65872) and the live site (65877) were meant for Monday, but Monday is set aside for the prototype.

## Order and dependencies (draft)

| D | Scrumwise | Item | Day | Needs |
| --- | --- | --- | --- | --- |
| D1 | 65872 | Book the tester | Mon | – |
| D22 | 65874 | Check the delivery rules in Wiseflow and Canvas | Mon | – |
| D23 | 65877 | Get the live site up to date | Mon | – |
| D2 | 65879 | Dry-run and finish the test script | Tue (in Scrumwise) | D23 |
| D9 | 65913 | Finish the Sprint 2 write-up | Tue | – |
| D11 | 65917 | Add the Design Sprint pictures | Tue | – |
| D12 | 65911 | Explain our deviations and Definition of Done | Tue | – |
| D14 | 65916 | Strengthen the theory and sources | Tue | – |
| D15 | 65861 | Plan the video | Tue | D22 |
| D3 | 65883 | Run the leveransetest and get approval | Wed (in Scrumwise) | D1, D2 |
| D16 | 65863 | Record the process part | Wed | D15 |
| D17 | **not in Scrumwise** | Rehearse the demo | Wed | D15 |
| D24 | 65881 | Agree on the AI declaration | Wed | D22 |
| D4 | 65888 | Handle the findings from the test | Thu before midday (in Scrumwise) | D3 |
| D25 | 65893 | Freeze the final version | Thu midday | D4 |
| D5 | 65868 | Finish the description of the solution | Thu | D25 |
| D6 | 65890 | Write up the leveransetest | Thu | D4 |
| D7 | 65894 | Write our own assessment of the result | Thu | D4 |
| D8 | 65896 | Collect and describe the appendices | Thu | D3 |
| D10 | 65915 | Write up Sprint 3 | Thu | Review and retro |
| D13 | 65914 | Collect the Scrumwise evidence | Thu | Review and retro |
| D18 | 65866 | Record the demo | Thu | D17, D25 |
| D20 | 65862 | Write the group reflection note | Thu | Retro |
| D21 | 65865, 65880, 65884–65887 | Write the individual reflection notes | Thu | – |
| D26 | 65876 | Package the source code | Thu | D25 |
| D19 | 65870 | Edit and export the video | Fri | D16, D18 |
| D27 | 65867 | Proofread both reports and export to PDF | Fri | D5–D14, D24 |
| D28 | 65869 | Submit the delivery | Fri | D19, D20, D26, D27 |

**Thursday is full.** Product work that isn't merged by the freeze goes under "Veien videre" in the process report.

**To decide:** the review and retro are normally on Friday. Their results must be in the process report, so Thursday is safer.

**D17, the one draft item not in Scrumwise.** As a presenter, I want a rehearsed demo, so that it shows the product without stops.
- The demo follows a buyer's path; the leveransetest script can be reused.
- It's clear when the Demo panel is used and how that is explained.
- A full run takes 8–10 minutes.
- The path is checked once more on the frozen version before recording.
