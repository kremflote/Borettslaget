# Prototype v1: test feedback

- Job: anonymised feedback on prototype v1 (`mariusaellingsen/Boligvelger_prototypev1`) and the group's decisions on it. Input to `docs/project/Epics.md`.
- Sources: a written form filled in by 4 testers after the Design Sprint (PDF kept locally, git-ignored: it has names and contact details), and written feedback from 1 property-development student (pasted by the user, 30 Nov). Names left out on purpose.
- Testers are labelled T1–T4. The form lists each tester's answers as bullets, assumed to be in the same order in every question; links across questions are a likely reading, not certain [interp].

## Who tested

| Who | Device | Background |
| --- | --- | --- |
| T1–T3 | Desktop (2 Firefox, 1 Chrome) | Unknown whether they are looking at new-build homes |
| T4 | Mobile Safari | Same |
| Expert (X) | Not stated | Property-development student; saw the whole flow, incl. tilvalg, checkout and Min bolig |

## Testers T1–T4

**Agreed (3–4 of 4)**
- **Withdraw interest:** 3 of 4 asked to undo a registered interest (T1, T3, T4).
- **Comparison works well;** the remove button is hard to see (T1, T3). One wanted more focus on size and the 2D plan (T4).
- **No real bugs.** T2's "bug" repeats the wishes below.

**Raised by one tester**
- Favourites and comparison confusing as two features; merge them. Named as what to fix first (T1).
- Register interest straight from "Velg bolig", without opening the unit first (T1).
- Confirmation of which units before the form is sent; interest on several units at once; units outside the filter and sold units shouldn't be clickable (T2).
- Landing page felt odd / unnatural (probably T2, said twice). Suggested replacing the landing-page slider with something automatic (T2).
- Too many steps before you see inside a unit (probably T3, said twice).
- Worked well on mobile (T4, the only mobile tester).

**Disagreed**
- **Sun:** T4 liked seeing the sun at different times; T1 wanted it per room too; T2 cared only about sun for their own unit and later named "sun per unit" as working well; T3 found it pointless and named it what to fix first. So about 3 positive, 1 against, with sun mattering most at unit level [interp].
- **Filters:** T1 and T4 found them simple and good; T2 found them too static (wanted e.g. floors 2–3 only, without ground floor); T3 found "bare ledige" odd.
- **What to fix first:** all different: favourites/comparison (T1); filter, multi-unit interest, confirmation (T2); sun (T3); no opinion (T4).

## Expert (X)

**Liked:** sun map; tilvalg incl. extra storage; that the whole chain works (sun map → unit picker → interest → tilvalg → purchase); comparison and "Dine beste treff"; example file for lånebevis upload; sun and view for the specific unit; seeing the saved megler fee; furnishing variants on the floor plan.

**Disliked / wanted:**
- Floor plan should be more realistic (no hallway between some rooms).
- Rotate the building in 3D to see sun from different angles.
- Pictures of the tilvalg options; add paint colour (a very standard tilvalg).
- In Min bolig, open tilvalg, contract, delivery and receipt.
- Click back and forth between the steps Utforsk, Meld interesse, Bli klar til salgsstart and Kjøp.

## What the round didn't answer

- The testers weren't asked about pre-qualification, checkout or Min bolig. X saw them, but X is one person and not a buyer. Q1 and Q5 (`docs/design-sprint/Goals.md`) are still open.
- Whether T1–T4 are in the target group.

## Decisions (group, 30 Nov, reported by the user)

1. **Advanced filters:** build more advanced filtering (answers T2; T3's "bare ledige" issue goes with it).
2. **Sun in several views:** sun stays, shown in more than one view (answers T1, T2, X; T3's objection noted).
3. **Rebuild the prototype from scratch** for the sprints, with v1 and this feedback as input. Epics: `docs/project/Epics.md`.
