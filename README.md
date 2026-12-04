# Bot Team Playbook

How I run software projects with a team of AI agents: one person, several bots, and a few plain-text files that keep everyone honest.

This is a working method, not a framework. Everything here is markdown you can copy into your own repo or notes vault.

## The short version

1. **Plan first, with the strongest model.** A planner writes a numbered plan with checkable gates. A human approves it.
2. **Execute with a cheaper model.** An executor implements the approved plan and nothing else, then writes a handoff file.
3. **Review independently.** A reviewer reads the diff, reruns the tests itself, and either accepts, accepts with fixes, or sends it back.
4. **Humans own the gates.** Installing on a real device, publishing, spending money and anything irreversible need an explicit yes.
5. **State lives in files, not chat.** Each project has a `State.md` (current truth) and an append-only `log.md` (history). Bots read those instead of scrolling old conversations.

## Contents

| File | What it covers |
| --- | --- |
| [docs/01-plan-execute-review.md](docs/01-plan-execute-review.md) | The plan-first, cheaper-executor, independent-reviewer loop |
| [docs/02-handoffs.md](docs/02-handoffs.md) | Short brief in, handoff file out |
| [docs/03-agents-md.md](docs/03-agents-md.md) | Writing an `AGENTS.md` rules file |
| [docs/04-notes-vault.md](docs/04-notes-vault.md) | A Karpathy-style notes vault: raw, wiki, index, log |
| [docs/05-state-files.md](docs/05-state-files.md) | `State.md` frontmatter plus an append-only log |
| [templates/BRIEF_AND_HANDOFF.md](templates/BRIEF_AND_HANDOFF.md) | Copy-paste brief/handoff template |
| [templates/AGENTS.md](templates/AGENTS.md) | Generic rules file |
| [templates/State.md](templates/State.md) | Project state file |
| [examples/vault/](examples/vault/) | A tiny example vault layout |

## Why bother

Agents are fast and confident. Most of the failures I hit were not bad code. They were lost context, a bot "verifying" its own work, or a step that should have needed approval quietly happening. Every rule in this repo exists because one of those happened.

The companion app [Mission Control](https://github.com/Themoyouknow13/mission-control) reads the `State.md` files described here and turns them into a dashboard and an approval queue.

## License

CC BY 4.0 for the text. Templates are CC0: copy them freely.
