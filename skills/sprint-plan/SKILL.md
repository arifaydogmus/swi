---
name: sprint-plan
description: Plan the next SWI sprint - triage, scope, prompts, dependency waves, sprint file, plan approval. Used by the PM when the user asks to plan a sprint.
---

# Plan a sprint

Read `docs/agents/workflow.md`. If `sprints` is `no`, tell the user sprints are off (re-run `/swi:init` to turn them on) and stop. If a sprint is still `planned` or `running` in `docs/sprints/`, ask the user how to proceed before planning another.

1. **Triage:** run the `triage` skill (skip if the tracker is `none`).
2. **Scope:** from the `ready-for-agent` issues and the user's own requests, propose a sprint goal and a set of work items. Settle goal and scope with a STOP-GATE.
3. **Split and own:** for each work item, ask `senior-developer` which files it will touch and how to split it into independent prompts. Ask other advisors where their expertise applies. Resolve user decisions with STOP-GATEs before writing prompts.
4. **Prompts:** sprint number `NN` = highest `docs/sprints/sprint-NN.md` + 1 (two digits), or `01`. Write each prompt with the `write-prompt` skill: `status: ready`, `sprint: NN`, `issues`, `depends_on`.
5. **Waves:** build the dependency graph from `depends_on`. Wave 1 holds prompts with no unfinished dependencies; each next wave holds prompts whose dependencies are in earlier waves. Within a wave, no two prompts may own the same file; move one of a conflicting pair to a later wave. Respect `parallel_implementers`: a larger wave runs in batches.
6. **Sprint file:** write `docs/sprints/sprint-NN.md` from `${CLAUDE_PLUGIN_ROOT}/templates/artifacts/sprint.md` (headings in the document language): goal, work table with files owned, waves, team. `status: planned`.
7. **Status:** set "Active sprint" in `docs/status/pm-status.md` to sprint NN (planned).
8. **Approval:** STOP-GATE on the plan: goal, prompts, waves, risks. Apply requested changes and ask again until approved.
9. **Commit:** if `pm_commits_docs` is `yes`, commit the sprint file, prompts and pm-status.

Tell the user the plan is ready and that "start the sprint" runs it (`sprint-start`).
