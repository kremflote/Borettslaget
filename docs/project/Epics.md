# Epics for the rebuilt prototype (DRAFT)

- Job: the epics for the prototype rebuild, each tied to what v1 had and what the feedback changes. **Draft by Claude, 30 Nov; not agreed.** The PO orders them; stories, estimates and acceptance criteria go into Scrumwise, which is the source of truth once entered (`docs/project/Tools.md`).
- Inputs: prototype v1 (`mariusaellingsen/Boligvelger_prototypev1`), feedback and decisions in `docs/research/PrototypeV1Feedback.md` (T1–T4 = testers, X = expert), scope in `docs/design-sprint/Priorities.md`.
- An epic is a large story to be split into stories before a sprint [L1 pp. 28–30; L2 p. 33]. Split anything bigger than 5 points (agenda, `docs/meetings/04-2026-11-30-sprint1-planning.md`).
- **The rebuild is all twelve epics together**, not one epic. E1 is only the technical setup the others build on.
- Format: each epic has a **Name** and a **Description** that can be pasted into Scrumwise as they stand. The notes under them (keep, change, open) are for splitting into stories and stay here.
- Sprint questions: Q3 no tutorial needed, Q1 as easy as buying a Tesla, Q5 kept up to date (`docs/design-sprint/Goals.md`).

## Overview

| # | Name | Q | Main change from v1 and feedback |
| --- | --- | --- | --- |
| E1 | Technical foundation | – | New code base for the rebuild |
| E2 | Flow and navigation | Q3, Q1 | Move freely between steps; fewer clicks |
| E3 | Project page and surroundings | Q3 | Rethink the landing page |
| E4 | Building view | Q3 | Units outside the filter or sold can't be opened |
| E5 | Advanced search and filter | Q3 | Advanced filters (decision 30 Nov) |
| E6 | Unit page | Q3 | More realistic floor plan |
| E7 | Sun and view | Q3 | Sun in several views (decision 30 Nov) |
| E8 | Shortlist | Q3 | Favourites and comparison merged |
| E9 | Register interest | Q1, Q3 | Several units, confirm, withdraw |
| E10 | Pre-qualification | Q1 | Privacy; test with buyers |
| E11 | Checkout at salgsstart | Q1 | Pictures and paint colour in tilvalg |
| E12 | Min bolig | Q5 | Documents can be opened |

## Epics

### E1
**Name:** Technical foundation

**Description:** As the team, we want a shared, working code base, so that everyone can build features in parallel from the first day. Covers the repo, project setup, page routing, shared state, fictional project data and a build the testers can open. No buyer-facing features.

- Small on purpose: likely 3–5 stories, most of it on day 1–2 of Sprint 1 [interp].
- Alternative [suggestion]: drop E1 and put the setup as tasks under the first story of E4. Scrum backlogs usually hold user value; a separate technical epic is common but optional.
- Decided 1 Dec (user): same stack as v1 (React + TypeScript + Vite, plain CSS), own public repo `kremflote/BorettslagetPrototype2`, no v1 components reused, deploy on Vercel. Agent workflow: the new repo's `AGENTS.md`.

### E2
**Name:** Flow and navigation

**Description:** As a buyer, I want to see where I am in the buying process and move freely between its steps, so that I never get stuck. Covers the step bar (Utforsk, Meld interesse, Bli klar til salgsstart, Kjøp), clickable steps, and the shortest path to the inside of a unit.

- Keep: step bar; demo switch for salgsstart.
- Change: steps clickable back and forth (X); fewer clicks before you see inside a unit (T3).

### E3
**Name:** Project page and surroundings

**Description:** As a buyer, I want to understand the project and its area at a glance, so that I know what it is and where to start without help. Covers key facts, a 2D map of nearby facilities and a 3D view of the project.

- Keep: key facts; 2D facilities map; 3D view.
- Change: rethink the landing page (T2); T2 suggested something automatic instead of a slider there.

### E4
**Name:** Building view

**Description:** As a buyer, I want to see every unit in the building and whether it is free, reserved or sold, so that I can choose among what is actually available. Covers the facade map with status colours and opening a unit from it.

- Keep: cinema-style facade map, ledig / reservert / solgt.
- Change: units outside the filter and sold units can't be opened (T2); register interest from here (T1, see E9).

### E5
**Name:** Advanced search and filter

**Description:** As a buyer, I want to filter units on what matters to me, so that I only see units I would actually buy. Covers advanced filters, a clear view of active filters and number of hits, and the "Dine 3 beste treff" suggestion.

- Keep: "Dine 3 beste treff" (X); buttons and sliders (T4).
- Change (decision 30 Nov): advanced filters, e.g. floor range from–to (T2); clear "bare ledige" (T3); show active filters and hits.
- Open: which extra filters? Candidates: sun hours, balcony direction, view, felleskostnader.

### E6
**Name:** Unit page

**Description:** As a buyer, I want all key facts about one unit in one place, so that I can judge it without contacting a megler. Covers key facts, price, felleskostnader, the saved megler fee, a floor plan with measures and furnishing variants.

- Keep: all of the above from v1 (X liked the fee saving and furnishings).
- Change: more realistic floor plan, e.g. hallways between rooms (X).

### E7
**Name:** Sun and view

**Description:** As a buyer, I want to see sun and view for the places that matter to me, so that I can sense what living there is like before it is built. Covers sun and view in several views (decision 30 Nov), with a time-of-day control.

- Keep: balcony sun and view with time slider; 3D sun line.
- Change: candidate views: project/3D, building, balcony, per room (T1); more angles (T2); rotate the building in 3D (X). Real 3D is a Could in `Priorities.md`.
- Note: T3 found sun pointless. Keep it from crowding the flow [suggestion].

### E8
**Name:** Shortlist

**Description:** As a buyer, I want one place to keep the units I like and compare them side by side, so that I can choose between them. Replaces the separate favourites and comparison features.

- Keep: up to 3 side by side, best value marked (all liked it).
- Change: one feature instead of two (T1, named first fix); visible remove button (T1, T3); focus on size and floor plan (T4).

### E9
**Name:** Register interest

**Description:** As a buyer, I want to register interest in one or more units and be able to withdraw it, so that I can act early without risk. Covers choosing units, confirming them before sending, a receipt, and withdrawing.

- Keep: clear confirmation after sending (T1).
- Change: several units at once (T2); confirm before sending (T2); withdraw (T1, T3, T4); start from the building view (T1).

### E10
**Name:** Pre-qualification

**Description:** As a buyer, I want to get pre-qualified voluntarily before salgsstart, so that I can buy quickly when sales open. Covers consent to salary information and credit check and a lånebevis upload, all simulated.

- Keep: consent and simulated upload with an example file (X).
- Open: not tested with buyers (Q1); conflict C3 on sharing income data (`docs/design-sprint/README.md`). [suggestion] The cybersecurity members own the privacy side.

### E11
**Name:** Checkout at salgsstart

**Description:** As a pre-qualified buyer, I want to choose my tilvalg and pay the deposit online when sales open, so that buying feels as easy as buying a Tesla. Covers tilvalg, a summary, a simulated deposit (Vipps or card) and a receipt.

- Keep: kitchen, floor, bath, extras incl. storage; summary; receipt; demo switch.
- Change: pictures of options; add paint colour (X).

### E12
**Name:** Min bolig

**Description:** As a buyer, I want to follow my unit and the project after I have committed, so that I feel kept up to date even when plans change. Covers my interests, pre-qualification status, documents, project timeline, change notices and alert settings.

- Keep: all of the above from v1.
- Change: open tilvalg, contract, delivery and receipt (X).

## Suggested order [suggestion]

Follows the sprint goal ideas in `docs/Timeline.md`; the PO decides.
- **Sprint 1:** E1, then a thin E4 → E5 → E6 → E8 → E9 path, so a buyer can find, compare and register interest (agenda goal 1).
- **Sprint 2:** E10, E11, E12, plus test round 2 on Q1 and Q5 with new-build buyers.
- **Sprint 3:** E7 beyond the balcony, E3, E2 polish, and fixes from test round 2.
