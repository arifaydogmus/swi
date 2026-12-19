---
name: init
description: Set up the SWI document-based AI workflow in this project (CLAUDE.md, docs/, .claude/agents/). Re-run to complete missing parts or change setup decisions.
disable-model-invocation: true
---

# SWI setup

Set up the SWI workflow in the current project by asking the user a few rounds of questions and generating files from the templates in `${CLAUDE_PLUGIN_ROOT}/templates/`.

Talk to the user in their language. Never overwrite an existing file without the user's explicit answer for that file.

## 1. Inspect

1. Git: run `git rev-parse --show-toplevel` and `git rev-parse HEAD`. Note whether this is a git repository and whether it has a commit. Sprint worktrees need both; if either is missing, tell the user and continue (worktrees will be off unless they fix it before generation).
2. Existing SWI or project files: `CLAUDE.md`, `docs/` (list it), `.claude/agents/`, `.claude/settings.json`, `.gitignore`.
3. Re-run: if `docs/agents/workflow.md` exists, read it. Its values are the current decisions. Ask the user what to do:
   - (a) Only add missing parts, keeping all decisions: skip to step 3 with the current values.
   - (b) Change decisions: ask all rounds and mark each current value as the recommended option.
   - (c) Update the SWI files to the current templates, keeping all decisions. Recommend this when `swi_version` in `workflow.md` differs from the installed plugin version. Skip to step 3 with the current values; in step 3 regenerate `.claude/agents/*`, `docs/agents/*.md` and `CLAUDE.md` and treat every difference as a conflict. For `CLAUDE.md`, merge: update the SWI sections and keep the user's own sections, invariants and routing rows. Do not touch `docs/CONTEXT.md`, `docs/GLOSSARY.md`, `docs/status/`, or any prompt, report, ADR, spec, sprint or issue.
4. Stack detection: look for manifest and lock files (`package.json` + lock files, `pyproject.toml`, `requirements.txt`, `uv.lock`, `poetry.lock`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle*`, `*.csproj`, `Gemfile`, `composer.json`, `pubspec.yaml`, `Package.swift`, `project.godot`, `*.uproject`, `ProjectSettings/` for Unity, workspace files for monorepos). Report only what the files show.
5. Project name: from the manifest, otherwise the directory name.

## 2. Ask

One `AskUserQuestion` call per round, at most 4 questions per call and at most 4 options per question. The tool adds a free-text "Other" field to every question. Put the recommended option first and add "(Recommended)" to its label. Keep option descriptions short.

### Round 1 — Project

1. Project type (a), multi-select: Web App / Mobile / Backend/API / Game.
2. Project type (b), multi-select: CLI/Library / Data/ML / Monorepo / None of these.
3. Project and stack: if a stack was detected, option 1 is "Existing project: <detected stack and package manager>", option 2 is "New project". The user can type the stack in "Other". For a new project with no stack given, ask for it in a follow-up.
4. Document language: Turkish / English.

### Round 2 — Workflow

1. Work in sprints? Yes / No.
2. Issue tracking: GitHub Issues / GitLab Issues / File-based (`docs/issues/`) / None.
3. Roles: "Recommended: <set>" / "Core only: system-architect, senior-developer, auditor" / "All roles". The user types a custom list in "Other". The recommended set is the core roles plus, for each selected type:
   - Web App: ui-ux-designer, security-reviewer
   - Mobile: ui-ux-designer (platform guidelines focus)
   - Backend/API: security-reviewer, data-modeler
   - Game: game-designer, performance-engineer
   - CLI/Library: dx-reviewer
   - Data/ML: ml-engineer
   - Monorepo: union of the types of its parts; ask which types its parts are if unclear.
   If sprints are on, `auditor` is always included (it is the quality gate); say so if the user's list omits it.
4. Team infrastructure: Subagent team (Recommended) / Agent Teams (experimental, higher cost).

### Round 3 — Execution and git

1. Commit after implementation (`/swi:run-prompt`): Automatic / Ask first / Never.
2. Should the PM commit its document changes? Yes / No.
3. Sprint autonomy (only if sprints): Approve plan and start / + approve each wave / + approve each task.
4. Parallel implementers (only if sprints): 3 (Recommended) / 2 / 4 / 5.

### Round 4 — Rules

1. Test policy: Only when explicitly asked / With every change / Only in critical modules. For "critical modules", ask which modules if the user did not type them.
2. Language policy (code / user-facing text): Code EN, UI TR / Code EN, UI EN / Code TR, UI TR. Other combinations via "Other".
3. File header and comment policy: None / Only constraint and rationale comments / Required file header + constraint comments.
4. Lock CLAUDE.md (changes only with user approval)? Yes / No.

### Round 5 — Rules (continued)

1. May prompt numbers appear in tracked files (code, documents)? Yes / No.

### Round 6 — Quality gates

Defaults are conservative: every automatic step that costs extra agent calls is opt-in.

1. Auditor (read-only check of each implementation against its acceptance criteria): Sprint only (Recommended) / Every prompt / Off. With sprints on, Off is not offered.
2. Devil's advocate (a read-only agent that attacks decisions before they are closed; at most 2 rounds): On risky decisions (Recommended) / On every ADR / Always / Off.
3. Security review: On demand (Recommended, the PM asks `security-reviewer` when it sees fit) / On trigger (every prompt that matches security topics gets a security review before the audit). On trigger needs the `security-reviewer` role: add it and say so. For On trigger, ask what counts as security-relevant (default: authentication and authorization, payments, secrets, user input handling, dependency changes, file and network access).
4. PR review (a `code-reviewer` agent reviews a pull request): Manual (Recommended) / Automatic after a PR is opened / Off.

### Round 7 — Autonomy

1. Autonomy: Supervised (Recommended: the PM asks you at every decision and approval) / Assisted (you work alongside: the PM runs the whole delivery without routine approvals and asks at once when a decision is yours) / Autonomous (you hand over work and read the report later: decisions that are yours are queued in `docs/status/decision-queue.md` while unaffected work continues). Explain that gate classes (unverifiable values, security, hard-to-reverse, scope conflicts) always stop or queue, at every level.
2. PR comments (only if PR review is not Off, or autonomy is not Supervised): Report only (Recommended) / Fix trivial ones, queue the rest / Fix all after the decision is closed / Ignore.
3. Push and PR (only if autonomy is not Supervised): Never, I do it (Recommended) / Deliver may push its own branch and open a PR. It never merges, never force-pushes.

### Derived values

| Key | Value |
|---|---|
| `swi_version` | `version` from `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`; written on a first setup and in re-run modes (b) and (c), kept unchanged in mode (a) |
| `project_types` | selected types, comma-separated, English names |
| `project_stage` | `existing` or `new` |
| `doc_language` | `tr` or `en` |
| `team` | `subagents` or `agent-teams` |
| `commit_after_implementation` | `auto`, `ask` or `never` |
| `pm_commits_docs` | `yes` or `no` |
| `sprint_autonomy` | `plan`, `per-wave` or `per-task` |
| `auditor` | `off`, `sprint-only` or `every-prompt` (at least `sprint-only` when sprints are on) |
| `devils_advocate` | `off`, `on-adr`, `on-risk` or `always` |
| `security_review` / `security_triggers` | `on-demand` or `on-trigger` / the user's list, else `n/a` |
| `pr_review` | `off`, `manual` or `auto` |
| `pr_comments` | `off`, `report-only`, `fix-trivial` or `fix-all` (`off` if not asked) |
| `autonomy` | `supervised`, `assisted` or `autonomous` |
| `push_and_pr` | `never` or `branch-and-pr` (`never` if not asked) |
| `worktrees` | `on` only if sprints = yes, team = subagents, commit ≠ never, and the repo has a commit; else `off` |
| `test_policy` | `on-request`, `every-change` or `critical-modules` |
| `comment_policy` | `none`, `constraints-only` or `header-and-constraints` |
| `prompt_numbers_in_tracked_files` | `allowed` or `forbidden` |

If sprints are on and commit is `never`, tell the user: sprint work then runs one task at a time in the working tree, without worktrees or commits.

## 3. Plan and resolve conflicts

1. Build the file list (step 4) and show it to the user with one action per file: create, merge, or unchanged.
2. For every file that already exists and would change, show the difference between the existing file and what you would write, then ask: Merge (keep existing content, add what SWI needs) / Skip / Replace. Up to 4 files per `AskUserQuestion` call. Never replace without a "Replace" answer.
3. Ask for a final go-ahead before writing.

## 4. Generate

Translation rule: write headings and prose of generated documents in the document language. Keep in English: frontmatter keys, status values, `workflow.md` keys and values, triage state names, file and directory names, code identifiers. Agent files in `.claude/agents/` stay in English (they are instructions).

Fill `{{...}}` placeholders from the answers. Leave no placeholder unfilled; if a value is unknown, ask.

1. Directories: `docs/adr/`, `docs/specs/`, `docs/prompts/`, `docs/reports/`, `docs/status/`, `docs/agents/`; `docs/sprints/` only if sprints; `docs/issues/` only if the tracker is file-based. Add a `.gitkeep` to each empty directory.
2. Documents:
   - `docs/CONTEXT.md` from `templates/docs/CONTEXT.md`. The summary uses only what the user said and what the files show. Stay under 9,000 characters.
   - `docs/GLOSSARY.md` from `templates/docs/GLOSSARY.md`.
   - `docs/status/pm-status.md` from `templates/docs/pm-status.md`.
   - `docs/status/decision-queue.md` from `templates/docs/decision-queue.md`, only if `autonomy` is not `supervised`.
3. Configuration in `docs/agents/`:
   - `workflow.md`: fill every key. When sprints are off, write `n/a` for the sprint-only keys (`worktrees`, `sprint_autonomy`, `parallel_implementers`).
   - `issue-tracker.md`: keep only the chosen tracker's section.
   - `triage-labels.md`: as is (translated).
   - `workflow.md` also: fill the Quality gates and Autonomy values; `devils_advocate_agent` and `code_reviewer_agent` are `n/a` unless that agent is generated.
   - `domain.md`: drop the `docs/sprints/` row if sprints are off and the `docs/issues/` row unless the tracker is file-based.
4. Agents in `.claude/agents/`:
   - `pm.md`: `{{AGENT_LIST}}` = selected roles, `devils-advocate` when `devils_advocate` is not `off`, `code-reviewer` when `pr_review` is not `off`, and `implementer`, comma-separated. `{{ADVISOR_LIST}}` = selected roles only.
   - `implementer.md`: remove the `isolation: worktree` line when `worktrees` is `off`.
   - `devils-advocate.md` and `code-reviewer.md` from `templates/agents/`, under the conditions above. Generate `auditor.md` only when `auditor` is not `off`.
   - Each selected advisor from `templates/agents/<role>.md`. For `ui-ux-designer`, `{{PLATFORM_FOCUS}}` is `, with emphasis on the target platforms' guidelines (Apple HIG, Material Design)` when Mobile is selected, otherwise empty.
5. `.claude/settings.json`: read it if it exists and merge, keeping every existing key.
   - Agent Teams: set `env.CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` to `"1"`.
   - `worktrees` on: set `worktree.baseRef` to `"head"`, and add `.claude/worktrees/` to `.gitignore` if not already ignored.
   - If neither applies and the file does not exist, do not create it.
6. `CLAUDE.md` from `templates/claude-md/CLAUDE.md`: remove the leading template comment, keep each `[if ...]` block whose condition holds (without the markers), drop the others. Project description: two to four sentences from round 1. If `CLAUDE.md` already exists and the user chose Merge, add the SWI sections that are missing and keep the user's own sections and wording.
7. Do not commit anything.

## 5. Summary

Tell the user, briefly:
- the files created, merged and skipped,
- the decisions (one line each),
- if Agent Teams: the variable also changes ordinary delegation (named subagents start as teammates),
- if `worktree.baseRef` was set: every new worktree in this project, including `claude --worktree` sessions, now branches from the current HEAD,
- the PM's edit guard is a frontmatter hook in `.claude/agents/pm.md`; it runs only after the workspace trust dialog is accepted,
- the autonomy level, in one sentence of what it changes; if not Supervised: `/swi:deliver` runs work end to end, `/swi:pr-watch` handles a PR (schedule it with `/loop` or `/schedule` for unattended use),
- next step: start a **new session** (agents in a newly created `.claude/agents/` load only in a new session), then run `/swi:pm`, or `claude --agent pm` in the CLI.
