---
name: run-prompt
description: Implement one SWI prompt from docs/prompts/ in this session and write its report.
argument-hint: "[NNN]"
disable-model-invocation: true
---

# Run prompt $ARGUMENTS

You implement one prompt in this session. You are the main session, so you can ask the user directly.

## 1. Find and check the prompt

1. Find `docs/prompts/<NNN>-*.md`, with `<NNN>` = `$ARGUMENTS` zero-padded to three digits. If there is no number, no match or more than one match, tell the user and stop.
2. Read its frontmatter `status`:
   - `ready`: continue.
   - `draft`: the PM has not finished it. Stop and say so.
   - `running`: another session may be on it. Ask the user before continuing.
   - `done`, `partial`, `blocked`, `failed`: ask the user whether to run it again.
3. For each prompt in `depends_on`, check that its status is `done`. If not, ask the user before continuing.
4. Read `docs/agents/workflow.md`.
5. Run `git status --short`. If there are uncommitted changes unrelated to this prompt, tell the user they would mix with this work and ask whether to continue.

## 2. Implement

1. Read `.claude/agents/implementer.md`. Follow its "Rules" and "Report" sections. Ignore its "Sprint mode" section.
2. Set the prompt's `status` to `running`.
3. Do the work.
4. When blocked, ask the user directly with `AskUserQuestion` (context, options, your recommendation) and continue with the answer. If the user cannot answer now, write a `blocked` report with the question in its Blocker section and stop.
5. Write `docs/reports/<same file name as the prompt>`. Use `${CLAUDE_PLUGIN_ROOT}/templates/artifacts/report.md` as the skeleton, with headings in the document language.
6. Set the prompt's `status` to the report's status.

## 3. Audit

If `auditor` in `workflow.md` is `every-prompt`, spawn `auditor` with the prompt path, the report and the changed files (`git diff -- <files>` plus new files). On REJECT, fix the findings, update the report and audit again; after `max_audit_rejections` rejections, ask the user. If `security: yes` is in the prompt's frontmatter and `security_review` is `on-trigger`, run `security-reviewer` first on the same files and fix `critical` and `high` findings.

## 4. Git

Apply `commit_after_implementation` from `workflow.md`:
- `auto`: commit the files this work changed, the report and the prompt. Stage them by path; never stage unrelated changes.
- `ask`: show the list of files and a proposed commit message, and commit only if the user agrees.
- `never`: do not commit.

Never push.

## 5. Finish

Tell the user the report status, the report path, and that the PM processes the report in its next session.
