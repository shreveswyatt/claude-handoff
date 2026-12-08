# Claude Handoff

Context handoffs for Claude Code. Stop burning usage on long sessions: write a compact handoff, start a fresh session, and pick up exactly where you left off, without compacting and without making Claude re-read the whole codebase.

## Commands

- `/ClaudeHandoff [task-name]` writes `.handoffs/<task-name>.md` with six sections: Goal, Current State, Files Involved, What Changed, What Failed (and why), Next Steps. It ends by printing the `/ClaudeReceive` command to run next.
- `/ClaudeReceive [task-name]` loads that handoff, claims it, checks the listed files against their current state, then continues from the next steps. With no name it lists open handoffs so the right agent gets the right file.

Each handoff has a status (`open`, `claimed`, `done`), so multiple agents can work in parallel without overwriting each other.

## Install

```sh
git clone https://github.com/shreveswyatt/claude-handoff.git
cp -R claude-handoff/skills/ClaudeHandoff claude-handoff/skills/ClaudeReceive ~/.claude/skills/
```

Restart Claude Code, then use the commands above.

Tip: add `.handoffs/` to your `.gitignore` if you don't want handoffs committed.
