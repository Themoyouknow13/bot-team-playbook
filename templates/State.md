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
# Example App: State

One paragraph on what this project is and where it stands.

## Open questions
- 
