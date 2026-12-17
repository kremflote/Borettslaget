# Exam delivery: order and deadlines

Job: when each delivery item (leveransetest, reports, video, reflection, submission) should be done, and what it waits for. The items themselves, with acceptance criteria, are in `Backlog.md`; Scrumwise is the source of truth.

- **Draft by Claude (14 Dec), not agreed by the group**, except these, decided by the user on 14 Dec: the **product freeze is Monday 14 Dec in the evening** (moved from Thursday 17 Dec at midday), with the mobile fixes (65824) done before it, and the **whole video is recorded on Tuesday 15 Dec from 08:00**, with no separate clip on Thursday. Only the leveransetest items have a day in Scrumwise so far.
- The Sprint 2 retro committed the group to a "done by" day on every item, owner Bendik (`docs/meetings/17-2026-12-11-sprint2-retrospective.md`). This table can be the starting point.
- D numbers are the old draft numbers; some Scrumwise texts still use them.
- Owners are set in Scrumwise: see `Backlog.md`. All dependencies, with one row per owner: `Sprint3Dependencies.html` (the days there are a draft).
- The Word drafts are in `leveranse/` (in git; main copy on Drive). Each report has a legend at the top: yellow = source fixes and what is missing, green = the review against the example report, turquoise = the Sprint 3 minutes and Dokumentasjon 2 (17 Dec evening).

## The group's plan for the week

From the Sprint 3 planning minutes, 14 Dec (`docs/meetings/18-2026-12-14-sprint3-planning.md`), with the later decisions from the same day added. The minutes put the video on Thursday; that no longer holds.

| Day | Group's plan |
| --- | --- |
| Mon 14 | Everyone works on prototype PBIs; mobile fixes and product freeze in the evening (added) |
| Tue 15 | All filming, from 08:00 (added); result report |
| Wed 16 | Process report |
| Thu 17 | Reflection note (the minutes also have the video here) |
| Fri 18 | (not in the minutes) Deadline |

**Where this and the draft below pull apart** [interp], to settle with the group:
- The result report must hold the leveransetest result [RP p. 5], and the test is planned for Wednesday. On Tuesday the report can be written except that part (65890, 65894). The final screenshots (65868) can be taken, since the version is frozen.
- The process report must cover Sprint 3, so 65915 and the last Scrumwise evidence (65914) wait for the review and retro.
- The dry-run is moved to Monday (user, 14 Dec). It is placed in the evening, before the freeze, so faults it finds can still be fixed [suggestion]. The leveransetest comes after the freeze and the filming. Only critical findings are fixed, and the video shows the version from before any fixes.
- All filming is on Tuesday (user, 14 Dec), before the Sprint 3 review and retro. The video therefore says only what Sprint 3 is for and what was changed before the freeze. Results and lessons from Sprint 3 go in the process report (65915). This fits 65863, which says claims about Sprint 3 wait until the retro or are recorded separately.
- Wednesday is the reserve day for retakes [suggestion].
- The delivery rules (65874), the tester (65872) and the live site (65877) must be done on Monday too, beside the prototype work.
- 65888 and 65893 in Scrumwise still name Thursday at midday as the freeze.

## Order and dependencies (draft)

| D | Scrumwise | Item | Day | Needs |
| --- | --- | --- | --- | --- |
| D1 | 65872 | Book the tester | Mon | – |
| D22 | 65874 | Check the delivery rules in Wiseflow and Canvas | Mon | – |
| D23 | 65877 | Get the live site up to date | Mon | – |
| D15 | 65861 | Plan the video | Mon | D22 |
| D2 | 65879 | Dry-run and finish the test script | Mon evening, before the freeze (Scrumwise: Tue) | Product items, D23 |
| D25 | 65893 | Freeze the final version | Mon evening | Product items, D2, D23 |
| D17 | **not in Scrumwise** | Rehearse the demo | Tue, before recording | D15, D25 |
| D16 | 65863 | Record the process part | Tue from 08:00 | D15 |
| D18 | 65866 | Record the demo | Tue from 08:00 | D17, D25 |
| D5 | 65868 | Finish the description of the solution | Tue | D25 |
| D3 | 65883 | Run the leveransetest and get approval | Wed (in Scrumwise) | D1, D2, D25 |
| D4 | 65888 | Handle the findings from the test | Wed (Scrumwise: Thu before midday) | D3 |
| D9 | 65913 | Finish the Sprint 2 write-up | Wed | – |
| D11 | 65917 | Add the Design Sprint pictures | Wed | – |
| D12 | 65911 | Explain our deviations and Definition of Done | Wed | – |
| D24 | 65881 | Agree on the AI declaration | Wed | D22 |
| D26 | 65876 | Package the source code | Wed | D25 |
| D6 | 65890 | Write up the leveransetest | Thu | D4 |
| D7 | 65894 | Write our own assessment of the result | Thu | D3 |
| D8 | 65896 | Collect and describe the appendices | Thu | D3 |
| D10 | 65915 | Write up Sprint 3 | Thu | D13, review and retro |
| D13 | 65914 | Collect the Scrumwise evidence | Thu | Review and retro |
| D14 | 65916 | Strengthen the theory and sources | Thu | – |
| D19 | 65870 | Edit and export the video | Thu | D16, D18, D22 |
| D20 | 65862 | Write the group reflection note | Thu | Retro |
| D21 | 65865, 65880, 65884–65887 | Write the individual reflection notes | Thu | – |
| D27 | 65867 | Proofread both reports and export to PDF | Fri | D5–D14, D24 |
| D28 | 65869 | Submit the delivery | Fri | D19, D20, D21, D26, D27 |

**Monday is full.** Product work that isn't merged by the freeze goes under "Veien videre" in the process report.

**To decide:** the review and retro are normally on Friday. Their results must be in the process report, so Thursday is safer.

**D17, the one draft item not in Scrumwise.** As a presenter, I want a rehearsed demo, so that it shows the product without stops.
- The demo follows a buyer's path; the leveransetest script can be reused.
- It's clear when the Demo panel is used and how that is explained.
- A full run takes 8–10 minutes.
- The path is checked once more on the frozen version before recording.
