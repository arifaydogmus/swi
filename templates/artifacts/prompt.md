---
number: {{NNN}}
title: {{TITLE}}
status: draft
# sprint: NN
# issues: [42]
# depends_on: [012]
# security: yes   # security-relevant; triggers the security review
---

# {{NNN}} — {{TITLE}}

## Goal

<!-- One or two sentences: what changes and why. -->

## Context

<!-- What the implementer needs to know: relevant files, specs, ADRs, prior prompts and reports. Point to sources; do not paste them. -->

## Constraints

<!-- Rules the work must respect. Include the relevant docs/status/pm-notes-*.md items verbatim, with their source file. -->

## Acceptance criteria

<!-- Numbered, checkable statements. The auditor checks each one. -->

1.

## Out of scope

-

## Report format

Write `docs/reports/{{NNN}}-{{SLUG}}.md` with frontmatter `prompt`, `status` (done | partial | blocked | failed) and `branch` (sprint mode), and the sections Done, Deviations, Open items, Decisions, and Blocker (only if blocked: one question for the user, with options).
