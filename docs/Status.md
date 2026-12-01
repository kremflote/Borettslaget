# Status

Last updated: 2026-11-30, start of Sprint 1 (P3). Design Sprint done, Dokumentasjon 1 delivered 27 Nov.
Job: where the group stands **right now** and what to do next. Rewritten, not appended; keep under ~100 lines.

## Current state

- Group of 6; SM = Marius Ellingsen. See `docs/project/Team.md`.
- **Design Sprint done** (Dokumentasjon 1 delivered 27 Nov). Prototype v1 (React, `mariusaellingsen/Boligvelger_prototypev1`) tested by 4 people, plus written feedback from a property-development student; summary in `docs/research/PrototypeV1Feedback.md`. The testers weren't asked about pre-qualification, checkout or Min bolig, so Q1 and Q5 are open.
- Concept: **"Best of both worlds"**: building view → filter to top 3 → sun/view/plan per unit → compare → **meld interesse**; optional pre-qualification unlocks a Tesla-style quick checkout at salgsstart. The storyboard is the initial portal flow. Overview: `docs/design-sprint/README.md`.
- Sprint questions chosen by the decider: no tutorial needed (Q3), as easy as buying a Tesla (Q1), keep buyers updated through a changing project (Q5). `docs/design-sprint/Goals.md`.
- Decisions 24 Nov (Marius E): direct purchase, not ansiennitet; interest first, checkout only at salgsstart for voluntarily pre-qualified users (consent to salary info + credit check, lånebevis upload); sun stays core because round-1 interviewees were mostly not new-build seekers; Should/Could/Not now set in `docs/design-sprint/Priorities.md`.
- **Decisions 30 Nov** (group, reported by the user): rebuild the prototype from scratch; advanced filters; sun in several views. Draft epics (12) for the rebuild: `docs/project/Epics.md`. The rebuild gets its own public repo `kremflote/BorettslagetPrototype2` (local `Prototype2/`) with an agent setup in its `AGENTS.md` (1 Dec).
- Drafts by Claude, not agreed: Must list and test plan (`docs/design-sprint/Priorities.md`), wireframes (`docs/design-sprint/Wireframes.md`), models (`docs/design-sprint/Models.md`), architecture (`docs/project/Architecture.md`).
- Product goal (24 Nov): remove the need for megler contact; buyers should be sure enough to buy digitally. Savings = saved megler fees.
- Remaining conflict: pre-qualification asks for income data that round-1 interviewees would not share (C3 in `docs/design-sprint/README.md`); test it with target users.
- Earlier drafts still stand as background: `docs/research/Findings.md`, `docs/research/Malgrupper.md`, `docs/project/Proposal.md`.
- **No PO is provided** by the course for any case (user, 30 Nov); the group picks its own. Not agreed yet: PO stand-in, DoD, risk register (draft: `docs/project/Risks.md`), team agreement. Scrumwise access is set up; the backlog is empty.

## Next steps

1. Today (30 Nov): Sprint 1 planning, agenda `docs/meetings/04-2026-11-30-sprint1-planning.md`. Decide who is PO, DoD, sprint week, risk register, backlog and sprint goal in Scrumwise (empty so far). Enter the agreed epics from `docs/project/Epics.md` and split the top ones into stories.
2. All week: log time in Scrumwise (*Tid*) and keep the burndown current. Both go into Dok 2.
3. Review and retro, with minutes, before **Fri 4 Dec 15:00**, then submit Dokumentasjon 2 as one PDF (`docs/course/CourseReference.md` section 5).
4. Plan a second test round that covers pre-qualification, checkout and Min bolig (Q1, Q5) with people looking at new-build projects.

## Open questions

- Which long-term goal did the decider choose? (suggestion in `Goals.md`)
- Keep the raw Miro CSV in the repo? (`docs/Suggestions.md` S-009)
- Are all unmarked interview write-ups real? (S-007)

## Known issues and gotchas

- Repo is public: the textbook PDF and `docs/research/raw/` are git-ignored. Drive links are not copied into the repo. Think before committing case material, Scrumwise exports, or personal data.
- The Design Sprint method comes from the group's Miro board, not from course material; exam requirements are still not supplied (S-001).
