<!--
SWI CLAUDE.md template. /swi:init fills {{...}} from the setup answers, keeps or drops each
`[if ...]` block, removes these HTML comments, and writes the result in the document language.
-->

# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Session Protocol

- At session start, `docs/CONTEXT.md` is added to context automatically (SWI SessionStart hook). If it is missing from context, read it.
- At the end of a session, run `session-close`: it updates `docs/CONTEXT.md` and `docs/status/pm-status.md` and proposes lessons for `docs/status/pm-notes-*.md`.
- Write reports or session records only when asked. Prompt reports are the exception: whoever implements a prompt writes its report.

[if claude_md_locked = yes]
## This File Is Locked

Do not change this file without the user's explicit approval. Content that belongs elsewhere goes elsewhere (see "Where Content Belongs"); only global rules that always apply live here.
[end]

## Where Content Belongs

| Content | Home |
|---|---|
| Global rules that always apply | `CLAUDE.md` |
| Current project state | `docs/CONTEXT.md` (in place, max 9,000 characters) |
| Term definitions | `docs/GLOSSARY.md` |
| Why a decision was made | `docs/adr/NNN-slug.md` (never edited; superseded) |
| A module's rules | `docs/specs/<module>.md` |
| Which work is where | `docs/status/pm-status.md` |
| Lessons not to repeat | `docs/status/pm-notes-<topic>.md` |
| Work to be done / how it ended | `docs/prompts/NNN-slug.md` / `docs/reports/NNN-slug.md` |

Wrong homes: project state in the glossary, definitions in CONTEXT.md, session logs anywhere, decisions recorded only in a report. Full map: `docs/agents/domain.md`.

## General Principles

- Do not guess, assume or invent. Unverifiable values (scientific, business, legal, external) come from the user. When unsure, ask.
[if test_policy = on-request]
- Tests: do not write tests unless explicitly asked.
[end]
[if test_policy = every-change]
- Tests: every change ships with tests that cover it.
[end]
[if test_policy = critical-modules]
- Tests: write tests for changes in critical modules ({{CRITICAL_MODULES}}); elsewhere only when asked.
[end]
[if comment_policy = none]
- Comments: no comments unless asked.
[end]
[if comment_policy = constraints-only]
- Comments: only to state a constraint or the reason behind non-obvious code. Never restate what the code does.
[end]
[if comment_policy = header-and-constraints]
- Comments: every source file starts with a short header stating its purpose; otherwise comment only constraints and non-obvious reasons.
[end]
[if prompt_numbers = forbidden]
- Do not mention prompt numbers in code or documents. Exceptions: `docs/prompts/`, `docs/reports/`, `docs/status/`, `docs/sprints/`.
[end]

## Invariants

New invariants are added only with the user's approval.

## Routing

| When | Use |
|---|---|
| A session ends | `session-close` skill |
[if autonomy != supervised]
| Deliver a task or the backlog end to end | `deliver` skill (PM) |
| Review a PR and handle its comments | `pr-watch` skill (PM) |
[end]

## Language Policy

| Scope | Language |
|---|---|
| Code (identifiers, comments, commit messages) | {{CODE_LANGUAGE}} |
| User-facing text | {{UI_LANGUAGE}} |
| Project documents (`docs/`) | {{DOC_LANGUAGE}} |

## When You Are Blocked

Stop. Explain what blocks you and why. Ask one targeted question, with options when there are any. Do not work around the blocker.

## Agent Configuration

- Workflow, git and execution settings: `docs/agents/workflow.md`
- Issue tracker: `docs/agents/issue-tracker.md`
- Triage states: `docs/agents/triage-labels.md`
- Document map: `docs/agents/domain.md`
