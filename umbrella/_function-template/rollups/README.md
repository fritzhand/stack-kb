# Rollups

Where this function's rollups land: one file per cycle, named `YYYY-MM-DD.md`, dated to the cycle ending. A rollup is the carved package the function produces with [`prompts/12-function-rollup.md`](../../../prompts/12-function-rollup.md) — its context summary, its index status block, its latest recap, any signals it is surfacing — with `restricted` excluded and the exclusions stated.

How a file gets here depends on the umbrella's mode:

- **Shared-repo:** prompt 12 runs inside the function's stack and writes `YYYY-MM-DD.md` into this folder directly.
- **Federated:** the function pushes the rollup to `exchange/<slug>/from-function/` in its own time. A human on the umbrella team moves the file here. The move is deliberate — receiving is an act, not a default — and it is the moment to update [`../record.md`](../record.md) and its row in the umbrella index, in the same pass.

## Append-only evidence

Files here are **never edited, never tidied, never consolidated.** They are what the function sent, as it sent it. If a rollup contained an error, the correction arrives in the next rollup; the original stays as the record of what was reported at the time.

Cite them as `(src: rollup YYYY-MM-DD)` — from the record, from a theme, from a signal's evidence column. That citation only works if the file is still exactly what arrived.

A rollup inherits the strictest sensitivity of its inputs — expect `internal`, and treat the folder that way. If a rollup arrives carrying `restricted` material, it does not get filed and it does not get quoted: tell the function, and let them send a clean one.
