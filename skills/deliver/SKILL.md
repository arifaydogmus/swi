---
name: deliver
description: Deliver a task or the ready backlog end to end - decisions, prompts, implementation, quality gates, optional PR - and report what shipped and what waits on the user. Used by the PM for assisted and autonomous work.
argument-hint: "[task description | prompt numbers]"
disable-model-invocation: true
---

# Deliver

Run the work from request to delivery with the gates configured in `docs/agents/workflow.md`. Read it first, and `docs/status/pm-status.md` and `docs/status/decision-queue.md` (create the queue from `${CLAUDE_PLUGIN_ROOT}/templates/docs/decision-queue.md` if it is missing).

Input `$ARGUMENTS`: a task description, prompt numbers, or empty (= all `ready` prompts plus the open items of the decision queue that the user has since answered).

## Mode by `autonomy`

| `autonomy` | Meaning |
|---|---|
| `supervised` | Not for this skill. Tell the user to work through the PM step by step, or to change `autonomy` with `/swi:init`. Stop. |
| `assisted` | Interactive. Run through all steps without asking for routine approvals (team, waves, tasks). A gate stops you and you ask the user at once (STOP-GATE) |
| `autonomous` | Never blocks. A gate goes to the decision queue, only the dependent work waits, everything else continues. Runs headless: never call `AskUserQuestion`. Ends with a report |

The invocation of this skill is the approval of the plan. Per-wave and per-task approvals of `sprint_autonomy` do not apply.

## 1. Decide and write

1. New task: needs analysis (what, in and out of scope, what "done" means). Anything you cannot settle from the repository and the user's words is a gate; for `autonomous`, that is the queue, not a question.
2. Every decision goes through the `decide` skill.
3. Split the work into prompts with `write-prompt` (`status: ready`; `draft` for work blocked by a queued decision). Set `depends_on`. If sprints are on and there are 2 or more prompts, plan it as a sprint (`sprint-plan` steps 4-7, without its approval step).
4. Prompts beyond `max_prompts_per_run` stay `ready` for the next run.

## 2. Implement and gate

Run the `ready` prompts in dependency order. Mechanics are those of `sprint-start` (modes A, B, C, its quality gate, merges and blockers), with its approvals replaced by this skill's mode. If sprints are off, a branch `swi/batch-YYYYMMDD` plays the role of `sprint/NN` and the sprint file is skipped; the log goes to `pm-status.md`. If `commit_after_implementation` is `never`, run one prompt at a time in the working tree.

Quality gate per prompt, in this order:
1. **Security** (when `security_review` is `on-trigger` and the prompt has `security: yes`, or its diff touches the `security_triggers`): `security-reviewer` on the diff. `critical`/`high` findings go back to the implementer like an audit rejection. A finding marked "Needs user decision" is a gate.
2. **Auditor** (per `auditor`): as in `sprint-start`.
3. Rejections: send findings to the same implementer. After `max_audit_rejections`, it is a gate (accept as `partial`, follow-up prompt, or drop).

Blocked reports and failed prompts are gates, too.

## 3. Deliver

When the batch is done and `push_and_pr` is `branch-and-pr`: push only the delivery branch, open the PR with `gh pr create` or `glab mr create` (body: goal, prompts, reports, open decisions), then run the `pr-watch` skill once. Otherwise tell the user the branch is ready and that opening the PR is theirs. Never merge.

## 4. Report

Update `pm-status.md` (prompt statuses, "Recently finished", one "Waiting on user" line pointing to the queue). Tell the user, short:
- shipped: prompts, branch, PR,
- not shipped and why,
- decisions waiting, each with the question, your recommendation and what it blocks,
- what continued without them,
- budget hit (prompts, rejections), if any.

Commit `docs/` changes per `pm_commits_docs`. Never push anything except as in step 3.

## Unattended runs

The same skill runs without you present: schedule it (`/schedule`, `/loop`, or `claude -p` with the PM agent). Subagents cannot ask questions and a headless session cannot show permission prompts, so give it a permission allowlist that covers the git, test and build commands the project needs, and prefer a clean worktree or container.
