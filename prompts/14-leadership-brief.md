# Prompt 14 — Leadership brief

One page for a named audience: the reviewed signals, what moved on the matrix, what needs attention, and the one thing to decide.

**Monthly, or before a leadership meeting — after the scan, never instead of it.** It is deliberately the shortest umbrella prompt: a long brief does not get read, and a brief that does not get read has failed at its only job.

**Requires:** at least one umbrella scan on record (`umbrella/themes.md` has a month in it), and a named audience. Signals travel only at `status: reviewed` or `actioned` — if nothing has been reviewed, the brief says so rather than lower the bar.

---

```
Read AGENTS.md first, then umbrella/CONTEXT.md, umbrella/INDEX.md,
umbrella/signals.md and the latest entries in umbrella/themes.md.

Brief a named audience on the whole umbrella, on one page. Fixed slots,
every line cited, nothing padded.

## Step 0 — Check the ground

Ask me, and wait:

1. Who exactly is this for? A named audience — "the board", "the
   director's office", "the executive team". Not "leadership" in the
   abstract: the audience determines what may travel, and the carving
   rules key on it.
2. The date of the last brief, so movement has a baseline. If there has
   never been one, say so — the movement slot will read from the start
   of the record.

Then check the record. If themes.md has no entries, no scan has ever
run. Stop and say so: a brief assembled from an unscanned record is
worse than no brief, because the audience will believe it. Run
prompts/13-umbrella-scan.md first.

If the latest scan is older than the period this brief covers, proceed,
but say so in the closing line of the brief.

## Step 1 — Read, inside the rules

The maturity matrix, attention table and health table in
umbrella/INDEX.md; every signal in umbrella/signals.md at status:
reviewed or actioned; the themes.md entries since the last brief. Open
a record.md only to check a citation you are about to print.

Three rules on what may enter:

- Signals below reviewed do not travel. status: new is a candidate, not
  a finding — if the only signals are new, the slot says "nothing
  recorded" and the fix is my review, not a lowered bar. dismissed does
  not travel either.
- No [ASSESSMENT] enters the brief. If an attention row rests on
  somebody's judgement rather than the record, rewrite it to the
  observable fact — "no rollup in 74 days", not "disengaged" — or
  leave it out.
- Nothing sourced from a restricted file, in any form. Check sources,
  not memory.

## Step 2 — Write the brief

Exactly this shape. Add nothing to it.

  THE MONTH IN ONE LINE  the umbrella this period, one sentence, cited
  TOP SIGNALS            up to three, reviewed or actioned only. Each:
                         one line, why it matters, the proposed action
                         and its owner, (src:)
  MATRIX MOVEMENT        levels that changed since the last brief, with
                         the recorded cause; the medians if they moved
  ATTENTION              from the attention table: gone quiet,
                         unprepared fixed points, contradictory
                         handshakes — each with its owner
  DECIDE                 the one thing this audience should decide this
                         month, and the record behind it. One, not
                         three — a brief that asks for three decisions
                         gets none.

One page. Every line carries its citation — (src: umbrella/signals.md,
SIG-2026-004), (src: <slug> rollup 2026-07-31), (src: umbrella/INDEX.md,
attention table). Where a slot has nothing behind it, write "nothing
recorded" rather than filling it out. If DECIDE has no honest
candidate, "nothing requiring a decision this month" is a complete
answer.

## Step 3 — Say what is missing

End the brief with one line: what it could not answer, and which rollup
would have held it — which function's, which cycle. If the answer is
"most things", say that. It is the finding.

## Step 4 — Check before it travels

- Every signal named sits at reviewed or actioned in
  umbrella/signals.md — check the register, not memory.
- Grep the brief for "[ASSESSMENT" and for anything on the restricted
  defaults known to you; explain any hit or remove it. Report what you
  checked.
- State the brief's inherited sensitivity — the strictest of its
  inputs, which will almost always be internal — and therefore how far
  it may travel beyond the named audience: usually nowhere.

## Output

Report the brief. Save it only where I tell you, outside umbrella/ — it
is a derived artifact, not part of the record. Write nothing into
umbrella/ files: this prompt is read-only on the record, and the record
learns nothing from being briefed about.
```

---

## Notes

**Read in two minutes or it failed.** One page is a limit, not a target. Detail belongs in the record; the brief points at it — that is what the citations are for.

**The reviewed gate is the whole design.** A machine-drafted signal reaching leadership before a human has moved it past `new` is the failure this layer exists to prevent. The gate costs the umbrella owner ten minutes after each scan; skipping the review does not make the brief better, it makes the TOP SIGNALS slot empty — correctly.

**"Nothing recorded" is doing its job.** An empty slot stated plainly tells the audience the record's actual reach. A slot padded to look full tells them nothing, and teaches them to trust a record that has not earned it.

**If the brief comes back thin, that is the finding.** It means rollups are not arriving, or the scan is not running, and no prompt fixes that from the brief's side. The fix is functions running [`12-function-rollup.md`](12-function-rollup.md) every cycle and the owner running [`13-umbrella-scan.md`](13-umbrella-scan.md) monthly — not padding the brief.
