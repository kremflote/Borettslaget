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

So **3 real testers and 3 simulated**. Bendik's form says the group approved AI-generated testers and that its findings are assumptions to confirm with real users in Sprint 3. That approval isn't in the minutes in this repo (see S-010). P1 says the site has "got much better since I last tested it", so P1 likely also tested prototype v1 [interp].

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

1. **Findings to PBIs.** Each form's AC says every finding becomes a PBI or is rejected with a reason. Bendik: done on paper, PBI IDs pending. Kaspar: proposed, IDs pending, AC box unticked. Peder: no decisions, results, ease, P1 SUS or background yet, so 63933's AC isn't met. Overlapping findings (U1–U9) could become one PBI each instead of one per form [suggestion].
2. **Simulated testers.** Half the data is AI-simulated. Decide how to label it in Dok 3 and whether Sprint 3 repeats the simulated-only findings (U5, U6) with real users, as Bendik's form recommends.
3. **Same version.** Record which commit each test ran on, and merge 63918 before the next test so O5 can be tested end to end.
4. **Target group (R3).** Of the 3 real testers, K2 is a first-time buyer planning to buy; K1 isn't buying; P1's background is unknown. None is stated to be looking at new-build units.
5. Q1 (Tesla-easy) and Q5 (keep buyers updated) from `docs/design-sprint/Goals.md` were now partly tested: checkout and Min bolig were reached, but via the demo switches.
