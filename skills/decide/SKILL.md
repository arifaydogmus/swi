---
name: decide
description: Close one decision in an SWI project - advisors, devil's advocate loop, then either record it or raise a gate (STOP-GATE, or the decision queue in autonomous mode). Used by the PM whenever a decision is needed.
---

# Decide

Read `docs/agents/workflow.md` (`autonomy`, `devils_advocate`, `devils_advocate_max_rounds`).

## 1. Propose

State the decision as a proposal: the question, the options with trade-offs, your recommendation and why. Ask the advisors whose expertise applies (self-contained questions). Their answers are input, not decisions.

## 2. Classify

The decision is a **gate** if it falls in a gate class: unverifiable value (scientific, business, legal, external), security, hard to reverse, scope or priority conflict, ambiguity where a wrong assumption causes harm. Everything else is **routine**: you decide it, record it where it belongs, and give the reason in one line.

## 3. Challenge

Run the devil's advocate when `devils_advocate` says so:
- `always`: every decision.
- `on-risk`: gates, and routine decisions you rate as costly to get wrong.
- `on-adr`: only decisions that will become an ADR.
- `off`: skip.

Loop, at most `devils_advocate_max_rounds` rounds: send `devils-advocate` the proposal, the options and what is already decided. Read its objections. Answer each with evidence from the repository or revise the proposal. Send the revised proposal back. Stop when the verdict is `HOLDS`, or when the rounds are used up.

## 4. Close or raise

- **Routine, and the verdict is `HOLDS` or `WEAKENED` with the changes applied:** closed. Record it.
- **Gate, or any `blocking` objection still open after the last round:** the decision is not yours. Raise it with the objection included:
  - `autonomy` is `supervised` or `assisted`: STOP-GATE with `AskUserQuestion` (context, options, recommendation, the open objection). Wait.
  - `autonomy` is `autonomous`: do not ask and do not stop. Add a block to `docs/status/decision-queue.md` (format in the file's comment), mark the work that depends on it `blocked`, and return "queued" to the caller so unaffected work continues. Update the "Waiting on user" line in `pm-status.md` to point at the queue.

## 5. Record

Once decided (by you or the user): architecture → `write-adr`; module rule → `docs/specs/<module>.md`; global rule → `CLAUDE.md` (with approval); term → `docs/GLOSSARY.md`. In the queue, move the item to Resolved.

A decision the user made and that you disagree with stays the user's. Record it as given.
