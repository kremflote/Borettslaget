# Exam delivery: epics and PBIs (draft)

Job: suggested epics and PBIs for the Sprint 3 work that isn't product code: leveransetest, reports, video, reflection notes and submission. Draft by Claude (14 Dec), **not agreed by the group**, except the product freeze on Thursday 17 Dec at midday (user, 14 Dec). Scrumwise holds the real backlog once items are entered.

- Requirements are in `docs/course/CourseReference.md` section 5; the checklist of evidence is in `FinalDelivery.md`.
- D1–D28 are only draft numbers. Estimates and assignees are left to the team at planning.
- **Day** is the latest day the item should be done [suggestion]. "Needs" lists what must be done first.
- The Word drafts are in `leveranse/`. Yellow text marks what is missing.

## Order across the week

| Day | Done by the end of the day |
| --- | --- |
| Mon 14 | Delivery rules checked, tester booked, live site up to date (D1, D22, D23) |
| Tue 15 | Test script dry-run, video planned, Sprint 2 write-up, Design Sprint part, deviations and DoD (D2, D9, D11, D12, D14, D15) |
| Wed 16 | Leveransetest run, AI declaration, process part recorded, demo rehearsed (D3, D16, D17, D24) |
| Thu 17 | Before midday: fixes in. **Midday: version frozen.** After: demo recorded, Sprint 3 review and retro held, all report text, reflection notes (D4, D5, D6, D7, D8, D10, D13, D18, D20, D21, D25, D26) |
| Fri 18 | Video edited, reports proofread, everything submitted (D19, D27, D28) |

**Thursday is full.** The freeze also ends the product work, including the six Sprint 2 findings not merged by 14 Dec. Anything unfinished then goes under "Veien videre" in the process report.

The demo, the final screenshots and the code package all wait for the freeze, and the video is edited on Friday.

**To decide at planning:** the review and retro are normally on Friday. Their results must be in the process report, so Thursday is safer.

## Epic 1: Leveransetest

| # | PBI | Day | Needs |
| --- | --- | --- | --- |
| D1 | Book the tester | Mon | – |
| D2 | Dry-run and finish the test script | Tue | D23 |
| D3 | Run the leveransetest and get approval | Wed | D1, D2 |
| D4 | Handle the findings from the test | Thu | D3 |

**D1 Book the tester**
As a group, we want the most independent tester we can get, so that the approval means something.
- EIER AS is asked first, then another group. The vara-PO is the backup. [LT pp. 3–4]
- Name, role, time and place (or call link) are agreed.

**D2 Dry-run and finish the test script**
As a test lead, I want a script that works, so that the test runs without surprises. [LT p. 4]
- Two members go through `3_Leveransetest_skjema.docx` on the live site.
- Steps that don't match the product are corrected.
- The test takes about 15 minutes. [LT p. 5]
- The same script is in appendix A of the result report.

**D3 Run the leveransetest and get approval**
As a product owner, I want to go through the solution point by point, so that I can approve it or say what's missing.
- One member leads, and another notes + / − and comments. [LT p. 4]
- Every step has a result.
- The date, version, and the tester's name and role are filled in.
- The product owner has signed, or the approval is recorded in minutes. [LT p. 5]

**D4 Handle the findings from the test**
As a product owner, I want to know what happens to my feedback, so that I can trust the result.
- Every minus is fixed, or has a reason for not being fixed.
- Fixes are entered in Scrumwise.
- Fixes are in before the version is frozen on Thursday at midday.

## Epic 2: Result report

| # | PBI | Day | Needs |
| --- | --- | --- | --- |
| D5 | Finish the description of the solution | Thu | D25 |
| D6 | Write up the leveransetest | Thu | D4 |
| D7 | Write our own assessment of the result | Thu | D4 |
| D8 | Collect and describe the appendices | Thu | D3 |

**D5 Finish the description of the solution** (section 1)
As an examiner, I want to understand what was built, so that I can assess the result.
- Functions, technology and test numbers match the frozen version.
- Screenshots are from the frozen version.
- The links and build steps are tried by someone else.

**D6 Write up the leveransetest** (section 2)
As an examiner, I want to see how the solution was accepted, so that I know it was tested.
- It says who tested, in which role, when and on which version.
- It sums up plus, minus, what was fixed and what wasn't.
- The filled-in script is attached as appendix A.

**D7 Write our own assessment of the result** (section 3)
As an examiner, I want the group's honest view, so that I can see insight and understanding. [RP p. 5]
- The group has discussed the draft and changed what it disagrees with.
- Each point is backed by a test, an interview or something in the product.
- The status table for the seven findings is updated.

**D8 Collect and describe the appendices** (section 6)
As an examiner, I want described appendices, so that I know what each one shows. [RP p. 5]
- Appendices B–G are gathered, named and numbered as in the report.
- Each has one or two sentences on what it is.
- No names or contact details of interviewees or testers are included.

## Epic 3: Process report

| # | PBI | Day | Needs |
| --- | --- | --- | --- |
| D9 | Finish the Sprint 2 write-up | Tue | – |
| D10 | Write up Sprint 3 | Thu | Review and retro |
| D11 | Add the Design Sprint pictures | Tue | – |
| D12 | Explain our deviations and Definition of Done | Tue | – |
| D13 | Collect the Scrumwise evidence | Thu | Review and retro |
| D14 | Strengthen the theory and sources | Tue | – |

**D9 Finish the Sprint 2 write-up** (2.3, 3.4)
As an examiner, I want to see how the sprint went, so that I can assess how the group used Scrum.
- Minutes from the review and retro on 11 Dec are written and attached.
- The text says whether the sprint goal was met and what was decided.
- The number of finished PBIs is checked against Scrumwise, not only GitHub.
- *Status 14 Dec: written in the draft from Dokumentasjon 3. The group reads it through, and Dokumentasjon 3 is attached.*

**D10 Write up Sprint 3** (2.4)
As an examiner, I want the last sprint included, so that I see the whole process.
- The sprint goal, what was delivered and the main points from the retro are included.
- Minutes from planning, review and retro are attached. [L4 slide 45]
- Section 4, "Veien videre", is updated with what wasn't finished.

**D11 Add the Design Sprint pictures** (2.1)
As an examiner, I want to see the Design Sprint, so that I understand where the concept came from. [RP p. 6]
- Pictures of the storyboard, the voting and prototype v1 are in the report, with captions.
- Dokumentasjon 1 is attached.
- *Status 14 Dec: the voting, the map and the storyboard are in. A picture of prototype v1 is missing.*

**D12 Explain our deviations and Definition of Done** (3.2, 3.3, 3.5)
As an examiner, I want to know why the group departed from the recommendations, so that I can assess its judgement. [RP p. 6]
- The full Definition of Done is in the report.
- The group gives its own reasons for keeping 8-point items whole and for holding the review without outsiders.
- Nothing is explained with a reason the group didn't have at the time.
- *Status 14 Dec: the Definition of Done and the 8-point reason are in. The reason for a review without outsiders is missing.*

**D13 Collect the Scrumwise evidence** (3.4, 7)
As an examiner, I want to see backlogs, burndowns and time use, so that I can check what the report says. [RP p. 6]
- All cards and hours are up to date before anything is exported.
- The backlog, burndown and time list for each of the three sprints are saved.
- Each burndown has one sentence on what it shows.
- Emails and other private details are removed.
- *Status 14 Dec: Sprint 2 is in. Hours and burndown for Sprint 1 are missing, and everything for Sprint 3.*

**D14 Strengthen the theory and sources**
As an examiner, I want choices tied to theory, so that I can see that the group understands it. [RP p. 4]
- At least three choices are discussed using the textbook (Rubin, 2012), with page numbers.
- At least one place discusses a weakness in the theory, not only how it was followed.
- Every page and slide number is checked against the source.

## Epic 4: Presentation video

| # | PBI | Day | Needs |
| --- | --- | --- | --- |
| D15 | Plan the video | Tue | D22 |
| D16 | Record the process part | Wed | D15 |
| D17 | Rehearse the demo | Wed | D15 |
| D18 | Record the demo | Thu | D17, D25 |
| D19 | Edit and export the video | Fri | D16, D18 |

**D15 Plan the video**
As a group, we want a plan before we record, so that we cover what's assessed and don't record twice. [RP pp. 9–11]
- A running order shows what is said and shown, by whom and for how long.
- It adds up to 15–20 minutes, with 8–10 for the demo. [RP p. 8]
- It covers both the product and how the group used Scrum, and is aimed at the examiners.
- Everyone has a part.
- The recording tool, place and times are set, and a one-minute sound and picture test is done.

**D16 Record the process part**
As an examiner, I want to hear how the group worked, so that I can assess the process and each member's understanding.
- All planned parts are recorded, and everyone takes part.
- The Design Sprint, the sprints, what changed and what was learned are covered.
- Sound and picture are checked before the group leaves.
- Claims about Sprint 3 wait until the retro, or are recorded separately.

**D17 Rehearse the demo**
As a presenter, I want a rehearsed demo, so that it shows the product without stops.
- The demo follows a buyer's path; the leveransetest script can be reused.
- It's clear when the Demo panel is used and how that is explained.
- A full run takes 8–10 minutes.
- The path is checked once more on the frozen version before recording.

**D18 Record the demo**
As an examiner, I want to see the solution in use, so that I can assess what it does. [RP p. 8]
- The frozen version is shown, from project page to receipt.
- Text on the screen is readable, and the sound is clear.
- No private tabs, notifications or names are visible.

**D19 Edit and export the video**
As an examiner, I want a clear video, so that I can follow it without effort.
- The finished video is 15–20 minutes, with a demo of 8–10.
- Sound level is even, and names and section titles are shown.
- Someone other than the editor has watched all of it.
- The file meets the rules found in D22 and plays on another computer.

## Epic 5: Reflection

| # | PBI | Day | Needs |
| --- | --- | --- | --- |
| D20 | Write the group reflection note | Thu | Retro |
| D21 | Write the individual reflection notes | Thu | – |

**D20 Write the group reflection note**
As an examiner, I want the group's shared reflection, so that I can see what it learned. [RP p. 7]
- The group has talked it through together; the retro is a good time.
- It covers communication, division of work, skills, what to do differently and the three most important lessons.
- It's at least 400 words, and everyone has approved it.

**D21 Write the individual reflection notes**
As an examiner, I want each member's own reflection, so that I can see what they took from the project. [RP p. 7]
- One task per member in Scrumwise.
- Each note is at least 150 words, written by the member, and reflects instead of listing work done.
- Each member delivers it in Canvas, **not** Wiseflow, and tells the group.

## Epic 6: Submission

| # | PBI | Day | Needs |
| --- | --- | --- | --- |
| D22 | Check the delivery rules in Wiseflow and Canvas | Mon | – |
| D23 | Get the live site up to date | Mon | – |
| D24 | Agree on the AI declaration | Wed | D22 |
| D25 | Freeze the final version | Thu | D4 |
| D26 | Package the source code | Thu | D25 |
| D27 | Proofread both reports and export to PDF | Fri | D5–D14, D24 |
| D28 | Submit the delivery | Fri | D19, D20, D26, D27 |

**D22 Check the delivery rules in Wiseflow and Canvas**
As a group, we want to know the exact delivery rules, so that nothing is rejected on a formality.
- The time of day for the deadline is written down.
- Allowed file types, the size limit and how to deliver video and appendices are written down.
- It's clear whether the school has its own AI declaration form, and whether Sprint 3 needs its own document.
- Every member can open both flows.

**D23 Get the live site up to date**
As a tester, I want the newest version at the public link, so that I test the right product.
- The reason Vercel blocks some deploys is found.
- The live site shows the newest commit on `main`.
- A merge by each member who merges leads to a successful deploy.

**D24 Agree on the AI declaration**
As an examiner, I want to know how AI was used, so that I can assess the group's own work. [RP p. 4]
- The whole group has read and agreed to the text.
- It covers code, analysis, documents and the AI-simulated testers.
- It says how the group checked the content.
- The text is the same in both reports.

**D25 Freeze the final version**
As a group, we want one fixed version, so that the reports, the video and the code all show the same product.
- All open pull requests are merged or moved out of the sprint by Thursday at midday.
- Build, lint and tests pass.
- The commit is tagged, and the live site shows that commit.
- After this, only critical fixes go in, and the group is told about each one.

**D26 Package the source code**
As an examiner, I want to open and build the code, so that I can assess the solution. [RP p. 5]
- The zip is made from the frozen version, without `node_modules` or secrets.
- A member who hasn't set it up before can build it by following the README.
- The report's link to the code works for someone outside the group, or the text says the code is only in the zip.

**D27 Proofread both reports and export to PDF**
As an examiner, I want correct and readable reports, so that I can find what I'm looking for.
- Each report is read by someone who didn't write it.
- No yellow text or internal notes are left.
- Numbers and names are the same in both reports, and every citation is in the reference list.
- The table of contents has the right page numbers, and both PDFs are checked page by page.

**D28 Submit the delivery**
As a group, we want everything delivered in good time, so that technical problems don't cost us the exam.
- Both reports, appendices, the video and the group note are in Wiseflow.
- The uploaded files are opened and checked.
- All six members confirm that their individual note is in Canvas.
- The receipt is saved and shared with the group.
