---
name: session-close
description: Close a session in an SWI project - update docs/CONTEXT.md in place, update docs/status/pm-status.md, propose lessons for pm-notes. Use when the user ends or wraps up a session.
---

# Close the session

## 1. docs/CONTEXT.md

Update the existing file in place so it describes the project as it is now:
- Correct facts that changed; remove facts that are no longer true.
- Add new facts to the existing section they belong in. Do not add new sections, dates or a session log.
- Keep it under 9,000 characters (check with `wc -m docs/CONTEXT.md`). The SessionStart hook cannot inject more. If it is over, compress: shorten wording, drop detail that lives in other documents and point to them instead.
- Write only what is verified in this session or in the repository.

## 2. docs/status/pm-status.md

Bring it in line with reality: prompt statuses (from prompt frontmatter and reports), active sprint, decisions still waiting on the user, recently finished work.

## 3. Lessons

Look for mistakes in this session that could happen again (a wrong assumption, a missed rule, a rework cause). For each, propose a one-line rule and the `docs/status/pm-notes-<topic>.md` file it belongs in. Ask the user with `AskUserQuestion` which to record; write only the approved ones. Skip this step if there is nothing worth recording.

## 4. Commit

If this is a PM session and `pm_commits_docs` in `docs/agents/workflow.md` is `yes`, commit the changed files under `docs/`. Otherwise do not commit. Never push.

## 5. Report

Tell the user in two or three lines what changed in which file.
