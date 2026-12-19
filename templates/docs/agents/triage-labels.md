# Triage states

<!-- Label names (GitHub/GitLab) or `triage` frontmatter values (file tracker). Values stay in English. -->

| State | Meaning | Next step |
|---|---|---|
| `needs-triage` | Not yet reviewed | PM reviews it |
| `needs-info` | Cannot be acted on without more information | PM asks the reporter or the user |
| `ready-for-agent` | Clear, scoped and decided; an implementer can do it from a prompt | Candidate for a prompt or sprint |
| `ready-for-human` | Needs human work or a human decision outside the agents | User handles it |
| `wontfix` | Will not be done | Close with a reason (with user approval) |

An issue has exactly one state at a time.
