---
name: triage
description: Triage open issues from the configured tracker (GitHub, GitLab or docs/issues/) into needs-triage, needs-info, ready-for-agent, ready-for-human or wontfix. Used by the PM.
---

# Triage issues

1. **Config:** read `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`. If the tracker is `none`, say triage does not apply and stop.
2. **Read:** list open issues with the commands in `issue-tracker.md`. Select those with no triage state or with `needs-triage`, plus `needs-info` issues that got new information.
3. **Assess** each selected issue and propose one state:
   - `ready-for-agent`: the outcome is clear, the scope fits one or a few prompts, and no user decision is open.
   - `needs-info`: something essential is missing; note what.
   - `ready-for-human`: needs human work or a decision outside the agents.
   - `wontfix`: out of scope or obsolete; give the reason.
   - Keep `needs-triage` if you cannot tell. For unclear technical questions, ask the relevant advisor; for decisions only the user can make, collect them for step 4.
4. **Confirm:** show the user a table (issue, title, proposed state, one-line reason) and the open questions. Get approval with `AskUserQuestion` before writing anything to the tracker.
5. **Write:** apply the approved states (labels on GitHub/GitLab, creating missing triage labels first with approval; the `triage` field for file-based issues). Post comments only if the user asked for them.
6. **Record:** decisions the user made go to their proper place (see the STOP-GATE rules in the PM role). Update `docs/status/pm-status.md` if relevant. If `pm_commits_docs` is `yes`, commit changed files under `docs/`.

Report the counts per state and the `ready-for-agent` issues.
