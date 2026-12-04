# Handoffs: short brief in, handoff file out

Chat history is a bad place to keep state. It gets long, it gets summarized, and the next bot reads a lossy version. Instead every task starts from a short brief file and ends with a handoff file.

## The brief

- One sentence goal.
- "Done means": a few checkable gates.
- Inputs as **paths**, not pasted text. If a file matters, give its path (and optionally a hash so the reader knows it has the right version).
- Constraints: what the bot must not do.

## The handoff

- What changed (files, ideally with hashes).
- Results against each gate, with the real numbers (tests run, failures, build exit codes).
- **Untested ranges:** what was not verified and why.
- The next step, in one line, and who owns it.

The template is in [templates/BRIEF_AND_HANDOFF.md](../templates/BRIEF_AND_HANDOFF.md).

## Tips

- Keep briefs under a page. If it needs more, the plan is not done yet.
- The handoff is what the reviewer reads first, then they check it against the diff.
- Store handoffs next to the project, named by date and task, so they double as history.
