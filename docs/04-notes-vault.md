# A Karpathy-style notes vault

The idea (popularized by Andrej Karpathy's "LLM wiki" notes): keep raw material and distilled knowledge separate, let an LLM maintain the distilled layer, and keep an index and a log so both humans and bots can find things.

```
vault/
  raw/        # sources as captured: clips, transcripts, exported chats, PDFs. Never edited.
  wiki/       # distilled pages, one topic per page, written and updated by agents
  index.md    # one line per wiki page: link + one-sentence summary
  log.md      # append-only: what was added or changed, when, by whom
  Projects/
    <Project>/
      State.md   # current truth (see 05-state-files.md)
      log.md     # project history, append-only
  Daily/
    2026-12-03 Daily Summary.md
```

## Rules

- **raw/ is immutable.** Agents read it; they never rewrite it. That keeps a trail back to the source.
- **wiki/ pages cite raw/.** Every claim links to where it came from.
- **index.md is the entry point.** A bot starting cold reads the index, not the whole vault.
- **log.md is append-only.** One dated bullet per change: `- 2026-12-03 4:10 PM ET (Engineer): ...`
- **Small files win.** Cap state files (for example 150 lines) and archive resolved items so bots do not burn tokens re-reading history.

A minimal layout is in [examples/vault/](../examples/vault/).
