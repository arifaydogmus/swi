---
name: write-adr
description: Record an architecture decision as a new ADR in docs/adr/ and mark the ADR it replaces as superseded. Used by the PM after the user decides.
---

# Write an ADR

Write an ADR only for a decision the user made (through a STOP-GATE or explicitly), or a routine decision closed by the `decide` skill. When `devils_advocate` is `on-adr`, the decision must have gone through `decide` first. An ADR records it; it does not make it.

1. **Number:** list `docs/adr/`; next number = highest `NNN` + 1, or `001` if empty. Slug: short, kebab-case, English.
2. **Template:** `${CLAUDE_PLUGIN_ROOT}/templates/artifacts/adr.md`. Headings and prose in the document language from `docs/agents/workflow.md`; frontmatter keys and values in English. `date` is today.
3. **Content:** Context (why a decision was needed), Decision (what, and that the user decided it), Options considered (each with its main trade-off), Consequences. Facts only; cite files and earlier ADRs.
4. **Supersede:** if this decision replaces an earlier ADR, set `supersedes: NNN` here. In the old ADR change only `status: superseded` and add `superseded_by: NNN`. Never change anything else in an accepted ADR.
5. **Status:** remove the decision from "Waiting on user" in `docs/status/pm-status.md`.
6. **Commit:** if `pm_commits_docs` is `yes` in `workflow.md`, commit the changed files.

Tell the user the file path.
