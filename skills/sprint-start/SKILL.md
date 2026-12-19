---
name: sprint-start
description: Run a planned SWI sprint - sprint branch, waves of implementers, auditor quality gate, merges, blockers via STOP-GATE, sprint summary. Used by the PM when the user asks to start the sprint.
---

# Start the sprint

## 0. Preconditions and mode

1. Read `docs/agents/workflow.md`, the sprint file `docs/sprints/sprint-NN.md` (the one with `status: planned`) and its prompts. Every prompt must be `ready`. If not, stop and say what is missing.
2. Pick the mode:

| Mode | When | How work runs |
|---|---|---|
| A. Worktrees | `worktrees: on` | Parallel implementers, each in its own worktree and branch `swi/NNN-slug`; the PM merges into `sprint/NN` |
| B. Agent Teams | `team: agent-teams` and commit is not `never` | The PM leads a team; teammates share the working tree on `sprint/NN`; the PM commits approved work |
| C. No commits | `commit_after_implementation: never` | One task at a time in the working tree; no sprint branch, no commits by the workflow |

3. Mode A only: check that `.claude/settings.json` has `"worktree": {"baseRef": "head"}`. If not, stop: without it worktrees branch from the default branch and miss earlier waves. Tell the user to re-run `/swi:init`.

## 1. Approval

If `autonomy` in `workflow.md` is `assisted` or `autonomous`, skip this step: the `deliver` skill invocation is the approval. Otherwise:

STOP-GATE (always): show the team (implementers in parallel, auditor, advisors) and the wave plan. Start only after approval.

## 2. Git preparation (modes A and B)

1. `git status --short`. Uncommitted changes outside SWI files (`CLAUDE.md`, `.claude/agents/`, `.claude/settings.json`, `.gitignore`, `docs/`) would be left out of the worktrees and mixed into merges: STOP-GATE on how to handle them (the user commits or stashes them; you never do).
2. Note the current branch as the base branch in the sprint file Log. `git switch -c sprint/NN`. The main checkout stays on `sprint/NN` for the whole sprint; never switch it away.
3. Commit the SWI setup and sprint documents on `sprint/NN`, whatever `pm_commits_docs` says (worktrees see only committed content): stage `CLAUDE.md`, `.claude/agents/`, `.claude/settings.json`, `.gitignore` and `docs/` by path, then commit (`Sprint NN: plan and prompts`).
4. Set the sprint file `status: running` and "Active sprint" in `pm-status.md`.

Mode C: set the statuses only.

## 3. Waves

For each wave in order. Ask approval before the wave if `sprint_autonomy` is `per-wave`, and before each task if it is `per-task` (never when `autonomy` is `assisted` or `autonomous`).

### Launch

Set each prompt's `status: running` as you launch it.

- **Mode A:** launch up to `parallel_implementers` implementers at once with the Agent tool, `subagent_type: implementer`, each with a name such as `impl-NNN`. Message: the prompt path, "Sprint mode: own worktree", the base branch `sprint/NN`. Launch the rest of the wave as slots free up.
- **Mode B:** spawn implementer teammates from the `implementer` definition, up to `parallel_implementers`. Message: the prompt path, "Sprint mode: shared working tree", and the files the sprint file assigns to that prompt.
- **Mode C:** launch one implementer at a time. Message: the prompt path, "Sprint mode: shared working tree", the assigned files.

### Each result

Read the report (mode A: `git show swi/NNN-slug:docs/reports/NNN-slug.md`; modes B and C: the file in the working tree).

- **`blocked`:** (when `autonomy` is `autonomous`: queue it with the `decide` skill, step 4, and carry on with the other tasks; resume this implementer when the answer arrives) STOP-GATE with the report's Blocker question. Send the answer to the same implementer with `SendMessage` (its name or agent ID) and wait for its new result.
- **`failed`:** STOP-GATE: retry with guidance, write a follow-up prompt, or drop the task.
- **`done` or `partial`:** run the quality gate.

### Quality gate

Skip the auditor if `auditor` is `off` (only possible with sprints off). If `security_review` is `on-trigger` and the prompt has `security: yes`, run `security-reviewer` first, as in `deliver` step 2. Spawn `auditor` (unnamed) with the prompt path, the report, and what to diff:
- mode A: branch `swi/NNN-slug` against base `sprint/NN`,
- modes B and C: the assigned files in the working tree (`git diff -- <files>` plus new files listed in the report).

- **REJECT:** send the findings to the same implementer with `SendMessage`, wait, and audit again. After `max_audit_rejections` (default 2) rejections, STOP-GATE (queue in `autonomous`): accept as `partial`, write a follow-up prompt, or drop the task.
- **APPROVE:**
  - Mode A: `git merge --no-ff swi/NNN-slug -m "Merge swi/NNN-slug"` on `sprint/NN`. On a conflict, run `git merge --abort` and open a STOP-GATE; never resolve code conflicts yourself.
  - Mode B: stage the assigned files and the report by path and commit on `sprint/NN`.
  - Mode C: nothing to merge or commit.
  - Set the prompt's `status` from the report and add a line to the sprint file Log.

### End of wave

All tasks of the wave are merged, accepted or resolved. Process the reports' Decisions sections (record them where they belong). Modes A and B: commit your `docs/` changes on `sprint/NN` before the next wave.

## 4. End of sprint

1. Sprint file: fill Summary (what shipped, what did not, lessons), `status: done`.
2. `pm-status.md`: prompt statuses, Active sprint cleared, Recently finished.
3. Propose pm-notes entries for recurring problems; record the approved ones.
4. Modes A and B: commit these `docs/` changes on `sprint/NN`.
5. Tell the user the sprint summary. Modes A and B: the main checkout is on `sprint/NN`; merging it into the base branch is the user's job. Never merge it, never push.
