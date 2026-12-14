# Sprint 2 results (7–11 Dec)

Job: what Sprint 2 delivered, in numbers, and what the group said about it in **Dokumentasjon 3**. Source for the process report. Processed on 2026-12-14 from "Dokumentasjon 3 (1).docx" (main copy with the group). The meeting minutes in the document are in `docs/meetings/11`–`17` and aren't repeated here.

## Sprint goal

A rudimentary full order flow (find a unit, register interest), a comparison function, and the landing page with a 3D model and sun. Full wording: `docs/meetings/11-2026-12-07-sprint2-planning.md`. **Met: yes** (Dok 3 section 3; review, 11 Dec).

Epics named as the goal in Dok 3 (section 7.1): 63906 Project page and surroundings, 63907 Building view, 63886 Sun and view, 63894 Shortlist, 63901 Register interest, 63902 Pre-qualification, 63903 Checkout at salgsstart, 62291 Advanced search and filter, 64336 Refactor code, 63905 User testing. The epic table is in Dok 3 only, not in the planning minutes on Drive.

## Planned and delivered

| | Items | Points |
| --- | --- | --- |
| Planned 7 Dec | 42 | 198 |
| Taken out: 63888 Sun and view from the balcony (waits for an interior model, stand-up 11 Dec) | −1 | −8 |
| Taken out: 64581 Create pictures for tilvalg (back to "Ready for sprint"; reason not recorded) | −1 | −8 |
| Added: 65125 Windows on the floor plans | +1 | +5 |
| **Delivered** | **41** | **187** |

Computed from the planning minutes, the 14 Dec export and the backlog pictures in Dok 3. It matches the velocity chart (about 187).

**Velocity:** Sprint 1 = 75, Sprint 2 = 187. Sprint 1 was *planned* at 72 (`docs/meetings/05-2026-12-01-sprint1-planning.md`); "Open a unit from the unit list" (3 points) was added later, and Dok 3 shows it as completed. The retro's "200 poeng" is the rounded 198.

![Team velocity](img/sprint2-velocity.png)

## Burndown

![Sprint 2 burndown](img/sprint2-burndown.png)

Remaining points, read from the chart (approximate): start 198, Mon 162, Tue 129, Wed 94, Thu 18, Fri 0. The group was above the ideal line until Thursday, then dropped below it. Dok 3 explains it with a big effort on Thursday; the retro calls it a "crunch" and points to jobs and other commitments early in the week.

## Time used

115 hours logged (Scrumwise *Tid*). Hours per day, summed from the time list in Dok 3:

| Mon 7 | Tue 8 | Wed 9 | Thu 10 | Fri 11 | Total |
| --- | --- | --- | --- | --- | --- |
| 18.5 | 22 | 28 | 30.5 | 16 | 115 |

Hours per item: `Backlog.md` (finished items). The 16 items missing from that export took 36.5 of the 115 hours. Only work on the items themselves is logged; alignment in the team, refinement and much of the PO's work is not (Dok 3 section 5).

## What the group says (Dok 3, paraphrased)

- **Vara-PO** (section 1): much of Scrum depends on a PO who can make creative decisions and take backlog work off the team, so the group appointed one in Sprint 1. The vara-PO decides when the group is split, spends extra time aligning acceptance criteria across PBIs, and reviews every PR against them under the DoD. Review with the PO found improvements in many PRs.
- **Backlog** (section 2): a large part of the total backlog was done this sprint. It was expected to grow on Monday after refinement and the user-test feedback.
- **Commitment 1 from Sprint 1, refinement** (section 6.1, owner: PO): the PO filled the backlog before planning, which left the group more time for acceptance criteria, dependencies and splitting. The group had been told that it hadn't refined enough, since one PBI was 13 points, so it refined every PBI above 8 points. It calls this a good change.
- **Commitment 2, dependency chains with one person** (section 6.2, owner: SM): members tried to pick whole chains at planning, and waited less than in Sprint 1. The longest chain still ran through four people. That went fine, so the group sees it as a balance rather than a goal of no shared chains.
- **Dependency chart:** after planning, the group had Claude Opus 5.5 turn the Scrumwise export into an HTML chart (`Sprint2Dependencies.html`), because Scrumwise doesn't show dependencies well. The minutes count 55 dependencies.

Roles in the sprint: Marius Ellingsen SM and timekeeper, Marius Kristensen vara-PO, Peder referent; all six developed.
