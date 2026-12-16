# Team

Job: who we are, our roles, and our working agreements. Source: user (2026-10-13) and `docs/meetings/01-first-meeting.md`.

## Members

| Name | Programme (Kristiania) | Scrum role |
| --- | --- | --- |
| Marius Kristensen | Frontend- og mobilutvikling | **Product Owner stand-in (vara-PO)** + developer (fullstack); maintains this context repo |
| Marius Ellingsen | Frontend- og mobilutvikling | **Scrum Master** + developer (fullstack) |
| Jakob | Cybersikkerhet | Developer (cybersec) |
| Peder | Cybersikkerhet | Developer (cybersec) |
| Kaspar | Cybersikkerhet | Developer (cybersec) |
| Bendik | IT – Ebusiness | Developer (e-business) |

- **Product Owner:** the company, EIER AS (see `Case.md`), but EIER is not available during the sprints. To emulate Scrum, **Marius Kristensen acts as vara-PO**: writes the PBIs and their acceptance criteria, gives the members who take them a mandate to carry them out, merges pull requests, and usually reviews the other members' work (user and Sprint 1 retro, 4 Dec). This keeps the SM and PO roles apart [L1 p. 22].
- Group size 6 (course requires 6–8). Three programmes.
- **Composition risk:** Bendik is the only Ebusiness student. L3 slide 34 says nobody may be alone from their programme; L1 p. 7 says preferably not. Status: unconfirmed with the course (see `docs/Status.md`).

## Scrum Master duties (as agreed in the first meeting)

Ensures everyone can work well; shields the team from outside noise; enables collaboration across roles; communicates, organises, takes responsibility; **writes meeting minutes**. Matches L3 slides 16–19; note the course also makes the SM responsible for planning/facilitating retrospectives and recording agreed changes (L4 slides 29–30).

## Working agreements

- Daily stand-ups, digital or in person. From 2 Dec: a short recap of the sprint goal, a concrete plan for the day, find a partner if needed, and see which PBIs can be started or finished by the DoD (`docs/meetings/06-2026-12-02-daily-standup.md`).
- Whoever finishes their sprint tasks first starts on the week's submission, helps others, or takes more PBIs from the backlog (2 Dec). PBIs taken mid-sprint should serve the sprint goal (SM, retro 4 Dec).
- Send Marius K a DM when you open a PR (`docs/meetings/07-2026-12-03-daily-standup.md`).
- Roles at events: a referent and a timekeeper are named for each meeting (minutes from 1 Dec on).
- **Story-point scale: Fibonacci** in Scrumwise, estimated with planning poker (user, 4 Dec). This replaces the 0–5 scale from meeting 01 ("Vi går med 1-5, bytter ved behov"). **Conflict with course guidance:** L2 p. 34 marks 8 and 13 as "split" [L2 p. 34]. Sprint 1 kept three such items whole (62329 and 62374 at 8, 62372 at 13), and the retro named oversized blockers as a problem.
- Everyone learns Scrum basics by 30 Nov (meeting 02).
- Tools and where things live: see `Tools.md`.
- Draft sprint routine (event days and timeboxes), not yet agreed: `SprintRoutine.md`.
- **Definition of Done** (wording from the user, 14 Dec):
  1. Code is merged to `main` through a pull request that someone else on the team has reviewed.
  2. It has been tested by someone who didn't build it, in Chrome on desktop, and has no known bugs left. (Chrome only, per the user on 16 Dec and the process report; the 14 Dec wording said Chrome and Firefox. When and why Firefox was dropped is not recorded.)
  3. No real personal data is in the code or the repo. If the item touches personal data (pre-qualification, document upload, credit check), the flow is simulated: the user consents first and can withdraw, and documents are never read, stored or sent. (The second sentence was drafted by Claude on 14 Dec at the user's request, from how the prototype works; the group should confirm it.)
  4. It meets its acceptance criteria and the PO has accepted it. The PO marks it Done in Scrumwise.
  5. Scrumwise is up to date: the item's tasks are closed and time is logged.
  - The reviewer is Marius Kristensen, acting as vara-PO (user, 14 Dec). This matches the Sprint 1 retro (4 Dec), which says the DoD requires a review by the PO.
- **Split limit:** 13 points. PBIs at 8 are kept whole (user, 14 Dec). The Sprint 2 retro says large PBIs are split before Sprint 3 starts, without saying what counts as large (`docs/meetings/17-2026-12-11-sprint2-retrospective.md`, section 3).
  - **Exception in Sprint 3:** three items stay whole at 13 points: the two recordings (65863, 65866) and the group reflection note (65862). They are big on purpose, because several members have to do them together, and the process report explains it (user, 14 Dec).
- **Commitments for Sprint 3** (retro, 11 Dec): every PBI for the product and the exam documents gets a day it must be done by (Bendik); developers who share a dependency talk more often about when they'll be finished and what they need (Jakob).
- Not yet agreed: sprint capacity per person, decision rules, how absence/lateness is handled (an L4 slide 10 discussion question).
