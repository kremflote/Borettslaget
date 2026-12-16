# Product backlog

Job: the product backlog in a form agents can read: what is finished, what is open, and the full text of every open item. Generated on 2026-12-14 from `exports/2026-12-14-scrumwise-backlog.csv`, the **only backlog snapshot that counts**; it replaces all earlier ones (user, 14 Dec), including an earlier export from the same morning. Scrumwise stays the source of truth. To refresh, see `Tools.md`.

- Item text is copied verbatim from Scrumwise; only line breaks and bullets are added. Where Scrumwise had no bullets, each sentence is its own bullet, so one criterion can span several. Owners are shown as in `Team.md`.
- Points and owners are the ones in Scrumwise. They replace the estimates added in this file earlier on 14 Dec.
- "–" means the field is empty in the export.
- Full text of finished items: look the ID up in the CSV.

## Overview

76 items in 13 epics: **25 finished** (125 points, all Sprint 2) and **51 open** (207 points). Of the open items, **41 are in Sprint 3** (166 points), all with an owner. The other 10 (41 points) are in no sprint: 63888, 64581, 64725, 63930, 63931, 63932, 65823, 65825, 65826 and 65830.

| Epic | ID | Finished | Open | Open points | Of these in Sprint 3 | Epic status |
| --- | --- | --- | --- | --- | --- | --- |
| Project page and surroundings | 63906 | 2 | 5 | 14 | 5 (14 points) | In progress |
| Building view (under Project page and surroundings) | 63907 | 4 | 0 | 0 | 0 | Sprint completed |
| Refactor code | 64336 | 3 | 0 | 0 | 0 | Sprint completed |
| Shortlist | 63894 | 4 | 1 | 2 | 1 (2 points) | In progress |
| Checkout at salgsstart | 63903 | 5 | 1 | 8 | 0 | In progress |
| Min bolig | 63904 | 1 | 7 | 24 | 1 (5 points) | In progress |
| Sun and view | 63886 | 6 | 4 | 19 | 1 (5 points) | In progress |
| Leveransetest | 65847 | 0 | 4 | 14 | 4 (14 points) | Assigned to sprint |
| Result report | 65849 | 0 | 4 | 13 | 4 (13 points) | Assigned to sprint |
| Process report | 65851 | 0 | 6 | 17 | 6 (17 points) | Assigned to sprint |
| Presentation video | 65852 | 0 | 4 | 36 | 4 (36 points) | Assigned to sprint |
| Reflection | 65854 | 0 | 7 | 43 | 7 (43 points) | Assigned to sprint |
| Submission | 65855 | 0 | 7 | 12 | 7 (12 points) | Assigned to sprint |
| (no epic) | – | 0 | 1 | 5 | 1 (5 points) | – |

### Not in this export

The export leaves out work that was finished earlier. It isn't deleted or cancelled:

- **Sprint 1** (16 items, 75 points): epics Technical foundation, Flow and navigation, Advanced search and filter, Unit page. 15 of them are listed in `docs/meetings/05-2026-12-01-sprint1-planning.md`; "Open a unit from the unit list" (3 points) came later.
- **Sprint 2** (16 items, 62 points), all finished: 64056, 64340, 64335, 63908, 63910, 63911, 63912, 64511, 63915, 63916, 63917, 63918, 64326, 63933, 64324, 64323. Names, points and owners: `docs/meetings/11-2026-12-07-sprint2-planning.md`. 63911 is now called "Interest receipt". Their acceptance criteria are only in Scrumwise and in git history: `git show 27d4899:exports/2026-12-07-scrumwise-sprint2.csv`.

### Things to know when reading the items

[interp], from comparing the export with the repo:

- **Some texts point to draft numbers, not IDs.** In 65821–65830: "PBI 1" = 65827, "PBI 3" = 65829, "PBI 4" = 65830, "PBI 6" = 65822, "PBI 9" = 65825. In the delivery items, D22 = 65874 and D23 = 65877 (all D numbers: `DeliveryPBIs.md`).
- **Where the items come from:** 65821–65823 and 65827–65830 are the seven user-test findings chosen on 11 Dec (`docs/research/Sprint2UserTests.md`). 65824 and 65825 come from the Sprint 2 review. 65826 comes from a PR review.
- **65865, 65880 and 65884–65887 are not duplicates to clean up:** there is one per member, with that member as owner.
- **Don't split the three 13-point items** (65862, 65863, 65866). They are kept whole on purpose, because several members do them together (`Team.md`, "Split limit"). The owner organises the work and doesn't do it alone.
- **Waiting on the interior model (65825):** 63888 and, per the 10 Dec stand-up, the tilvalg pictures (64581).
- **64725** has an empty list of acceptance criteria, and its purpose overlaps with the finished checkout (63921–63925).
- **65827** moves the first view to the 3D model, and **65822** remembers the last view. They touch the same toggle, so build them together or in that order.
- **The freeze day in the texts is out of date.** The Leveransetest epic, 65888 and 65893 say Thursday 17 Dec at midday; the user moved the freeze to Monday evening on 14 Dec, and the dry-run (65879, "Tue 15 Dec") with it (`DeliveryPBIs.md`). The texts below are verbatim, so they are unchanged until Scrumwise is.
- **Rehearsing the demo** (D17 in `DeliveryPBIs.md`) has no item in Scrumwise.

## Open items

### Project page and surroundings (63906)

> As a buyer, I want to understand the project and its area at a glance, so that I know what it is and where to start without help. Covers key facts, a 2D map of nearby facilities and a 3D view of the project.

#### 65821 Browse the intro images by hand (U10)

*Assigned to Sprint 3 · 2 points · owner Peder*

As a buyer, I want to step forward and back through the intro images, so that I can look at one for as long as I want without waiting for it to change.

Acceptance criteria:

- The intro on /prosjekt has "Forrige" and "Neste" arrows, and the dots can be clicked to jump to an image.
- On a phone, the buyer can swipe between images.
- Using the arrows, dots or swipe pauses auto-play. The existing pause/play button still works.
- Arrows and dots can be used with the keyboard and have
- Norwegian aria-labels.
- Auto-play still starts by itself (story 63938) unless the buyer prefers reduced motion.
- docs/features/LandingPage.md is updated.
- npm run build, npm run lint and npm test pass.

#### 65827 Find the 3D model from the top of the landing page

*Assigned to Sprint 3 · 2 points · owner Marius E*

As a buyer, I want to reach the 3D model and the facade straight from the top of the landing page, so that I can start picking a unit without scrolling or searching.

Acceptance criteria:

- At the top of /prosjekt, next to "Se ledige boliger", there is a button such as "Se bygget i 3D" that is visible without scrolling at 1440 px.
- The button scrolls to "Området og bygget" and opens the 3D model with facade mode on, so the buyer can see every unit labelled.
- When the page loads for the first time, "Området og bygget" opens on the 3D model, not on "Nærområdet".
- See PBI 6 for what happens on later visits.
- The facade's units look clickable: the pointer changes on hover, and a short hint such as "Klikk på en bolig" is shown.
- docs/features/LandingPage.md and docs/features/Facade.md are updated.
- npm run build, npm run lint and npm test pass.

#### 65822 Remember the map/3D choice (K-F5)

*Assigned to Sprint 3 · 2 points · owner Marius E*

As a buyer, I want the project page to open on the view I used last, so that I don't lose my place when I come back from a unit.

Acceptance criteria:

- The choice between "Nærområdet" and "3D-modell" is saved in localStorage (using the existing useSessionState helper with the local area).
- When the buyer comes back to /prosjekt, for example with the browser's back button from a unit page, the same view is open. This also works on a later visit.
- If facade mode was on, it is on again when the buyer comes back.
- The first visit opens on the 3D model (see PBI 1).
- docs/features/AreaMap.md or docs/features/BuildingModel.md is updated.
- npm run build, npm run lint and npm test pass.

#### 63946 Sold and reserved units: open and get notified

*Assigned to Sprint 3 · 5 points · owner Jakob · related: 63932, 63944*

As a buyer, I want to open sold and reserved units and ask to be notified if they become available, so that I don't miss a unit I like. Decision 3 Dec: sold and reserved units can be clicked. This replaces T2's wish that sold units not be clickable.

Acceptance criteria:

- Sold and reserved units can be clicked in the building view, the unit list and the shortlist, and open the preview and unit page like available units, unless an active filter such as "Bare ledige" excludes them (63947).
- Their status is shown with text ("Solgt", "Reservert"), not by colour alone.
- Instead of "Meld interesse" and "Kjøp", they show a "Varsle meg hvis den blir ledig" button.
- The button can be turned on and off, and shows clearly that I follow the unit.
- The units I follow are kept after a reload and listed in Min bolig (63928).
- Sold and reserved units keep their place on the facade.
- The page says that no real alert is sent.
- When a filter that excludes them is on (for example "Bare ledige"), they are faded and can't be clicked (63947).
- I see the units I follow for availability, and can stop following each one.

#### 63947 Units outside the filter are faded out (from T2)

*Assigned to Sprint 3 · 3 points · owner Jakob · related: 62292, 63943*

As a buyer, I want units that don't match my filter to fade out and not be clickable, so that I can see my matches straight away.

Acceptance criteria:

- When a filter is active, units that don't match are faded and can't be clicked. When the filter is cleared, they come back.
- "Bare ledige" counts as a filter: with it on, reserved and sold units are faded like any other unit outside the filter.
- Matching units keep their status colour and stay clickable, whatever their status (63946).
- The number of hits is the same count as in the filter (62303), not a separate one.
- When nothing matches, a message says so and offers "Nullstill filtre".
- Faded units keep a weaker version of their status colour, so the buyer can still tell a faded ledig unit from a faded sold one.
- With "Bare ledige" on, reserved and sold units count as not matching: they are faded, can't be clicked, and keep their place on the facade.

### Shortlist (63894)

> As a buyer, I want one place to keep the units I like and compare them side by side, so that I can choose between them. Replaces the separate favourites and comparison features.

#### 65828 Comparison renamed to "Sammenlign"

*Assigned to Sprint 3 · 2 points · owner Peder*

As a buyer, I want the comparison to be called "Sammenlign" and to be easy to read, so that I can find it and tell the units apart without help.

Acceptance criteria:

- The menu item and the page heading change from "Favoritter" to "Sammenlign".
- The menu item shows how many units are saved, for example "Sammenlign (3)".
- The route becomes /sammenlign.
- /favoritter redirects to it so old links still work.
- After the buyer taps the heart on a unit, a short message says it was saved and links to "Sammenlign".
- Each column header in the comparison shows the unit ID, floor and direction, and stays visible when the buyer scrolls down.
- There is only one kind of "Fjern" button per unit, with the same label and look in the list and in the comparison.
- docs/features/Shortlist.md and docs/features/Favourites.md are updated, and tests that look for "Favoritter" are updated.
- npm run build, npm run lint and npm test pass.

### Checkout at salgsstart (63903)

> As a pre-qualified buyer, I want to choose my tilvalg and pay the deposit online when sales open, so that buying feels as easy as buying a Tesla. Covers tilvalg, a summary, a simulated deposit (Vipps or card) and a receipt.

#### 64581 Create pictures for tilvalg

*Ready for sprint · 8 points · owner – · related: 63922*

As a pre-qualified buyer, I want to see a picture of each tilvalg, so that I can see what I'm choosing.

AC:

- Every kitchen, floor, bath and extra option shows a picture of that option, instead of the placeholder.
- The pictures are the same style and size, and work at 375 px and 1440 px.
- Every picture has alt text that describes the option.
- Pictures are made by us or free to use, and their source is recorded in the docs.
- Which kind of picture (SVG illustration, render, photo or 3D model) is decided and written in docs/features/Tilvalg.md.

### Min bolig (63904)

> As a buyer, I want to follow my unit and the project after I have committed, so that I feel kept up to date even when plans change. Covers my interests, pre-qualification status, documents, project timeline, change notices and alert settings.

#### 65825 3D models of apartment interiors (our suggestion)

*New · 8 points · owner –*

As a buyer, I want to see the inside of a unit in 3D, so that I can picture the rooms better than with a floor plan alone.

Acceptance criteria:

- At least one unit type (for example type B) has a simple 3D interior built from its floor plan: walls, windows, doors and floor, with no furniture needed.
- The unit page has a "Se i 3D" button that opens the interior.
- The buyer can rotate and zoom.
- The sun through the windows follows the chosen time (and date, if PBI 3 is done), using the same sun calculation as the floor plan.
- Making a still image from the interior is possible, so PBI 4 can use it as a thumbnail later.
- If WebGL isn't available, the floor plan is shown instead.
- A new docs/features/UnitInterior.md describes it.
- npm run build, npm run lint and npm test pass.

Suggested estimate: 8 or more, so split it first, for example (a) one unit type's interior from the floor plan, (b) sun in the interior, (c) all unit types and thumbnails.

Note: Sprint 3 ends Fri 18 Dec, so this may belong in "The road ahead" in the result report rather than in the sprint.

#### 65830 Unit preview in Min bolig

*New · 2 points · owner –*

As a buyer, I want a small picture of each unit in Min bolig, so that I can tell my units apart at a glance.

Acceptance criteria:

- Each unit in Min bolig (interests and bought units) shows a thumbnail, along with its ID, floor, size, price and status.
- First version: the thumbnail is the unit's floor plan (images already in public/plantegninger/).
- Once PBI 9 (3D interiors) is done, the thumbnail can be a generated render of the interior instead.
- That is a follow-up and not part of this item.
- Clicking the thumbnail opens the unit page.
- Works at 390 px without horizontal scrolling.
- docs/features/MinBolig.md is updated.
- npm run build, npm run lint and npm test pass.

#### 63929 Open my documents

*Assigned to Sprint 3 · 5 points · owner Kaspar · related: 63925*

As a buyer, I want to open the documents for my unit, so that I can check what I agreed to.

AC

- After purchase, I can open tilvalg, contract, delivery description and receipt.
- Tilvalg and receipt match what I chose and paid.
- The content is marked as example documents.
- The contract can be signed with a simulated BankID, and then shows as signed.

#### 63930 Follow the timeline

*New · 3 points · owner –*

As a buyer, I want to see the project timeline, so that I know how far it has come and what is next.

AC

- I see phases with dates from salgsstart to move-in.
- Completed, current and upcoming phases are easy to tell apart, not by colour alone.
- A changed date shows both the old and new date.

#### 63931 Understand a change

*New · 3 points · owner –*

As a buyer, I want changes explained, so that I trust the project even when plans change.

AC

- The notice shows the date, what changed, why, and what it means for me.
- Any choice I have, and its deadline, is stated.
- New notices stand out until I read them, and older ones stay available.
- The demo has at least one simulated change.

#### 63932 Choose alerts

*New · 2 points · owner – · related: 63946*

As a buyer, I want to choose how I'm alerted, so that I hear about what matters to me.

AC

- I can turn email, push and SMS on or off separately.
- I can see which events trigger alerts: salgsstart, project changes, and a unit I follow becoming available (63946).
- My choices are still there after a reload.
- The page says that no real alerts are sent.

#### 64725 Add Kjøp step and receipt

*New · 1 point · owner –*

As a user i want to be able to buy the unit when available through Min bolig

Acceptance criteria:

### Sun and view (63886)

> As a buyer, I want to see sun and view for the places that matter to me, so that I can sense what living there is like before it is built. Covers sun and view in several views, with a time-of-day control.

#### 65829 Choose the date for the sun

*Assigned to Sprint 3 · 5 points · owner Marius K*

As a buyer, I want to choose the date for the sun, so that I can check the sun on a summer evening or a winter morning and not only on 10 May.

Acceptance criteria:

- The sun time picker gets a date choice: four seasons with a set date each (for example 21 Dec, 20 Mar, 21 Jun, 23 Sep) and 10 May as the default.
- Every sun view uses the chosen date: the balcony sun hours, "Sol i rommene", the floor plan's sun, and the sun and shadows in the 3D model.
- Every place that shows a date shows the chosen one.
- Like the time, the date is kept when the buyer picks another unit or changes page, for as long as the tab is open.
- The time slider snaps to whole and half hours, so 18:00 is easy to hit.
- docs/features/SunTime.md and docs/features/SunCalculation.md are updated.
- A test checks that the sun hours change with the date.
- npm run build, npm run lint and npm test pass.

#### 65826 Extra: balcony sun hours always visible (from the PR 59 review)

*New · 1 point · owner –*

As a buyer, I want to see the balcony's sun hours whether or not the Sol section is open, so that I don't lose the key number when I look at the details.

Acceptance criteria:

- "Balkongen har X soltimer \<dato>" is shown both when Sol is folded and when it is open. Today Sun.tsx shows it only when folded ({!open && …}).
- When Sol is open, the line sits above the time picker. docs/features/SunTime.md is updated.
- A test checks that the line is there in both states. npm run build, npm run lint and npm test pass.

#### 63888 Sun and view from the balcony

*Ready for sprint · 8 points · owner Marius K · related: 63887, 63963*

As a buyer, I want to see sun and view from a unit's balcony, so that I can judge the unit before it is built.

Acceptance criteria:

- The view matches the unit's balcony direction and floor. (T2: sun per unit worked well)
- It shows sun, shade or night at the chosen time, with a short reason for shade.
- I see the sun hours and when in the day the balcony has sun.
- The picture is marked as an illustration.

#### 65823 The building from outside on the unit page (P1)

*New · 5 points · owner –*

As a buyer, I want to see where the unit is in the building while I look at it, so that I can picture which floor and side it is on.

Acceptance criteria:

- The unit page (/bolig) shows a small 3D view or a fixed render of the building from outside, with the unit highlighted.
- The view is turned so that the unit's side of the building faces the buyer.
- It reuses the building model and unit boxes from /prosjekt and doesn't add a separate model.
- If WebGL isn't available, a still image or a short text is shown instead, as on /prosjekt.
- Clicking it opens /prosjekt with the 3D model showing that unit.
- docs/features/BuildingModel.md is updated.
- npm run build, npm run lint and npm test pass.

### Leveransetest (65847)

> As a product owner, I want to go through the finished solution point by point, so that I can approve it or say what's missing. Covers booking a tester, finishing the test script, running the test on Wednesday, and handling the findings before the freeze on Thursday at midday.

#### 65872 Book the tester

*Assigned to Sprint 3 · 1 point · owner Bendik*

As a group, we want the most independent tester we can get, so that the approval means something.

- EIER AS is asked first, then another group. The vara-PO is the backup.
- Name, role, time and place (or call link) are agreed.

#### 65879 Dry-run and finish the test script

*Assigned to Sprint 3 · 5 points · owner Bendik*

As a test lead, I want a script that works, so that the test runs without surprises.

- Two members go through 3_Leveransetest_skjema.docx on the live site.
- Steps that don't match the product are corrected.
- The test takes about 15 minutes.
- The same script is in appendix A of the result report.

Done by: Tue 15 Dec

Needs: D23 Get the live site up to date

#### 65883 Run the leveransetest and get approval

*Assigned to Sprint 3 · 5 points · owner Bendik*

As a product owner, I want to go through the solution point by point, so that I can approve it or say what's missing.

- One member leads, and another notes + / − and comments.
- Every step has a result.
- The date, version, and the tester's name and role are filled in.
- The product owner has signed, or the approval is recorded in minutes.

Done by: Wed 16 Dec

Needs: Book the tester, Dry-run and finish the test script

#### 65888 Handle the findings from the test

*Assigned to Sprint 3 · 3 points · owner Bendik*

As a product owner, I want to know what happens to my feedback, so that I can trust the result.

- Every minus is fixed, or has a reason for not being fixed.
- Fixes are entered in Scrumwise.
- Fixes are in before the version is frozen on Thursday 17 Dec at midday.

Done by: Thu 17 Dec, before midday

Needs: Run the leveransetest and get approval

### Result report (65849)

> As an examiner, I want to see what was built and how it was accepted, so that I can assess the result. Covers the description of the solution, the leveransetest results, the group's own assessment and the appendices. All of it describes the frozen version.

#### 65868 Finish the description of the solution

*Assigned to Sprint 3 · 3 points · owner Peder*

As an examiner, I want to understand what was built, so that I can assess the result.

Acceptance criteria:

- Functions, technology and test numbers match the frozen version
- Screenshots are from the frozen version
- The links and build steps are tried by someone else

#### 65890 Write up the leveransetest

*Assigned to Sprint 3 · 3 points · owner Bendik*

As an examiner, I want to see how the solution was accepted, so that I know it was tested.

Acceptance criteria:

- It says who tested, in which role, when and on which version.
- It sums up plus, minus, what was fixed and what wasn't.
- The filled-in script is attached as appendix A.

#### 65894 Write our own assessment of the result

*Assigned to Sprint 3 · 5 points · owner Bendik*

As an examiner, i want the groups honest view, so that I can see insight and understanding.

Acceptance criteria:

- The group has discussed the draft and changed what it disagrees with.
- Each point is backed by a test, an interview or something in the product.
- The status table for the seven findings is updated.

#### 65896 Collect and describe the appendices

*Assigned to Sprint 3 · 2 points · owner Peder*

As an examiner, I want described appendices, so thjat I know what each one shows.

Acceptance criteria:

- Appendices B–G are gathered, named and numbered as in the report.
- Each has one or two sentences on what it is.
- No names or contact details of interviewees or testers are included.

### Process report (65851)

> As an examiner, I want to see how the group worked and why, so that I can assess how it used Scrum. Covers the Design Sprint, Sprints 2 and 3, deviations from the recommendations, the Definition of Done, evidence from Scrumwise, and theory and sources. Sprint 1 is already written, but its hours and burndown are missing.

#### 65911 Explain our deviations and Definition of Done

*Assigned to Sprint 3 · 3 points · owner Marius K*

As an examiner, I want to know why the group departed from the recommendations, so that I can assess its judgement. [RP p. 6]

- The full Definition of Done is in the report.
- The group gives its own reasons for keeping 8-point items whole and for holding the review without outsiders.
- Nothing is explained with a reason the group didn't have at the time.
- *Status 16 Dec: the Definition of Done and the 8-point reason are in. Reason for a review without outsiders given by the user: EIER AS was not available in the sprints. Text drafted; not yet in the report.*

#### 65914 Collect the Scrumwise evidence

*Assigned to Sprint 3 · 3 points · owner Jakob*

As an examiner, I want to see backlogs, burndowns and time use, so that I can check what the report says. [RP p. 6]

- All cards and hours are up to date before anything is exported.
- The backlog, burndown and time list for each of the three sprints are saved.
- Each burndown has one sentence on what it shows.
- Emails and other private details are removed.
- *Status 14 Dec: Sprint 2 is in. Hours and burndown for Sprint 1 are missing, and everything for Sprint 3.*

#### 65916 Strengthen the theory and sources

*Assigned to Sprint 3 · 5 points · owner Marius K*

As an examiner, I want choices tied to theory, so that I can see that the group understands it. [RP p. 4]

- At least three choices are discussed using the textbook (Rubin, 2012), with page numbers.
- At least one place discusses a weakness in the theory, not only how it was followed.
- Every page and slide number is checked against the source.

#### 65913 Finish the Sprint 2 write-up

*Assigned to Sprint 3 · 1 point · owner Jakob*

As an examiner, I want to see how the sprint went, so that I can assess how the group used Scrum.

Acceptance criterias:

- Minutes from the review and retro on 11 Dec are written and attached.
- The text says whether the sprint goal was met and what was decided.
- The number of finished PBIs is checked against Scrumwise, not only GitHub.
- Status 14 Dec: written in the draft from Dokumentasjon 3.
- The group reads it through, and Dokumentasjon 3 is attached.

#### 65915 Write up Sprint 3

*Assigned to Sprint 3 · 3 points · owner Jakob*

As an examiner, I want the last sprint included, so that I see the whole process.

Acceptance Criterias

- The sprint goal, what was delivered and the main points from the retro are included.
- Minutes from planning, review and retro are attached. [L4 slide 45]
- Section 4, "Veien videre", is updated with what wasn't finished.

#### 65917 Add the Design Sprint pictures

*Assigned to Sprint 3 · 2 points · owner Jakob*

As an examiner, I want to see the Design Sprint, so that I understand where the concept came from

Acceptance criterias

- Pictures of the storyboard, the voting and prototype v1 are in the report, with captions.
- Dokumentasjon 1 is attached.
- Status 14 Dec: the voting, the map and the storyboard are in.
- A picture of prototype v1 is missing.

### Presentation video (65852)

> As an examiner, I want to see the product in use and hear how the group worked, so that I can assess both the product and the process. Covers planning, recording the process part, rehearsing and recording the demo, and editing. The video is 15–20 minutes, including a demo of 8–10 minutes, and everyone takes part.

#### 65861 Plan the video

*Assigned to Sprint 3 · 2 points · owner Kaspar*

As a group, we want a plan before we record, so that we cover what's assessed and don't record twice.

AC

- A running order shows what is said and shown, by whom and for how long.
- It adds up to 15–20 minutes, with 8–10 for the demo. [RP p. 8]
- It covers both the product and how the group used Scrum, and is aimed at the examiners.
- Everyone has a part.
- The recording tool, place and times are set, and a one-minute sound and picture test is done.

#### 65863 Record the process part

*Assigned to Sprint 3 · 13 points · owner Kaspar*

As an examiner, I want to hear how the group worked, so that I can assess the process and each member's understanding.

- All planned parts are recorded, and everyone takes part.
- The Design Sprint, the sprints, what changed and what was learned are covered.
- Sound and picture are checked before the group leaves.
- Claims about Sprint 3 wait until the retro, or are recorded separately.

#### 65866 Record the demo

*Assigned to Sprint 3 · 13 points · owner Kaspar*

As an examiner, I want to see the solution in use, so that I can assess what it does. [RP p. 8]

- The frozen version is shown, from project page to receipt.
- Text on the screen is readable, and the sound is clear.
- No private tabs, notifications or names are visible.

#### 65870 Edit and export the video

*Assigned to Sprint 3 · 8 points · owner Kaspar*

As an examiner, I want a clear video, so that I can follow it without effort.

- The finished video is 15–20 minutes, with a demo of 8–10.
- Sound level is even, and names and section titles are shown.
- Someone other than the editor has watched all of it.
- The file meets the rules found in D22 and plays on another computer.

### Reflection (65854)

> As an examiner, I want to read what the group and each member learned, so that I can see their insight into their own work. Covers one group note of at least 400 words, delivered in Wiseflow, and one individual note of at least 150 words per member, delivered in Canvas.

#### 65862 Write the group reflection note

*Assigned to Sprint 3 · 13 points · owner Marius E*

As an examiner, I want the group's shared reflection, so that I can see what it learned.

Acceptance Criterias:

- The group has talked it through together; the retro is a good time.
- It covers communication, division of work, skills, what to do differently and the three most important lessons.
- It's at least 400 words, and everyone has approved it.

#### 65865, 65880, 65884, 65885, 65886, 65887 Write the individual reflection notes

*Assigned to Sprint 3 · 5 points each · 6 identical items, owners: 65865 Peder, 65880 Bendik, 65884 Marius K, 65885 Kaspar, 65886 Jakob, 65887 Marius E*

As an examiner, I want each member's own reflection, so that I can see what they took from the project.

Acceptance Criterias:

- One task per member in Scrumwise.
- Each note is at least 150 words, written by the member, and reflects instead of listing work done.
- Each member delivers it in Canvas, not Wiseflow, and tells the group.

### Submission (65855)

> As a group, we want everything complete, consistent and delivered in good time, so that we don't lose marks on formalities or technical problems. Covers the delivery rules, the live site, the AI declaration, the product freeze, the source code package, proofreading, PDF export and the final upload on Friday 18 December.

#### 65893 Freeze the final version

*Assigned to Sprint 3 · 2 points · owner Peder*

As a group, we want one fixed version, so that the reports, the video and the code all show the same product.

- All open pull requests are merged or moved out of the sprint by Thursday at midday.
- Build, lint and tests pass.
- The commit is tagged, and the live site shows that commit.
- After this, only critical fixes go in, and the group is told about each one.

#### 65881 Agree on the AI declaration

*Assigned to Sprint 3 · 1 point · owner Peder*

As an examiner, I want to know how AI was used, so that I can assess the group's own work.

- The whole group has read and agreed to the text.
- It covers code, analysis, documents and the AI-simulated testers.
- It says how the group checked the content.
- The text is the same in both reports.

#### 65877 Get the live site up to date

*Assigned to Sprint 3 · 2 points · owner Marius K*

As a tester, I want the newest version at the public link, so that I test the right product.

- The reason Vercel blocks some deploys is found.
- The live site shows the newest commit on main.
- A merge by each member who merges leads to a successful deploy.

#### 65874 Check the delivery rules in Wiseflow and Canvas

*Assigned to Sprint 3 · 1 point · owner Peder*

As a group, we want to know the exact delivery rules, so that nothing is rejected on a formality.

- The time of day for the deadline is written down.
- Allowed file types, the size limit and how to deliver video and appendices are written down.
- It's clear whether the school has its own AI declaration form, and whether Sprint 3 needs its own document.
- Every member can open both flows.

#### 65867 Proofread both reports and export to PDF

*Assigned to Sprint 3 · 3 points · owner Peder*

As an examiner, I want correct and readable reports, so that I can find what I'm looking for.

Acceptance Criterias:

- Each report is read by someone who didn't write it.
- No yellow text or internal notes are left.
- Numbers and names are the same in both reports, and every citation is in the reference list.
- The table of contents has the right page numbers, and both PDFs are checked page by page.

#### 65869 Submit the delivery

*Assigned to Sprint 3 · 1 point · owner Peder*

As a group, we want everything delivered in good time, so that technical problems don't cost us the exam.

Acceptance Criterias:

- Both reports, appendices, the video and the group note are in Wiseflow.
- The uploaded files are opened and checked.
- All six members confirm that their individual note is in Canvas.
- The receipt is saved and shared with the group.

#### 65876 Package the source code

*Assigned to Sprint 3 · 2 points · owner Peder*

As an examiner, I want to open and build the code, so that I can assess the solution.

Acceptance Criterias

- The zip is made from the frozen version, without node_modules or secrets.
- A member who hasn't set it up before can build it by following the README.
- The report's link to the code works for someone outside the group, or the text says the code is only in the zip.

### No epic

#### 65824 Mobile fixes (our suggestion)

*Assigned to Sprint 3 · 5 points · owner Marius E*

As a buyer on my phone, I want every page to fit my screen, so that I can look at units on the go.

Acceptance criteria:

- Every page in the menu and the buy flow (/prosjekt, /bygg, /bolig, Sammenlign, /meld-interesse, /forhandsgodkjenning, /kjop, /kvittering, /min-bolig) is checked at 390 px and 768 px.
- No page scrolls sideways, except tables, which scroll inside their own box.
- Buttons and links are at least 44 px high on a phone.
- The 3D model, facade and 2D map can be used with touch: drag to rotate or pan, pinch to zoom, tap a unit.
- Each fix uses the existing Tailwind breakpoints (max-phone, max-tablet) and adds no new CSS files.
- A list of the problems found and fixed goes in the PR.
- Screenshots at 390 px of the changed pages are attached.
- Desktop at 1440 px looks the same as before.
- npm run build, npm run lint and npm test pass.

## Finished items (Sprint 2)

Points and hours as logged in Scrumwise.

| ID | Item | Epic | Points | Hours | Owner |
| --- | --- | --- | --- | --- | --- |
| 63938 | Intuitive landing page | Project page and surroundings | 8 | 5 | Marius E |
| 63939 | 2D Map | Project page and surroundings | 8 | 3 | Marius E |
| 63940 | 3D building model | Building view | 8 | 4 | Marius E |
| 63943 | Facade with all units | Building view | 8 | 6 | Marius E |
| 63944 | Status at a glance | Building view | 5 | 3 | Marius E |
| 64367 | Make 3D model interactive | Building view | 8 | 3 | Marius E |
| 64337 | Implement tailwind | Refactor code | 1 | 1 | Marius E |
| 64338 | Create reusable tailwind components | Refactor code | 5 | 3 | Marius E |
| 64339 | Fix header layout placement | Refactor code | 2 | 1 | Bendik |
| 63895 | Create comparison page | Shortlist | 5 | 3.5 | Peder |
| 63896 | Adding and removing a property via a heart or star button | Shortlist | 3 | 2.5 | Peder |
| 63899 | Compare 3 properties side by side | Shortlist | 5 | 4 | Peder |
| 63897 | Clear "Remove" button | Shortlist | 2 | 1 | Peder |
| 63921 | Open checkout at salgsstart | Checkout at salgsstart | 3 | 4 | Kaspar |
| 63922 | Choose tilvalg | Checkout at salgsstart | 5 | 4 | Kaspar |
| 63923 | See the summary | Checkout at salgsstart | 3 | 2 | Kaspar |
| 63924 | Pay the deposit | Checkout at salgsstart | 3 | 3 | Kaspar |
| 63925 | Get a receipt | Checkout at salgsstart | 3 | 2 | Kaspar |
| 63928 | See my status | Min bolig | 3 | 1.5 | Jakob |
| 63963 | Shared sun calculation | Sun and view | 8 | 3 | Marius K |
| 63887 | See sun at a chosen time | Sun and view | 5 | 2 | Marius K |
| 63891 | Sun around the project | Sun and view | 8 | 6 | Marius K |
| 63889 | Sun per room | Sun and view | 8 | 7 | Marius K |
| 63892 | Keep sun out of the way | Sun and view | 3 | 2 | Marius K |
| 65125 | Windows on the floor plans | Sun and view | 5 | 2 | Marius K |
