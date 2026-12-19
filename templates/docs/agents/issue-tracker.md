# Issue tracker

<!-- Keep only the section for the chosen tracker; /swi:init removes the others. Commands are what the triage skill runs. -->

- tracker: {{TRACKER}}  <!-- github | gitlab | file | none -->

## github

- List open issues: `gh issue list --state open --limit 100 --json number,title,labels,body`
- Read one: `gh issue view <n> --json number,title,body,labels,comments`
- Set triage state: `gh issue edit <n> --add-label <state> --remove-label <old-state>`
- Comment: `gh issue comment <n> --body "<text>"` (only with user approval)
- Create the triage labels once: `gh label create <state>` for each state in `triage-labels.md`.

## gitlab

- List open issues: `glab issue list --opened --per-page 100`
- Read one: `glab issue view <n> --comments`
- Set triage state: `glab issue update <n> --label <state> --unlabel <old-state>`
- Comment: `glab issue note <n> --message "<text>"` (only with user approval)

## file

- Issues live in `docs/issues/NNN-slug.md` (numbering: highest existing number + 1).
- Frontmatter: `number`, `title`, `triage` (state from `triage-labels.md`), `created`.
- Set triage state: edit the `triage` field.

## none

- No tracker. Work enters only through the PM conversation; the triage skill does not apply.
