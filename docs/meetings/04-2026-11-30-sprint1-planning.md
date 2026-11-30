# Meeting 04: Sprint 1 planning (proposed agenda)

- Date: 2026-11-30, whole team.
- Status: **proposal** by the Advisor. Recommended topics to go through; take them in the order that suits you. Fill in the minutes at the bottom.

## Keep in mind: Dokumentasjon 2 is due Friday 4 Dec at 15:00

One PDF with:
- team name and all members
- the product backlog at the end of the sprint
- the sprint goals, and whether we met them
- a picture of the burndown chart
- a picture of the time list in Scrumwise (menu *Tid*)
- minutes from sprint planning (this meeting), the sprint review and the retrospective

So from today: everyone logs their time in Scrumwise (this meeting included), and someone writes the minutes.

## Recommended topics

### 1. Who acts as Product Owner

The course hasn't provided a PO for any of the cases, so we choose one ourselves. Options:
- **A team member as PO:** orders the backlog, accepts or rejects finished work and leads the sprint review. Can't be the Scrum Master.
- **Claude as PO:** always available, but can't attend the review or retro, and the group still has to own its decisions.
- **Both:** a team member is PO, and Claude helps by drafting stories, acceptance criteria and priorities for the PO to approve.

Suggestion: the third option.

### 2. What the testers told us

Four people tested prototype v1. The main points (full, corrected summary incl. an expert's feedback: `docs/research/PrototypeV1Feedback.md`):

- **Withdraw interest:** three of four wanted to undo a registered interest.
- **Confirm before sending:** show which units the interest covers before the form is sent.
- **Several units at once:** register interest on more than one unit, or straight from the building view.
- **Favourites and comparison are confusing as two features:** merge them or put one inside the other. One tester said to fix this first.
- **Remove button in comparison is hard to see.**
- **Filter:** units outside the filter, and sold units, can still be clicked; "bare ledige" behaves oddly; one wanted more advanced filters.
- **Too many steps** before you can see inside a unit.
- **Landing page** felt odd to one tester (said twice).
- **Sun:** split. About three positive (one wanted it per room, one cared only about sun for their own unit), one found it pointless.
- **Worked well:** comparison, the overview once inside a unit, the design, and it worked on mobile. No bugs found.

What the test didn't cover:
- Pre-qualification, quick checkout and "Min bolig" were in the prototype but weren't asked about. So we still don't know if buying feels "as easy as a Tesla" (Q1) or if buyers feel kept up to date (Q5).
- We don't know if the testers are actually looking at new-build homes.

Decided 30 Nov (reported by the user): advanced filters, sun in several views, and rebuild the prototype from scratch.

### 3. How we work

None of these are agreed yet:
- **Definition of Done**, one for everything we deliver. Draft to discuss: *merged to `main` through a reviewed pull request; meets its acceptance criteria; works in Chrome and Firefox on desktop; tested by someone who didn't build it; Scrumwise updated.*
- **The sprint week:** when the daily stand-up is, and when the review and retro happen. Both need to be done, with minutes, before Friday 15:00, so Thursday afternoon or Friday morning.
- **Capacity:** how many hours each person has this week.
- **Team agreement:** how we decide things, and what we do when someone is late or absent.

### 4. Risk register

Risk assessment is graded. A simple table is enough: risk, how likely, how bad, what we do about it, who owns it. Ideas:
- no external PO
- testers who aren't our target group
- too much scope for three one-week sprints
- uneven React experience in the team
- document deadlines clashing with review and retro

### 5. Product backlog in Scrumwise

Scrumwise is empty. Build the backlog from the Must/Should lists (`docs/design-sprint/Priorities.md`) and the tester feedback above. Each story gets acceptance criteria and an estimate from 0–5; split anything bigger. The PO puts them in order.

Tip: add the tester fixes as their own stories, so it's visible that we changed course based on feedback.

### 6. Sprint 1 goal and sprint backlog

Pick a sprint goal, then the stories that fit our capacity, then break them into tasks with hour estimates so the burndown works. Two goals to start from:
- *"A buyer can find, compare and register interest in the right units without help, and can change their mind."*
- The same, plus *"…and we have tested pre-qualification and Min bolig with people looking at new-build homes."*

Tips:
- Keep tasks small, start coding early and test during the week, not just on Friday.
- Pick some tasks outside your comfort zone.
- The cybersecurity members could own the privacy side of pre-qualification (consent, document upload, credit check).

### 7. Wrap-up

Action list with who and when. Agree who puts together Dokumentasjon 2 and when the draft should be ready.

---

## Minutes (fill in during the meeting)

- Present:
- Minute-taker:
- Team name:
- PO:
- Decisions on the tester feedback (incl. sun):
- Definition of Done:
- Sprint week (stand-up time, review, retro):
- Capacity:
- Risks recorded:
- Sprint goal:
- Sprint backlog (stories, points):
- Actions (who, what, by when):
