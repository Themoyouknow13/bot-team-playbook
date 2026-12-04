# Plan, execute, review

Three roles, ideally three different models or sessions. The point is that no single agent both does the work and grades it.

## 1. Planner (strongest model, read-only)

- Reads the repo and the project's `State.md`. Does not edit code.
- Writes a numbered plan. Each step has a **gate**: a command or check that proves the step is done (`./gradlew testDebugUnitTest` passes, a screenshot exists, a count matches).
- Lists what is out of scope and what needs human approval.
- The human approves, edits, or rejects the plan. Nothing runs before that.

## 2. Executor (cheaper, faster model)

- Gets a short brief that points at the approved plan. Not the whole chat history.
- Works on a branch or a copy. No commits to main, no pushes, no installs on real devices unless the brief says so.
- Runs a baseline first (test counts before changes), so later numbers mean something.
- For bug fixes: makes the test fail first, then makes it pass ("red-green"), and reports both.
- Stops at checkpoints the plan defines and writes a handoff file.

## 3. Reviewer (independent)

- Reads the diff against the plan, not against the executor's summary.
- Reruns the tests and the build itself. A self-reported "all green" is a claim, not evidence.
- Returns one of: **accept**, **accept with fixes** (a short numbered list, pasted back to the executor), or **reject**.
- Separates what was *verified* from what was *not verified* (for example: "real camera capture not tested, needs a device").

## Rules that made the loop work

- **Time and spend caps per step.** "Cap 1 hour" in the brief stops runaway sessions.
- **One paste line.** The human forwards one short message between tools. The detail lives in files.
- **Untested ranges are written down.** Every handoff says what it did not check.
- **Humans decide product questions.** Bots can recommend; the owner picks (theme default, licensing, what goes public).
