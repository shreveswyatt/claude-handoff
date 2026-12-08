---
name: ClaudeReceive
description: Pick up a named handoff from .handoffs/, verify the listed files against their current state, and continue with the next steps. Run manually at the start of a fresh session with /ClaudeReceive [name].
disable-model-invocation: true
argument-hint: "[handoff-name]"
---

# ClaudeReceive

Pick up work from a handoff created by `/ClaudeHandoff`, spending as few tokens as possible.

## Step 1: Find the right handoff

Handoffs live in `.handoffs/` at the project root (git root if in a git repo, otherwise the current working directory).

- **`$ARGUMENTS` given:** open `.handoffs/<arg>.md`. If there is no exact match, look for a unique partial match on filename or `title`. If still ambiguous or missing, show the list (below) and ask.
- **No argument:** read only the frontmatter (first ~8 lines) of each `.handoffs/*.md` file, never the full bodies. Show a compact list: `name | title | status | created | branch`.
  - If exactly one handoff has `status: open`, use it and say which one you chose.
  - If several are open, ask the user which to take. Do not guess.
- If `.handoffs/` is missing or empty, check for a legacy `HANDOFF.md` in the project root. Otherwise tell the user there is nothing to receive and stop.
- If the chosen handoff has `status: claimed`, warn that another session may already be working on it and ask before continuing.

## Step 2: Claim it

Edit the frontmatter of the chosen file: set `status: claimed` and add `claimed: <YYYY-MM-DD HH:MM>`. This stops other sessions from taking the same handoff by mistake.

## Step 3: Verify, don't blindly trust

Check only what the handoff references:
- Run `git status --short` and `git diff --stat` (if a git repo) and compare against section 4. Other tasks' changes may be present in the tree; ignore files not listed in this handoff.
- Check the current branch/directory against the `branch` and `worktree` frontmatter; flag a mismatch.
- Read ONLY the section 3 files you need for the next step, using targeted reads (line ranges / grep) for large files.
- Note any discrepancies (missing files, changes not present, files changed by someone else).

## Step 4: Brief the user and continue

Give a summary of at most ~8 lines: goal, current state, discrepancies, and the step you are about to take. Then:
- Do NOT retry anything in section 5 "What Failed" unless you have a concrete new reason, and state it.
- Continue with section 6 "Next Steps", starting at item 1. Ask first only if a discrepancy makes the steps unsafe or unclear, or an open question needs the user's input. Otherwise proceed without waiting.

## Rules

- Do not re-explore the whole codebase; the handoff exists to avoid that.
- Never read or edit other handoffs' bodies.
- When the task is finished, set `status: done` in the frontmatter. If work stops midway, suggest `/ClaudeHandoff <same-name>` to refresh the same file (which resets status to `open`).
