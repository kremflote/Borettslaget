# Epics for the rebuilt prototype (DRAFT)

- Job: the epics for the prototype rebuild, each tied to what v1 had and what the feedback changes. **Draft by Claude, 30 Nov; not agreed.** The PO orders them; stories, estimates and acceptance criteria go into Scrumwise, which is the source of truth once entered (`docs/project/Tools.md`).
- Inputs: prototype v1 (`mariusaellingsen/Boligvelger_prototypev1`), feedback and decisions in `docs/research/PrototypeV1Feedback.md` (T1–T4 = testers, X = expert), scope in `docs/design-sprint/Priorities.md`.
- An epic is a large story to be split into stories before a sprint [L1 pp. 28–30; L2 p. 33]. Split anything bigger than 5 points (agenda, `docs/meetings/04-2026-11-30-sprint1-planning.md`).
- Sprint questions: Q3 no tutorial needed, Q1 as easy as buying a Tesla, Q5 kept up to date (`docs/design-sprint/Goals.md`).

## Overview

| # | Epic | Q | v1 had it | Main change from feedback |
| --- | --- | --- | --- | --- |
| E1 | Foundation | – | Yes | Rebuild from scratch (decision 30 Nov) |
| E2 | Flow and navigation | Q3, Q1 | Step bar, not clickable | Click back and forth between steps (X); fewer steps (T3) |
| E3 | Project page and surroundings | Q3 | 2D map, 3D image with sun line | Landing page felt odd (T2) |
| E4 | Building view | Q3 | Facade map with status | Units outside the filter or sold not clickable (T2) |
| E5 | Advanced search and filter | Q3 | Price, rooms, floor, size, "bare ledige", top 3 | Advanced filters (decision 30 Nov) |
| E6 | Unit page | Q3 | Facts, costs, saved megler fee, floor plan, 4 furnishings | More realistic floor plan (X) |
| E7 | Sun and view | Q3 | Balcony slider, 3D sun line | Sun in several views (decision 30 Nov) |
| E8 | Shortlist: favourites + comparison | Q3 | Two separate features | Merge them (T1); visible remove button (T1, T3) |
| E9 | Register interest | Q1, Q3 | One unit at a time, from unit page | Several units, confirm, withdraw (T1–T4) |
| E10 | Pre-qualification | Q1 | Consent + simulated lånebevis upload | Not tested with buyers; privacy (C3) |
| E11 | Checkout at salgsstart | Q1 | Tilvalg, deposit, receipt, demo switch | Pictures and paint colour in tilvalg (X) |
| E12 | Min bolig | Q5 | Interests, documents, timeline, change notice, alerts | Open each document (X) |

## Epics

### E1 Foundation
*As the team, we want a clean code base everyone can work in, so that we can deliver an increment every week.*
- New repo and project setup, routing, shared state, fictional data (project, units, tilvalg, facilities, timeline), basic layout, a build the testers can open.
- Open: same stack as v1 (React + TypeScript + Vite)? New repo or a new branch in the v1 repo? Which v1 parts (e.g. the sun model) may be reused?

### E2 Flow and navigation
*As a buyer, I want to see where I am in the process and move freely between steps, so that I don't get stuck.*
- Keep: step bar Utforsk → Meld interesse → Bli klar til salgsstart → Kjøp; demo switch for salgsstart.
- Change: steps clickable back and forth (X); fewer clicks before you see inside a unit (T3).

### E3 Project page and surroundings
*As a buyer, I want to understand the project and the area at a glance, so that I know where to start (Q3).*
- Keep: key facts; 2D map of nearby facilities; 3D view.
- Change: rethink the landing page (T2); T2 suggested something automatic instead of a slider there.

### E4 Building view
*As a buyer, I want to see all units in the building and their status, so that I can pick from what's available.*
- Keep: facade as a cinema-style map, ledig / reservert / solgt.
- Change: units outside the filter and sold units can't be opened (T2); register interest from here (T1, links to E9).

### E5 Advanced search and filter
*As a buyer, I want to filter on what matters to me, so that I only see units I'd actually buy.*
- Keep: "Dine 3 beste treff" (X liked it); buttons and sliders (T4 liked them).
- Change (decision 30 Nov): advanced filters, e.g. floor range from–to (T2); clear "bare ledige" (T3); show what's selected and the number of hits.
- Open: which extra filters? Candidates from v1 data and research: sun hours, balcony direction, view, felleskostnader.

### E6 Unit page
*As a buyer, I want all key facts about one unit in one place, so that I can judge it without a megler.*
- Keep: key facts, price, felleskostnader, saved megler fee (X liked it), floor plan with measures, 4 furnishing variants (X liked them).
- Change: more realistic floor plan, e.g. hallways between rooms (X); comparison focus on size / 2D plan (T4, links to E8).

### E7 Sun and view
*As a buyer, I want to see sun and view where it matters, so that I can feel what living there is like.*
- Keep: balcony sun and view with time slider; 3D sun line.
- Change (decision 30 Nov): sun in several views. Candidates: project/3D, building, balcony, per room (T1), more angles (T2), rotate the building in 3D (X). Pick which views per sprint; real 3D is a Could in `Priorities.md`.
- Note: T3 found sun pointless. Keep it from crowding the flow [suggestion].

### E8 Shortlist: favourites + comparison
*As a buyer, I want one place to keep and compare the units I like, so that I can choose between them.*
- Keep: up to 3 side by side, best value marked (praised by all).
- Change: one feature instead of favourites + comparison (T1, who named it the first fix); visible remove button (T1, T3).

### E9 Register interest
*As a buyer, I want to register interest in one or more units and change my mind, so that I can act early without risk.*
- Keep: clear confirmation after sending (T1 liked it).
- Change: several units at once (T2); confirm which units before sending (T2); withdraw interest (T1, T3, T4); from building view (T1).

### E10 Pre-qualification
*As a buyer, I want to get pre-qualified voluntarily, so that I can buy quickly at salgsstart.*
- Keep: consent to salary info and credit check, simulated lånebevis upload with an example file (X liked it). All simulated.
- Open: not tested with buyers (Q1); conflict C3 on sharing income data (`docs/design-sprint/README.md`). [suggestion] The cybersecurity members own the privacy side.

### E11 Checkout at salgsstart
*As a pre-qualified buyer, I want to choose tilvalg and pay the deposit online, so that buying feels as easy as a Tesla (Q1).*
- Keep: tilvalg (kitchen, floor, bath, extras incl. storage), summary, deposit with Vipps or card (simulated), receipt.
- Change: pictures of tilvalg options; add paint colour (X).

### E12 Min bolig
*As a buyer, I want to follow my unit and the project after I've committed, so that I feel kept up to date (Q5).*
- Keep: interests, pre-qualification status, documents, timeline, change notice, alert settings.
- Change: open tilvalg, contract, delivery and receipt (X).

## Suggested order [suggestion]

Follows the sprint goal ideas in `docs/Timeline.md`; the PO decides.
- **Sprint 1:** E1, then a thin E4 → E5 → E6 → E8 → E9 path, so a buyer can find, compare and register interest (agenda goal 1).
- **Sprint 2:** E10, E11, E12, plus test round 2 on Q1 and Q5 with new-build buyers.
- **Sprint 3:** E7 beyond the balcony, E3, E2 polish, and fixes from test round 2.
