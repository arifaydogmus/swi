---
name: write-prompt
description: Write a new SWI prompt in docs/prompts/ - next number, prompt template, relevant pm-notes in Constraints. Used by the PM after the work is decided.
---

# Write a prompt

The implementer sees only the prompt file and the repository, never this conversation. Everything decided here must be in the prompt.

1. **Ready?** All decisions the work depends on are made (open STOP-GATEs first). Otherwise write it as `status: draft` and list the open questions under Context.
2. **Number:** list `docs/prompts/`; next number = highest `NNN` + 1, or `001` if empty. Slug: short, kebab-case, English.
3. **Template:** `${CLAUDE_PLUGIN_ROOT}/templates/artifacts/prompt.md`. Headings and prose in the document language from `docs/agents/workflow.md`; frontmatter keys and status values in English.
4. **Frontmatter:** `number`, `title`, `status` (`ready`, or `draft` per step 1). Add `sprint`, `issues` and `depends_on` only when they apply. Add `security: yes` when `security_review` is `on-trigger` and the work matches `security_triggers`.
5. **Body:**
   - Goal: one or two sentences.
   - Context: point to files, specs, ADRs, glossary terms, earlier prompts and reports. Include the decisions taken with the user.
   - Constraints: search `docs/status/pm-notes-*.md` for items related to this work and copy them verbatim, each with its source file. Add constraints from specs and ADRs.
   - Acceptance criteria: numbered, each checkable by reading code or running something. No vague criteria.
   - Out of scope: what the implementer must not touch.
   - Report format: keep the template text.
6. **Status:** add the prompt to the Prompts table in `docs/status/pm-status.md`.
7. **Commit:** if `pm_commits_docs` is `yes` in `workflow.md`, commit the new prompt and pm-status.

Tell the user the file path and, for a single task, to run `/swi:run-prompt NNN` in a separate session.
