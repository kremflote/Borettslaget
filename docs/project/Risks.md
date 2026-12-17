# Risks

**DRAFT by Claude, 30 Nov 2026. Not agreed by the group.** Owners, risks and responses are proposals for Sprint 1 planning.

Job: how we assess risk, and the current risks with the Scrum control that handles each.

## Method

The course grades risk assessment but teaches no method [L1 p. 10; `docs/course/CourseReference.md` section 5]. This draft uses an **outside source**, chosen by the user: Jasper Alblas, "Managing risk", scrum.org blog, 11 Jul 2018 (https://www.scrum.org/resources/blog/managing-risk).

The article's view: Scrum is itself the risk management. It needs no separate risk process. Each risk is handled by an existing role, event or the Definition of Done. Risk comes in three types:

| Type | Meaning | Scrum control (article) |
| --- | --- | --- |
| Financial | Spending without getting value | Fund a few sprints at a time; inspect return each sprint; release early. PO owns budget and planning |
| Business | Users don't want or adopt the product | PO works closely with stakeholders; inspects the increment at every Sprint Review; pivots or perseveres |
| Technical | Can't be built at reasonable cost, or can't be maintained | Developers and PO trade effort against value; broad Definition of Done; improve bad code a little each time you touch it |

**Our adaptations** (interpretation, not from the article):
- We have no budget, so *financial* risk means **time and capacity**.
- The article assumes a PO with real stakeholders. The course provides no PO (user, 30 Nov), so our business-risk control is weaker. Say so in the process report.
- The article recommends no register. We keep this light table anyway, because a graded criterion needs written evidence.

## Register

Owner = the Scrum role that holds the control. Names are added once the group assigns roles.

| ID | Type | Risk | Scrum control | Owner | Status | Last reviewed |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Financial (time) | Too much scope for three one-week sprints, especially 3D with sun (`docs/project/Proposal.md`) | Sprint goal and MoSCoW (`docs/design-sprint/Priorities.md`); after each sprint, check whether 3D still earns its place. Sprint 2: 198 points planned against 75 delivered in Sprint 1, goal still met, so the group judged the risk less real than feared. For Sprint 3: plan from actual velocity and split large PBIs first (retro, 11 Dec). Planned: 166 points, against 187 delivered in Sprint 2; three 13-point items are kept whole on purpose (`docs/project/Team.md`). Sprint 3: the plan held (retro, 17 Dec) | PO | Open | 2026-12-17 |
| R2 | Financial (time) | Christmas exams and document deadlines (Dok 2 4 Dec, Dok 3 11 Dec) squeeze review and retro | Capacity per person at sprint planning; book review and retro times early. Sprint 2: happened as expected, with review, retro and Dok 3 on the same day; the booked times made it work, so the control stays (retro, 11 Dec). Sprint 3: happened; the whole sprint was delivery, and the quality check fell on the day before the deadline, but the booked review and retro times held (retro, 17 Dec) | SM | Occurred | 2026-12-17 |
| R3 | Business | Testers aren't our target group (`docs/research/PrototypeV1Feedback.md`) | Recruit testers looking at new-build units for each Sprint Review test; pivot or persevere on the results | PO | Open | — |
| R4 | Business | No external PO, so priorities drift and nobody represents the buyer | Internal PO stand-in with the final say on backlog order: Marius Kristensen acts as vara-PO, because EIER AS is not available during the sprints; show the increment to EIER AS if possible | PO | Open | 2026-12-11 |
| R5 | Business | Target users won't share income data for pre-qualification (C3 in `docs/design-sprint/README.md`) | Test it in the next round; keep pre-qualification optional | PO | Open | — |
| R6 | Technical | Uneven React experience in the team | Pair programming; put a simple story first. Sprint 1: Bendik was given a pair-programming partner at planning; this turned out not to be needed, given AI-assisted implementation and detailed acceptance criteria (retro, 4 Dec). Sprint 2: no problems (retro, 11 Dec) | Developers | Open | 2026-12-11 |
| R7 | Technical | 3D/sun calculation may not be feasible in time | Timeboxed spike as its own backlog item | Developers | Open | — |
| R8 | Technical | Rushed code breaks the prototype before review | Definition of Done requires a review by the PO (Marius Kristensen), who usually reviews the other members' work. Sprint 2: no problems (retro, 11 Dec). Sprint 3: the product freeze before the leveransetest meant only critical findings were fixed, and the prototype wasn't broken just before delivery (retro, 17 Dec) | Developers, PO | Open | 2026-12-17 |
| R9 | Technical | Nobody studies UX/interaction design (`docs/project/Case.md`) | Share UX work across the team (T-shaped, [L1 pp. 23–24]) | Developers | Open | — |

## Routine

- **Sprint planning:** go through open risks. Each control that needs work becomes a backlog item in Scrumwise. Write one "Risks" line in the planning minutes.
- **Sprint Review:** inspect business risks against what testers and stakeholders said.
- **Retrospective:** update Status and Last reviewed. Close risks that are gone and add new ones. Note in the retro minutes which risks changed and why.
- **Process report:** point to risks that changed what we did. History is in git.
