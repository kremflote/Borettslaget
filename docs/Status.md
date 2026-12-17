# Status

Last updated: 2026-12-17 (Thu evening), end of Sprint 3 (P5). Everything is due **Fri 18 Dec** [RP p. 4].
Job: where the group stands **right now** and what to do next. Rewritten, not appended; keep under ~100 lines.

## Current state

- Group of 6; SM = Marius Ellingsen, vara-PO = Marius Kristensen (EIER AS isn't available during the sprints). See `docs/project/Team.md`, also for the Definition of Done.
- **Backlog:** `docs/project/Backlog.md`, from the latest Scrumwise export of 14 Dec. No export after Sprint 3 yet.
- **Sprint 2 done:** 187 of 198 planned points, 115 hours; velocity 75 → 187 (`docs/project/Sprint2Results.md`).
- **Sprint 3 (goal in `docs/Timeline.md`, P5):** 41 items, 166 points. Product frozen Mon 14 Dec evening after the mobile fixes; video filmed Tue; leveransetest run Wed 16 Dec on commit 9b4a65a and approved by the vara-PO. Review and retro held Thu 17 Dec: on track for the goal, no new PBIs. Minutes: `docs/meetings/18`–`23` (the planning minutes are now filled in). Summary in `Timeline.md` P5.
- **Retro 17 Dec:** day plan and dependency visualisation worked; reports drifted between Drive and the repo; Sprint 2 retro actions again not in Scrumwise. Four improvements "for a Sprint 4": early quality check, one main copy on Drive, retro actions in Scrumwise, a running AI log. Risks R1, R2 (occurred) and R8 updated in `docs/project/Risks.md`.
- **Deliverables in `leveranse/`** are now the group's Drive copies of 17 Dec (afternoon), which already hold the source and review fixes; the `_kildefiks` copies are removed. Filled in tonight, highlighted **turquoise**: process report 2.4 (Sprint 3), 3.4 (Sprint 1 burndown as figure 4 from Dokumentasjon 2, and the Sprint 3 retro improvements), 3.5, 3.6 and 3.7 (Sprint 3 risks and AI use), appendix D; result report 3.3 (colour feedback from the review). The group reflection note is the Drive version (written by the group); the individual template is unchanged.
- **Still yellow in the process report:** a picture of prototype v1 (2.1), the Sprint 3 burndown (3.4), the "XX" in the Sprint 2 and 3 review minutes (appendices C, D), and appendices E–I.
- **AI declaration:** both Drive reports dropped the AI-declaration section that the review round added up front; the appendices and 3.7 still point to the Kristiania form. The form on Drive must not say "Nei" to text and data analysis (`leveranse/6_Egenerklaering_KI_tekst.docx`).

Product direction, unchanged:
- Concept **"Best of both worlds"**: building view → filter to top 3 → sun/view/plan per unit → compare → meld interesse; optional pre-qualification unlocks a Tesla-style quick checkout at salgsstart (`docs/design-sprint/README.md`).
- Sprint questions: no tutorial needed (Q3), as easy as buying a Tesla (Q1), keep buyers updated through a changing project (Q5). The group went on with Q1, and Q3 in part (`docs/design-sprint/Goals.md`). Q5 is the least built: timeline, change notices and alerts (63930–63932) are still open.
- Product goal (24 Nov): remove the need for megler contact; buyers should be sure enough to buy digitally.
- Product code: `kremflote/BorettslagetPrototype2` (local clone `Prototype2/`).

## Next steps

1. **Tonight / Fri morning:** move the turquoise text into the Drive copies (or upload the repo files), then remove all highlights and the legend line.
2. Close Sprint 3 in Scrumwise, take a burndown and the *Tid* list for 3.4 and appendix F, and a fresh export for appendix E.
3. Fix "XX" in the Sprint 2 and 3 review minutes (S-012); add the v1 picture (2.1); decide whether the AI-declaration section goes back in.
4. **Fri 18 Dec:** proofread, update the tables of contents, export both reports to PDF, submit reports, video and group note in Wiseflow; individual notes in Canvas. Checklist: `docs/project/FinalDelivery.md`.

## Open questions

- Was Dokumentasjon 3 submitted by Fri 11 Dec 15:00?
- Google Maps or not for the 2D map? Raised at the 10 Dec stand-up; no decision recorded.
- How will the AI-simulated user tests be reported? (S-010)
- Which long-term goal did the decider choose? (suggestion in `Goals.md`)
- Keep the raw Miro CSV in the repo? (`docs/Suggestions.md` S-009)

## Known issues and gotchas

- The 14 Dec export leaves out 32 finished items from Sprints 1 and 2. They are done, not deleted; see `Backlog.md`, "Not in this export".
- The Sprint 2 review minutes have a placeholder and a demo section copied from Sprint 1, and the Sprint 3 review has the same placeholder (S-012). Fix before using them as appendices.
- The result report's table in 3.4 says «frys 15. desember»; the minutes put the product freeze on Mon 14 Dec in the evening.
- Repo is public: the textbook PDF and `docs/research/raw/` are git-ignored. Drive links are not copied into the repo. Think before committing case material, Scrumwise exports, or personal data.
- Pre-qualification asks for income data that round-1 interviewees would not share (C3 in `docs/design-sprint/README.md`; R5 in `docs/project/Risks.md`).
- The Design Sprint method comes from the group's Miro board, not from course material.
- The example process report (EX) is another group's work: git-ignored, and an example only, not a template.
