# AGENTS.md

Rules for any AI agent working in this repository. Read this before doing anything.

## Build and test
- Build: `<exact build command>`
- Test: `<exact test command>`
- Lint: `<exact lint command>`
- Before you change code, run the tests once and record the counts (baseline).

## Definition of done
- Tests pass (or the only failures are listed as known in `docs/KNOWN_FAILURES.md`).
- Lint is clean; no new warnings.
- A handoff file is written to `handoffs/<date>-<task>.md` using `templates/BRIEF_AND_HANDOFF.md`.

## Hard limits
- Do not commit to `main`, push, open PRs, or change repo settings unless the brief says so.
- Do not install on physical devices.
- Do not read, print, or commit secrets, keys, keystores, or `.env` files.
- Do not delete files you did not create.
- If a step needs a human decision, add a pending gate to `State.md` and stop.

## State
- Current truth: `State.md`. Update `status`, `phase`, `updated`.
- History: `log.md`. Append one dated bullet per event. Never edit old lines.

## Bug fixes
- Write a failing test first, show it fail, then fix and show it pass.

## Reporting
- Separate VERIFIED from NOT VERIFIED.
- Report real numbers (test counts, exit codes, sizes), not adjectives.
