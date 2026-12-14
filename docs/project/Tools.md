# Tools and Where Things Live

Job: which tool holds what, so nothing is recorded twice. Source: `docs/meetings/01-first-meeting.md`.

| Tool | Holds | Notes |
| --- | --- | --- |
| **Scrumwise** | Product backlog, sprint backlogs, task board, burndown, Scrum documentation | Primary Scrum tool. Its use is assessed (L1 p. 10). Exports to CSV |
| **GitHub** | Version control (assessed, L1 p. 10). This repo (`kremflote/Borettslaget`) = LLM context. Product code: separate repo `mariusaellingsen/Boligvelger_prototypev1` (decided 24 Nov); the rebuild (decided 30 Nov) gets its own public repo `kremflote/BorettslagetPrototype2` (local clone `Prototype2/`, git-ignored here), with its own `AGENTS.md`: branch per story, PR to `main`, the PO (Marius Kristensen) merges, deploy on Vercel (decided 1 Dec) | Context repo is **public** |
| **Google Drive** | Meta documents, meeting minutes (main copy), course content folder, interview notes ("Relevante Docs") | Set up by Marius Ellingsen |
| **Discord** | Meetings (e.g. 26 Oct, 09:00) | |
| **This repo** | Course knowledge, case, team facts, timeline, current status, copies of minutes | See `AGENTS.md` |

## Getting Scrumwise data to an LLM

Scrumwise is not readable by agents directly. The repo holds one snapshot at a time: the raw export in `exports/YYYY-MM-DD-scrumwise-backlog.csv`, and `docs/project/Backlog.md`, the readable version made from it. Read `Backlog.md` first. Scrumwise stays the source of truth; the snapshot's date says how old it is.

To refresh: export the backlog from Scrumwise to CSV, check that it contains nothing you don't want public, shorten full names the way the current file does, replace the old CSV, and rebuild `Backlog.md` in the same format (item text verbatim). Delete the old snapshot (user, 14 Dec); git history keeps it. The export may leave out items from completed epics, so say which ones are missing.

## Meeting minutes

The Scrum Master writes minutes in Drive. Meeting 02 decided "Bruker drive for møterefs, ikke git": the group writes and keeps minutes on Drive. Marius Kristensen copies them by hand into `docs/meetings/NN-<short-title>.md` so agents can see decisions (confirmed by the user, 2026-10-26). Drive links are not copied, because the repo is public. Retrospective minutes are a course deliverable (L4 slide 45).

## User research

Interview template and raw notes live on Drive ("Relevante Docs/Brukerinnsikt"). The repo has a copy of the template (`docs/research/InterviewGuide.md`). Raw notes for agent processing go in `docs/research/raw/`, which is git-ignored because it holds personal data. Only anonymised findings are committed.
