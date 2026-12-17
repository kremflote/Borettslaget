# Suggestions

Job: a decision log for doc changes, gaps and new knowledge found outside a task's scope.

Types: CONFLICT | SPEC-AMBIGUITY | NEW-KNOWLEDGE | GAP
Status values: OPEN | APPLIED | REJECTED | DEFERRED

- Problems inside a task's scope are fixed in that task, not filed here.
- Course-content conflicts between slides live in `docs/course/CourseReference.md` section 10, not here.
- Group decisions (design intent, how we want to work) go to the user/group, not here.
- Decided entries may be deleted once their phase is DONE; git history keeps them.

### S-001 [APPLIED] GAP

- Found in: bootstrap, 2026-10-13
- Target: `docs/course/CourseReference.md` sections 5 and 7; `docs/Timeline.md` P2
- Change: add the Design Sprint method, expected outputs and exam requirements when the course supplies them.
- Why: assessed (L1 p. 10) but not taught in L1–L4; the textbook doesn't mention Design Sprints.
- Update 2026-11-24: the group ran the sprint from a Miro template (Day 1 understand, Day 2 decide + storyboard, Day 3 prototype, Day 4 test). Whether the template is course material is unknown, so it is documented in `docs/design-sprint/` and not in `CourseReference.md`. Exam requirements still missing.
- Decision: 2026-11-30, exam brief added to `sources/` and `CourseReference.md` (EXAM). The Design Sprint method stays undocumented by the course; `docs/design-sprint/` remains the record.

### S-002 [OPEN] GAP

- Found in: bootstrap, 2026-10-13
- Target: `docs/course/CourseReference.md` section 5
- Change: record the course's risk-assessment method if one is given; otherwise pick one and disclose it as outside knowledge.
- Why: risk assessment is assessed (L1 p. 10) but no method is taught yet.
- Update 2026-11-30: the user proposed Alblas, "Managing risk" (scrum.org blog, 2018) as the outside method. Draft method and register in `docs/project/Risks.md`. Not added to `CourseReference.md`, since it is not course material.
- Decision: open until the group agrees the method.

### S-003 [OPEN] GAP

- Found in: bootstrap, 2026-10-13
- Target: repo setup
- Change: decide whether lecture slides (`sources/PRO203 - L*.{pdf,pptx,pptm}`) and the case text should be in a public repo, or make the repo private.
- Why: repo `kremflote/Borettslaget` is public. L1–L3 are already in public history. The textbook is git-ignored.
- Decision:

### S-004 [APPLIED] GAP

- Found in: processing the Drive "Relevante Docs" folder, 2026-10-26
- Target: `.gitignore`, `docs/project/Tools.md`, meeting copies
- Change: raw interview notes go in git-ignored `docs/research/raw/`, and only anonymised findings are committed. Drive links are replaced by document names in meeting copies.
- Why: the notes hold names (possibly real), age, job title and household, and the repo is public. Drive links may give anyone access to those documents.
- Decision: APPLIED 2026-10-26.

### S-005 [REJECTED] NEW-KNOWLEDGE

- Found in: Drive "Relevante Docs/Definitions", 2026-10-26
- Target: `docs/course/CourseReference.md` section 6
- Change: add the Drive notes on backlog items (size, user story, acceptance criteria).
- Why: already covered by CourseReference section 6 [L1 pp. 26–30; L2 pp. 10–13, 33]. The "Blue String" user-story example comes from an unknown source outside the course material.
- Decision: REJECTED; no new content. The Drive note stays on Drive.

### S-006 [APPLIED] GAP

- Found in: processing interview round 1, 2026-11-02
- Target: raw interview files; `docs/research/raw/`
- Change: raw interview files were in `sources/interviews/`, which is not git-ignored. Moved them to `docs/research/raw/interviews/` (git-ignored). Raw notes belong there, not in `sources/`.
- Why: the files hold first names, ages and job titles, and the repo is public.
- Decision: APPLIED 2026-11-02.

### S-007 [APPLIED] SPEC-AMBIGUITY

- Found in: processing interview round 1, 2026-11-02
- Target: `docs/research/Findings.md`; `docs/research/InterviewGuide.md`
- Change: only real interviews go in the shared folder, each titled so it's clear it was a real interview.
- Why: several write-ups are very complete and alike. Claude can't tell whether they are real, and the findings depend on it.
- Decision: APPLIED 2026-12-14. The user confirmed that all 21 counted buyer interviews are real; write-ups marked mock or fictional were already excluded.


### S-008 [OPEN] SPEC-AMBIGUITY

- Found in: processing the Design Sprint board, 2026-11-24
- Target: `docs/project/Proposal.md`, `docs/design-sprint/Priorities.md`
- Change: decide whether `Proposal.md` (2 Nov) is replaced by the Design Sprint result or kept as background. The differences are listed in `Priorities.md`.
- Why: two drafts describing the product's scope can drift apart.
- Decision:

### S-009 [OPEN] GAP

- Found in: processing the Design Sprint board, 2026-11-24
- Target: repo
- Change: decide whether the raw Miro export (CSV 35 KB, PDF 5 MB) goes in the repo, e.g. `sources/design-sprint/`.
- Why: it is the source for `docs/design-sprint/`. The CSV holds only sticky-note text and member initials; the PDF holds template stock photos and a photo of people at a whiteboard, which may not be ours to publish in a public repo. Not committed for now.
- Decision: PDF not committed (group, 24 Nov: the icebreaker section with member photos isn't needed). CSV still open.

### S-010 [OPEN] GAP

- Found in: compiling the Sprint 2 user tests, 2026-12-11
- Target: `docs/research/Sprint2UserTests.md`; meeting minutes
- Change: record in minutes the group's approval of AI-simulated testers (Bendik's form says it was given), and decide how simulated tests are labelled in Dok 3. Also record a commit hash per test, as the form asks.
- Why: 3 of 6 testers were simulated, and the approval isn't in any minutes in this repo. The tests ran on different versions, which produced conflicting O5 results.
- Decision: 2026-12-17, the user: all testers are treated as real in the reports. Applied as: the reports weigh all six testers' findings equally, with no real/simulated split in the text, and the AI declaration in both reports says that three were AI-simulated. The facts in `docs/research/Sprint2UserTests.md` are unchanged. Still open: the approval in the minutes, and a commit hash per test.

### S-011 [APPLIED] GAP

- Found in: processing the leveransetest slides and example report, 2026-12-11
- Target: `docs/meetings/`; `docs/project/FinalDelivery.md` section 2
- Change: add the Sprint 2 review and retro minutes when held, and process the loose minutes in the repo root (`01. Des Sprint Planning.docx`, `02.`–`04. Des Daily Standup.docx`, `04. Des Sprint Review/Retrospective.docx`, `07. Des Sprint Planning.docx`): copy any not yet in `docs/meetings/` (the 2–4 Dec stand-ups may be missing), then remove the .docx files from the root.
- Why: the process report needs every sprint's minutes [L4 slide 45], and loose files in the root risk being committed to the public repo.
- Decision: APPLIED 2026-12-14. Sprint 2 stand-ups, review and retro are in `docs/meetings/12`–`17`. All seven loose .docx files in the root were checked line by line: they are already in `docs/meetings/05`–`11`. They are still in the root, untracked, until the user deletes them.

### S-012 [OPEN] GAP

- Found in: processing Dokumentasjon 3 and the Sprint 2 minutes, 2026-12-14
- Target: main copies on Drive; `docs/meetings/16-2026-12-11-sprint2-review.md`
- Change: before the minutes go into the process report, fix the Sprint 2 review: the placeholder "XX" for the sprint questions, and section 2, which is the same text as in the Sprint 1 review and doesn't mention what Sprint 2 built. Also correct the heading "Sprint 1" in the Sprint 2 planning minutes.
- Why: the minutes are an appendix the examiners read [RP p. 6; L4 slide 45], and they undersell the sprint.
- Update 2026-12-17: the Sprint 3 review (`docs/meetings/22-2026-12-17-sprint3-review.md`) has the same "XX" placeholder in section 1. Process report appendix D now flags it in yellow.
- Decision:

### S-013 [OPEN] GAP

- Found in: processing the Scrumwise export of 14 Dec, 2026-12-14
- Target: Scrumwise; `docs/project/Backlog.md`
- Change: put the Sprint 3 items in a sprint, with owner, points (from `Backlog.md`) and a "done by" day; add "Rehearse the demo"; fill in the acceptance criteria of 64725 or close it; replace "PBI 1", "PBI 3" and so on with Scrumwise IDs.
- Why: no open item is in a sprint and only 8 of 51 are estimated in Scrumwise, so Scrumwise can't draw a meaningful Sprint 3 burndown, which the process report needs (65914). The retro also promised a day on every item.
- Update 2026-12-14: the later export the same day has 41 items in Sprint 3, all with an owner and points. Left: a "done by" day on every item except the leveransetest ones, "Rehearse the demo", the acceptance criteria of 64725, the "PBI n" references, and the old freeze day in 65888, 65893 and the Leveransetest epic.
- Decision:

### S-014 [OPEN] GAP

- Found in: processing the example result report (ER), 2026-12-17
- Target: `sources/Smidig-prosjektresultat_Smidigprosjekt prosjektresultat anonym.pdf`
- Change: decide whether ER stays in the public repo. If it does, consider asking the course whether it may be shared publicly.
- Why: it is labelled anonymised, but an app-store link on p. 9 contains what looks like a student's full name, p. 35 names their supervisor, and p. 39 links to a Canvas file and the group's private Figma and Google Forms. The other example (EX) is kept local for the same kind of reason (`.gitignore`).
- Decision:
