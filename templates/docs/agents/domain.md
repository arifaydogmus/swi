# Document map

<!-- Where each kind of content belongs. Agents read this before writing any document. -->

| Document | Answers | Rule |
|---|---|---|
| `CLAUDE.md` | Which global rules always apply? | If locked, changes only with user approval |
| `docs/CONTEXT.md` | What state is the project in right now? | Updated in place, no session log, max 9,000 characters |
| `docs/GLOSSARY.md` | What does this term mean in this project? | Shared language for user, PM and agents |
| `docs/adr/NNN-slug.md` | Why was this decision made? | Never edited; superseded by a new ADR (`Superseded by NNN`) |
| `docs/specs/<module>.md` | What are this module's rules? | Living document |
| `docs/status/pm-status.md` | Which work is where? | Active sprint, prompt states, decisions waiting on the user |
| `docs/status/pm-notes-<topic>.md` | What must we not get wrong again? | Lasting lessons; the PM copies relevant items into prompts |
| `docs/status/decision-queue.md` | Which decisions wait on the user while work continues? | Autonomous mode; the PM adds and clears items |
| `docs/prompts/NNN-slug.md` | What work is to be done? | Written by the PM |
| `docs/reports/NNN-slug.md` | How did the work end? | Written by whoever implemented it; same file name as the prompt |
| `docs/sprints/sprint-NN.md` | What is this sprint's goal and plan? | Written by the PM |
| `docs/issues/NNN-slug.md` | (file tracker only) What is the reported problem or request? | See `issue-tracker.md` |
| `docs/agents/*.md` | How is the workflow configured? | Setup decisions; single source of truth |

## Wrong homes

- Project state in the glossary, or definitions in CONTEXT.md. `docs/CONTEXT.md` is project state, not a glossary; terms go to `docs/GLOSSARY.md`. (Some tools use a root `CONTEXT.md` as a glossary; that does not apply here.)
- Session logs or dated diaries anywhere. CONTEXT.md is corrected in place.
- Decisions buried in reports or prompts only. Record them in an ADR, spec, CLAUDE.md or the glossary.
- Edits to an accepted ADR. Write a new one instead.

## Numbering

- Prompts, reports, ADRs and file-based issues use `NNN-slug.md`: three digits, zero padded, kebab-case slug.
- Next number = highest number in that directory + 1. Prompt, ADR and issue numbers are independent.
- A report has exactly the same file name as its prompt.
- Sprints: `sprint-NN.md`.
