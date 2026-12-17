# Sprint 2 user tests: compiled findings

- Job: one view of the three Sprint 2 user tests (PBIs 64324, 64323, 63933) for the Sprint 2 review. Compiled by Claude from the three filled-in test forms (kept locally in `docs/research/raw/usertests-sprint2/`, git-ignored). Testers are anonymised as in the forms.
- These are the **Sprint 2** user tests, run on the Sprint 2 increment (Bendik and Kaspar dated theirs 10 Dec; Peder's form has no date) at `borettslaget-prototype2.vercel.app/prosjekt`. (The form template's heading still says "Sprint 1"; that is a leftover in the template.)
- Sprint question tested: *Can a buyer, without help, find a unit, compare, register interest and become ready to buy?*
- Labels below: forms' own findings keep their IDs (B-F1, K-F1, P-F1); cross-test themes (U1–U11) and the "agreement" counts are **Claude's reading** [interp], not group decisions.

## Who tested

| ID | Test lead | Real or simulated | Age | Bought before | Buying within 2 yrs |
| --- | --- | --- | --- | --- | --- |
| B1 | Bendik (64324) | **AI-simulated** | <30 | No | Yes |
| B2 | Bendik (64324) | **AI-simulated** | 30–50 | Yes | Yes |
| K1 | Kaspar (64323) | Real | >50 | Yes | **No** |
| K2 | Kaspar (64323) | Real | <30 | No | Yes |
| P1 | Peder (63933) | Real (form says nothing else) | not filled in | not filled in | not filled in |
| P2 | Peder (63933) | **AI-simulated** (Claude Opus 5.5) | – | – | – |

So **3 real testers and 3 simulated**. In the reports, the group weighs all six equally and declares the simulated ones in the AI declaration (user, 17 Dec; S-010). Bendik's form says the group approved AI-generated testers and that its findings are assumptions to confirm with real users in Sprint 3. That approval isn't in the minutes in this repo (see S-010). P1 says the site has "got much better since I last tested it", so P1 likely also tested prototype v1 [interp].

## Results per task

✓ = completed, H = with help, ✗ = not completed, – = not marked in the form. Number = ease 1–5. `*` = simulated tester.

| Task | B1* | B2* | K1 | K2 | P1 | P2* |
| --- | --- | --- | --- | --- | --- | --- |
| O1 Landing page, open a unit via the 3D model | ✓ 4 | ✓ 3 | H 4 | ✓ 5 | – | – |
| O2 Sun on the balcony at 18:00 in summer | H 3 | H 2 | ✓ 5 | ✓ 5 | – | – |
| O3 Save 3, compare, remove 1 | ✓ 5 | ✓ 4 | H 3 | ✓ 4 | – | – |
| O4 Register interest in 2 with priority, withdraw one | H 3 | ✗ 2 | ✓ 5 | – 4 | – | – |
| O5 Become ready to buy (consent, lånebevis, result) | ✓ 4 | ✓ 4 | – 4 | – 5 | – | – |
| O6 Buy at salgsstart (tilvalg, summary, deposit) | H 2 | H 2 | – 5 | – 5 | – | – |

Peder's form has observations but no results or ease scores; Kaspar's leaves O4 (K2), O5 and O6 unmarked, but the observations read as completed, with K1 helped on the demo switch.

**SUS** (0–100, average ≈ 68 per the form): K1 90, K2 90, B1* 75, B2* 65, P2* 70, P1 not filled in. Claude recomputed all five from the ticked answers; they match. Real testers: 90 and 90. Simulated: 65–75.

## Version caveat

The form says all tests must run on the same version, with no deploy in between. Bendik's simulated tests ran on commit `083b12c` on branch `story/63915-understand-offer` (main + 63918 + 63915), not on main. Kaspar's and Peder's forms give no commit hash. This explains a direct conflict in O5: on Bendik's branch the buyer sees a pre-qualification result; on the version Peder tested, P1 and P2 got stuck after uploading the lånebevis, and Kaspar notes 63918 (result) wasn't built, so "sees the result" wasn't tested [interp from the forms].

## Themes across the tests

Ordered by how many testers raised them, real testers first.

| # | Theme | Raised by | Forms' own findings and grade (1 cosmetic – 4 critical) |
| --- | --- | --- | --- |
| U1 | **Buying depends on the Demo panel; the way to Kjøp is hard to find.** Testers needed the salgsstart / forhåndsgodkjent switches, and Kjøp isn't in the status bar | K1, P1, B1*, B2*, P2* | B-F2 (3, new PBI), B-F6 (1, rejected: test tool), K-F9 (1, rejected: test setup), P-F2 (3) |
| U2 | **The 3D model / facade is hard to find on the landing page** (scroll down, hidden behind the "3D-modell" tab). Two ask for a button or to start on the facade | K1, P1, B2* | K-F2 (3), P-F5 (2) |
| U3 | **No next step or result after uploading the lånebevis** (see version caveat) | P1, P2* | P-F1 (**4**, the only grade 4) |
| U4 | **Comparison is liked but hard to find and read**: where the page is, which column is which unit, two different "Fjern" buttons | K1, K2, P2* | K-F4 (3), K-F7 (2), P-F6 (2) |
| U5 | **Sun date is fixed at 10 May**; can't check a summer evening. The time slider is hard to set to 18:00 | B1*, B2*, P2* | B-F3 (2), P-F8 (2) |
| U6 | **Interests can't be prioritised**; order isn't shown as priority. Prioritisation (in 63928) isn't in the version | B1*, B2*, P2* | B-F1 (3), P-F7 (2) |
| U7 | **Min bolig is unclear**: units hard to tell apart (wants preview), shows "Ledig" instead of interest registered, receipt not updated after withdrawal | K2, P2* | K-F6 (2), K-F8 (2), P-F7 (2) |
| U8 | **Purchase receipt only says "kommer snart"** | P1, P2* | P-F3 (3) |
| U9 | **Tilvalg have no pictures** (the v1 expert asked for this too, `PrototypeV1Feedback.md`) | P1, P2* | P-F4 (2) |
| U10 | **Intro slideshow can't be browsed by hand** | K1, P1 | K-F1 (2) |
| U11 | Raised once | | |
| | Neighbouring buildings block the block in 3D | K1 | K-F3 (2) |
| | Going back resets the project page to the map, not the 3D model | K2 | K-F5 (2) |
| | Compare price with similar units outside the building | K1 | K-F10 (rejected: needs real market data; K1 isn't buying) |
| | Consent texts are long | B2* | B-F5 (1) |
| | Design is plain, "black on white", hard dark lines | P1 | none |
| | Short time between salgsstart and completion in the demo data | P1 | none |
| | Show the 3D model on the unit picker too, to see where the unit is | P1 | none |
| | What is "EIER"? | P2* | none |
| | Task O6 asks for a "testkort", but the page deliberately asks for no card details (63924) | B (test lead) | B-F4 (rejected: fix the task text) |

## What worked

- **Sun:** all three real testers did O2 without help; K1, K2, P1 and P2* say sun and 3D helped them choose. The date limit (U5) came only from simulated testers.
- **Comparison** is named "the best part" by K1, B2* and P2*.
- **Checkout and summary:** K1 and K2 rated O6 5/5 ("very intuitive", "liked the summary"); B2* understood that the deposit is part of the total.
- **Pre-qualification offer and consent** were understood (B1*, B2*, K1, K2).
- Real testers' SUS of 90 is well above the form's average of 68. Two testers is a small sample [interp].

## Answer to the sprint question (per form)

| Part | Bendik (simulated) | Kaspar (real) | Peder |
| --- | --- | --- | --- |
| Find and compare (O1–O3) | Yes | Yes (K1 needed help, U2 and U4) | not filled in |
| Register interest (O4) | Partly (no priority) | Yes (priority not tested) | not filled in |
| Ready to buy without help (O5) | Yes | Yes, with caveat (result not built) | not filled in; both testers stuck (U3) |

Claude's reading [interp]: *find, compare and register interest* work for real users; *become ready to buy without help* is not shown on the tested version, because the result step (63918) wasn't there or didn't work, and buying needed the demo switches.

## For the review: open items

1. **Findings to PBIs.** Each form's AC says every finding becomes a PBI or is rejected with a reason. Bendik: done on paper, PBI IDs pending. Kaspar: proposed, IDs pending, AC box unticked. Peder: no decisions, results, ease, P1 SUS or background yet, so 63933's AC isn't met. Overlapping findings (U1–U9) could become one PBI each instead of one per form [suggestion]; see the group decision and draft PBIs below.
2. **Simulated testers.** Half the data is AI-simulated. Decide how to label it in Dok 3 and whether Sprint 3 repeats the simulated-only findings (U5, U6) with real users, as Bendik's form recommends.
3. **Same version.** Record which commit each test ran on, and retest O5 end to end on a version with the result step (fixed after these tests, per the user, 11 Dec).
4. **Target group (R3).** Of the 3 real testers, K2 is a first-time buyer planning to buy; K1 isn't buying; P1's background is unknown. None is stated to be looking at new-build units.
5. Q1 (Tesla-easy) and Q5 (keep buyers updated) from `docs/design-sprint/Goals.md` were now partly tested: checkout and Min bolig were reached, but via the demo switches.

## Group decision: findings taken forward (11 Dec)

Reported by the user on 11 Dec: the group goes further with these findings, "somewhat modified". The modifications are the group's own words, lightly edited. The draft PBI numbers refer to Claude's draft below.

| Theme | Finding (raised by; form IDs) | What the group will do | Draft PBI |
| --- | --- | --- | --- |
| U2 | 3D model / facade hard to find on the landing page (K1, P1, B2*; K-F2, P-F5) | Taken forward as found: a button to it, or start on the facade | 2 |
| U4 | Comparison liked but hard to find and read (K1, K2, P2*; K-F4, K-F7, P-F6) | Taken forward; **rename the page to "Sammenlign"** | 4, 5, 63897 |
| U5 | Sun date fixed at 10 May; time slider hard to set to 18:00 (B1*, B2*, P2*; B-F3, P-F8) | Taken forward as found | 10 |
| U7 | Min bolig unclear: units hard to tell apart, wants a preview (K2; K-F6) | Taken forward; **maybe a generated thumbnail of each unit, after an interior-model PBI** (not planned yet, so no ID) | 6 |
| U10 | Intro slideshow can't be browsed by hand (K1, P1; K-F1) | Taken forward as found | 9 |
| – | Going back resets the project page to the map, not the 3D model (K2; K-F5) | **Remember the selected toggle in local storage** | 3 |
| – | Show where the unit is in the building (P1) | **A simple 3D render of the building from outside on the unit page** | 13 |

Findings not on the list (user, 11 Dec):

- **Covered in later versions:** U1 (way to Kjøp) and U3 (no result after lånebevis). The tests ran before these fixes, so they aren't retested yet [interp].
- **Already fixed:** the other U7 findings, "Ledig" shown instead of interest registered (P-F7) and the receipt not updating after withdrawal (K-F8).
- **No decision recorded:** U6 (priority), U8 (purchase receipt), U9 (tilvalg pictures), neighbouring buildings, consent texts, design, EIER, and the real-user retest (16).

**PBIs in Scrumwise** (export 14 Dec; full text in `docs/project/Backlog.md`): U2 → 65827, U4 → 65828, U5 → 65829, U7 → 65830, U10 → 65821, map/3D toggle (K-F5) → 65822, building from outside (P1) → 65823. The interior model that U7 mentions now exists as 65825. U9 (tilvalg pictures) is the open item 64581. U8 (purchase receipt) is covered by 63925, finished in Sprint 2 but not retested.

## Claude's draft PBIs (input to the decision above)

These are written in the backlog's own style, for the group and PO to accept, change or reject at the review. They were checked against the Scrumwise export of 7 Dec (now only in git history), so they don't show what got done since; for the current backlog see `docs/project/Backlog.md`. Estimates are left to the team. The order is a suggestion [interp]: grade first, then how many **real** testers hit it.

### A. Finish or fix existing items (no new PBI)

| Item | What the tests showed | Suggested change |
| --- | --- | --- |
| **63918** Get a result and withdraw consent | P1 and P2* got stuck after uploading the lånebevis: no button onward, no result (U3, P-F1, grade 4). Bendik's branch had it; main didn't | Merge it before the next test. Add an AC: "After uploading the lånebevis, a clear button sends it, and the page shows what happens next." |
| **63928** See my status | P2* saw "Ledig" in Min bolig instead of "Interesse meldt" (P-F7). The AC already asks for status | Treat as a bug against the existing AC |
| **63925** Get a receipt | The purchase receipt only says "kommer snart" (U8, P-F3) | Finish to its AC |
| **64581** Create pictures for tilvalg / **63922** | No pictures on tilvalg (U9, P1 + P2*; also the v1 expert) | Finish to its AC |
| **63897** Clear "Remove" button | Two "Fjern" buttons that do different things confused P2* (P-F6) | Add an AC: labels say what they remove: "Fjern fra sammenligning" and "Fjern fra favoritter" |

### B. New PBIs

**Must, before the next user test**

1. **Clear way to Kjøp when sales open** (U1; B-F2, P-F2; K1, P1, B1*, B2*, P2*)
   As a pre-qualified buyer, I want to find Kjøp where I look for it when sales open, so that I can buy without help.
   AC: When sales are open and I'm pre-qualified, Min bolig shows a Kjøp button on each unit I can buy, at the top of the page. The unit page shows Kjøp next to my interest. Before salgsstart, both places show the opening date and what I still need (pre-qualified yes/no). The header shows when sales are open, with a link to Min bolig.
   Note: relates to 64511 (moves Kjøp out of the Velg bolig timeline). Testers looked for Kjøp in the status bar, so check that 64511 doesn't make it harder to find.

2. **Find the 3D model from the top of the landing page** (U2; K-F2, P-F5; K1, P1, B2*)
   As a buyer, I want to reach the building model straight from the top of the page, so that I can start picking units at once.
   AC: A visible button above the fold jumps to the 3D model and facade. The project page opens on the facade tab, not the area map (P1). The facade's units look clickable (B2*).

3. **Remember the view on the project page** (K-F5; K2)
   As a buyer, I want the project page to open where I left it, so that I don't lose my place after looking at a unit.
   AC: After going back from a unit page, the project page shows the same tab (map, 3D or facade) and camera angle as before.
   Could be merged with 2.

**Should**

4. **Make the comparison easy to find** (U4; K-F4; K1)
   As a buyer, I want to find the comparison from anywhere, so that I can use it without help.
   AC: The menu has an item named "Sammenlign" (or "Favoritter og sammenligning") showing how many units are saved. After I tap the heart, a short message links to the comparison.

5. **Show which unit each comparison column is** (U4; K-F7; K2)
   As a buyer, I want to see at a glance which unit each column is, so that I don't mix them up.
   AC: Each column header shows the unit ID, floor, direction and a small floor-plan or facade thumbnail. The header stays visible when I scroll.

6. **Unit preview in Min bolig** (U7; K-F6; K2)
   As a buyer, I want a small preview of each unit in Min bolig, so that I can tell them apart.
   AC: Each unit shows a floor-plan thumbnail or image, floor, size, price and my status (interest, pre-qualified, bought).
   Could go into 63928 as an AC instead.

7. **Show withdrawn interests** (U7; K-F8; K2)
   As a buyer, I want to see which interests I have withdrawn, so that I know what is still active.
   AC: Min bolig marks withdrawn units with the date. The original receipt is kept as a record of what was sent, with a note that one or more interests were later withdrawn.

8. **Neighbouring buildings don't hide the block** (K-F3; K1)
   As a buyer, I want neighbouring buildings out of the way in the 3D model, so that I can see every side of the block.
   AC: Neighbouring buildings turn transparent when they are between the camera and the block, or can be hidden with a toggle.

9. **Browse the intro images by hand** (U10; K-F1; K1, P1)
   As a buyer, I want to go forward and back through the intro images, so that I can look longer at one without waiting.
   AC: Arrows and clickable dots, plus swipe on mobile. Auto-play pauses when I use them.
   Note: 63938 asks for an intro that runs by itself (v1 tester T2). This adds manual control; it doesn't replace auto-play.

**Could, or confirm with real users first** (raised only by simulated testers, or by one tester)

10. **Choose the date for the sun** (U5; B-F3, P-F8; B1*, B2*, P2*)
    As a buyer, I want to choose the date or season for the sun, so that I can check a summer evening or a winter morning.
    AC: A season choice (for example winter, spring, summer, autumn, each with a set date) or a date picker. All sun views use it, and the date shown matches. The time slider snaps to whole and half hours.
    Note: all three real testers did O2 without help, so confirm the need before building.

11. **Prioritise interests** (U6; B-F1, P-F7; B1*, B2*, P2*)
    As a buyer, I want to rank the units I register interest in, so that the seller knows which one I want most.
    AC: I can change the order of units in the registration. The receipt and Min bolig show the order (1, 2, 3). Withdrawing one keeps the others' order.
    **Product decision needed first:** no PBI in the backlog includes priority, but test task O4 asked for it. Does priority affect who gets a unit? The 24 Nov decision is direct purchase, not ansiennitet. If priority affects nothing, remove it from the test task instead.

12. **Shorter consent texts** (B-F5; B2*, grade 1)
    As a buyer, I want a short summary of each consent with details on request, so that I can decide quickly.
    AC: Each consent opens with one or two lines (what, why, who sees it); the full text expands. The 63916 AC stays.

13. **Show the unit's place in the building on the unit page** (P1, extra comment)
    As a buyer, I want to see where the unit sits in the building while I look at it, so that I can picture it.
    AC: The unit page has a small facade or 3D view with the unit highlighted.

14. **Softer visual design** (P1, extra comment)
    As a buyer, I want a more inviting site, so that it feels like a finished product.
    AC to be set by the group (for example softer lines, colour, spacing). Fits with the Tailwind work (64337, 64338).

15. **Say who EIER is** (P2*): a short "Selges av EIER" line with one sentence in the header or footer. Small; could go into 63938.

**Process: next user test** (from open items 2–4)

16. **User test with real buyers** (like 63933)
    As the team, we want real buyers to retest what only simulated testers found, so that we know whether to build it.
    AC: Two real people, at least one looking at new-build units (R3). Every test runs on the same recorded commit, with 63918 merged. The test lead sets the demo switches between O5 and O6, as the form says. Tasks cover the sun date (10) and priority (11, if kept). Each finding becomes a PBI or is rejected with a reason.

### C. Not suggested as PBIs

| Finding | Why |
| --- | --- |
| K-F9, B-F6: demo panel is confusing | Rejected in the forms: it's the test lead's tool. Fix the test script instead (see 16) |
| B-F4: task asks for a "testkort" | Rejected in the form: fix the task text, not the page |
| K-F10: compare prices outside the building | Rejected in the form: needs real market data; one tester, who isn't buying |
| P1: short time between salgsstart and completion | A mock-data value (64056), not a feature. Check the dates in the mock data |
