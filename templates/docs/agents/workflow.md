# Workflow configuration

<!-- Single source of truth for the SWI setup decisions. Skills and agents read this file. Keys and values stay in English. Change it by re-running /swi:init or with the user's approval. -->

## Project

- swi_version: {{SWI_VERSION}}  <!-- SWI plugin version that last generated the SWI files -->
- project_types: {{PROJECT_TYPES}}
- project_stage: {{PROJECT_STAGE}}  <!-- new | existing -->
- stack: {{STACK}}
- doc_language: {{DOC_LANGUAGE}}  <!-- tr | en -->

## Roles

- advisors: {{ADVISORS}}
- implementer: implementer
- quality_gate: auditor  <!-- sprint mode -->
- devils_advocate_agent: {{DA_AGENT}}  <!-- devils-advocate | n/a -->
- code_reviewer_agent: {{REVIEWER_AGENT}}  <!-- code-reviewer | n/a -->

## Execution

- sprints: {{SPRINTS}}  <!-- yes | no -->
- team: {{TEAM}}  <!-- subagents | agent-teams -->
- worktrees: {{WORKTREES}}  <!-- on | off; on only with sprints + subagents + commit_after_implementation != never -->
- sprint_autonomy: {{AUTONOMY}}  <!-- plan | per-wave | per-task -->
- parallel_implementers: {{PARALLEL}}

## Quality gates

- auditor: {{AUDITOR}}  <!-- off | sprint-only | every-prompt; sprints on = at least sprint-only -->
- devils_advocate: {{DEVILS_ADVOCATE}}  <!-- off | on-adr | on-risk | always -->
- devils_advocate_max_rounds: 2
- security_review: {{SECURITY_REVIEW}}  <!-- on-demand | on-trigger; on-trigger needs the security-reviewer role -->
- security_triggers: {{SECURITY_TRIGGERS}}  <!-- on-trigger only, else n/a: what counts as security-relevant (topics, paths) -->
- pr_review: {{PR_REVIEW}}  <!-- off | manual | auto; needs the code-reviewer role -->
- pr_comments: {{PR_COMMENTS}}  <!-- off | report-only | fix-trivial | fix-all -->
- pr_comment_max_rounds: 3

## Autonomy

- autonomy: {{AUTONOMY_LEVEL}}  <!-- supervised | assisted | autonomous -->
- push_and_pr: {{PUSH_AND_PR}}  <!-- never | branch-and-pr; branch-and-pr lets /swi:deliver push its own branch and open a PR. Never merges. -->
- max_prompts_per_run: 10  <!-- /swi:deliver stops and reports after this many prompts -->
- max_audit_rejections: 2  <!-- per prompt, then it goes to the decision queue / STOP-GATE -->
- Gate classes that always stop the PM (queued when autonomy = autonomous): unverifiable values, security decisions, hard-to-reverse changes, scope or priority conflicts, harmful ambiguity.
- Never, at any autonomy level: merge into the main branch, force-push, push anything but the branch of the current delivery, resolve a PR thread.

## Git

- commit_after_implementation: {{COMMIT_POLICY}}  <!-- auto | ask | never; applies to /swi:run-prompt -->
- pm_commits_docs: {{PM_COMMITS}}  <!-- yes | no -->
- sprint_branch: sprint/NN
- task_branch: swi/NNN-slug
- Sprint documents (prompts, sprint file) are always committed to sprint/NN before the first wave.
- In sprint mode, implementers always commit on their task branch; merging into sprint/NN follows sprint_autonomy.
- Merging sprint/NN into the main branch is always left to the user. Never push or force.

## Rules

<!-- Mirrored as rules in CLAUDE.md. -->

- test_policy: {{TEST_POLICY}}  <!-- on-request | every-change | critical-modules -->
- critical_modules: {{CRITICAL_MODULES}}  <!-- only with critical-modules, else n/a -->
- comment_policy: {{COMMENT_POLICY}}  <!-- none | constraints-only | header-and-constraints -->
- code_language: {{CODE_LANGUAGE}}
- ui_language: {{UI_LANGUAGE}}
- claude_md_locked: {{CLAUDE_MD_LOCKED}}  <!-- yes | no -->
- prompt_numbers_in_tracked_files: {{PROMPT_NUMBERS}}  <!-- allowed | forbidden -->
