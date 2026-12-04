# State files: State.md frontmatter plus an append-only log

Each project gets two files.

## State.md: the current truth

YAML frontmatter that tools can parse, plus a short human-readable body.

```yaml
---
schema: project-state/v1
project: Example App
slug: example-app
status: waiting_on_you    # active | waiting_on_you | qa_ready | planning | paused | blocked
phase: qa                 # concept | planning | build | qa | beta | shipped
updated: 2026-12-03T20:06:00-05:00
owner: Owner
gates:
  - id: r1-install
    title: Approve R1 debug install
    status: pending       # pending | approved | rejected | superseded
    decided_by: null
    decided_at: null
    source: Chief of Staff
    notes: "32/32 tests pass"
---
```

- **Gates are the approval queue.** A bot that needs a human decision adds a gate with `status: pending`. It does not ask in chat and wait.
- **Only humans flip gates** to approved or rejected. A dashboard (like Mission Control) or a manual edit records `decided_by` and `decided_at`.
- **Keep it short.** Resolved gates move to an archive file once the state file passes a line cap.

## log.md: what happened

Append-only, one dated bullet per event, with who did it:

```
- 2026-12-03 4:10 PM ET (Engineer): Implemented streak rollover, 12 new tests. DONE
- 2026-12-03 5:02 PM ET (Chief of Staff): Reran full suite. QA PASS
```

Outcome words at the end (DONE, QA PASS, HOLD, BLOCKED) make the log easy to scan and easy to parse.

## Why split them

State answers "where are we now?" in one read. The log answers "how did we get here?" without anyone rewriting history. Bots update State.md and append to the log; reviewers check both against the diff.
