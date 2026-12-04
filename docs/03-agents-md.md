# AGENTS.md: a rules file every bot reads first

Most coding agents look for an `AGENTS.md` (or similar) at the repo root. Keep it short, specific, and about *this* repo. A generic example is in [templates/AGENTS.md](../templates/AGENTS.md).

## What belongs in it

- How to build and test, as exact commands.
- What "done" means for any change (tests pass, lint clean, no new warnings).
- Hard limits: never commit to main, never push, never install on a real device, never touch secrets.
- Where state lives (`State.md`, `log.md`, handoff folder) and the rule that bots append to logs, never rewrite them.
- Style rules that the linter does not enforce.

## What does not belong

- Long background or history. Link to it.
- Anything secret. Assume the file will be read by every tool you ever plug in.
- Rules you will not enforce. If reviewers do not check it, drop it.
