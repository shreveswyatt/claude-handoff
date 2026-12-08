---
name: ClaudeHandoff
description: Write a concise, named handoff document for the current task into .handoffs/ so a fresh Claude session can continue without re-reading everything. Supports multiple parallel handoffs. Run manually with /ClaudeHandoff [name].
disable-model-invocation: true
argument-hint: "[task-name]"
---

# ClaudeHandoff

Create a handoff file so a brand-new session can pick up this work with minimal re-reading. Be dense, specific, and short. No filler, no transcript recap.

## Where the file goes

Handoffs live in a `.handoffs/` folder at the project root (the git root if in a git repo, otherwise the current working directory). Create the folder if needed. Each task gets its own file: `.handoffs/<name>.md`, so parallel agents never overwrite each other.

**Choosing `<name>`:**
- If `$ARGUMENTS` is given, slugify it (lowercase, hyphens), e.g. `login-bug`.
- Otherwise derive a short slug from the task (2-4 words, e.g. `fix-auth-redirect`).
- Check `.handoffs/` first. If `<name>.md` already exists:
  - If this session is clearly the same task (the file's Goal matches, or this session started from `/ClaudeReceive <name>`), overwrite it: it is a snapshot, not a log.
  - Otherwise it belongs to a different task or agent. Do NOT overwrite it; pick a different name (append `-2` or a more specific word).

## Steps

1. Review the conversation. Use what you already know; do NOT re-read files or re-run commands just to write the handoff. One exception: run `git status --short` and `git diff --stat` (if a git repo) to confirm the file list. Only include changes that belong to THIS task, since other agents may have unrelated edits in the same tree.
2. Write `.handoffs/<name>.md` using the template below, starting with the frontmatter.
3. Tell the user the file path, then END your reply with the receive command on its own final line, with the real task name filled in and nothing after it. Use this exact format:

   ```
   Handoff saved to .handoffs/<name>.md
   To continue in a new session, run:
   /ClaudeReceive <name>
   ```

   The `/ClaudeReceive <name>` line must be the very last thing in the reply (e.g. `/ClaudeReceive login-bug`), so the user can copy it directly.

## Template

```markdown
---
name: <name>
title: <short task title>
status: open
created: <YYYY-MM-DD HH:MM>
branch: <git branch or "n/a">
worktree: <absolute working dir>
---

# Handoff: <short task title>

## 1. Goal
What we are working on and why. 1-3 sentences. Include success criteria / definition of done.

## 2. Current State
Where things stand: what works, what is half-done, what is broken. The exact point we stopped. Key decisions made and constraints the user stated.

## 3. Files Involved
One line each, with its role:
- `path/to/file.ext` — why it matters (e.g. "main logic, edited", "read-only reference", "test file")
Include build/test/run commands needed to verify state.

## 4. What Changed
Grouped by file:
- `path/to/file.ext` — what was added/removed/modified, and the intent
Note uncommitted work, new/deleted files, config or dependency changes.

## 5. What Failed (Dead Ends)
- **Tried:** what was attempted
  **Result:** the error or wrong behavior
  **Why it failed:** root cause, or best hypothesis (label as hypothesis if unconfirmed)
Include rejected approaches and why. Write "None" if there were none.

## 6. Next Steps
Ordered and actionable. The first item must be doable immediately.
1. ...
2. ...
Open questions for the user, if any.
```

## Rules

- Be specific: exact paths, function names, trimmed error messages, commands.
- No large code blocks or full logs; reference paths and line numbers.
- No secrets, tokens, or credentials.
- Distinguish verified facts from guesses.
- Keep it under roughly 150 lines.
- Suggest adding `.handoffs/` to `.gitignore` if the user doesn't want them committed (do not edit `.gitignore` yourself).
