# Prompt 12 — Function rollup

The cycle's carved package, sent up. What the umbrella learns about this function, it learns from this file.

**Run it inside the function's stack, once per cycle, right after [`04-cycle-recap.md`](04-cycle-recap.md)** — same sitting, while the recap is warm. Ten minutes: the recap did the thinking; this prompt carves and delivers.

**This is the function's prompt.** The umbrella never runs it, in either mode. A rollup the function did not send is a rollup the umbrella does not have — that is the design, not a gap in it.

**Requires:** `stack/PROFILE.md` with shape `part-of-umbrella` (either mode), and a recap for the current cycle in `stack/10-pulse/recaps/`.

---

```
Read AGENTS.md first, then stack/PROFILE.md, stack/CONTEXT.md,
stack/INDEX.md and the most recent file in stack/10-pulse/recaps/.

You are carving this cycle's rollup — the package this function sends up
to its umbrella. Carving means projection: nothing enters the package
that the stack does not already hold, and nothing in it reads better
than the record behind it.

## Step 0 — Check the ground

PROFILE.md must say this stack sits under an umbrella — shape
part-of-umbrella (shared-repo) or part-of-umbrella (federated), with a
slug and a rollup destination. If it does not, stop and say so: a
standalone stack has nobody to roll up to. If the stack has recently
come under an umbrella and PROFILE.md has not caught up, the owner
updates PROFILE.md first — this prompt does not guess a destination.

There must be a recap dated to the current cycle in
stack/10-pulse/recaps/. If the latest recap is from a previous cycle,
stop and say so: run prompts/04-cycle-recap.md first, then this. A
rollup invents nothing — if the cycle has no recap there is nothing to
send, and a package assembled from stale material tells the umbrella
this cycle was recorded when it was not.

## Step 1 — Assemble the package

One file, four parts, in this order:

1. THE FUNCTION IN ONE LINE — the "In one sentence" line and the
   headline numbers from stack/CONTEXT.md, exactly as recorded, tags
   intact. A number that is [TBD] in CONTEXT.md is [TBD] here. The
   umbrella reading honest gaps is the design, not a bad look.
2. STATUS OF THE BASE — the self-audit block from stack/INDEX.md,
   verbatim: the status counts, files past staleness, open [CONFLICT]
   markers, and the biggest gaps in priority order.
3. THE RECAP, CARVED — if prompt 04 left an UMBRELLA carve with this
   cycle's recap, use it; it is exactly this feed. Otherwise carve the
   recap now, to the same standard as its LEADERSHIP carve: the numbers
   (always-on metric first), what moved, what did not, what we learned,
   the asks. Restricted stripped entirely, internal churn trimmed,
   exclusions stated. Do not soften a bad cycle — a rollup that only
   travels in good cycles teaches the umbrella that silence means
   trouble, one cycle too late.
4. SIGNALS SURFACED — if the UMBRELLA carve already carries surfaced
   signals, keep them. Then ask me: anything else this function wants
   to surface upward this cycle — a match, a gap, an opportunity, an
   alert? Write each in the format of worksheets/signal.md, with (src:)
   citations into this stack. A signal without a citation does not
   travel. Zero signals is a normal answer; do not manufacture one.

Front matter on the package: doc: rollup, subject: the slug from
PROFILE.md, audience: umbrella-team, owner: the function owner,
updated: the cycle ending date, sensitivity: the strictest of the
package's inputs, and a summary: line written for routing — cycle
ending, the always-on metric's value, one line of state.

## Step 2 — The leak check, mechanically

Before anything travels, check against the files, not against memory:

- List every stack file the package drew on. Grep that source list for
  "sensitivity: restricted" in front matter. If any source is
  restricted, remove what came from it and say so — restricted is never
  quoted, summarized, anonymized or alluded to in a rollup, in either
  mode.
- Grep the assembled package for "restricted" and for each item on
  PROFILE.md's sensitivity-defaults list. A hit is not proof of a leak,
  but every hit gets looked at and explained.
- Grep the package for "audience:" — the only audience line in it is
  its own (umbrella-team). Anything the umbrella sent down — a brief, a
  record extract — does not travel back up inside a rollup.
- Confirm the package's sensitivity field carries the strictest of its
  inputs. One internal source makes the whole package internal.

Report what you checked and what, if anything, you removed. Then close
the package with an exclusions block: the restricted files that exist
and were not touched — named, never described — and the claims that
stayed [TBD].

Show me the package as it will be sent, and wait for my yes.

## Step 3 — Deliver, per shape

Read the destination from PROFILE.md.

SHARED-REPO: write the package to umbrella/<slug>/rollups/YYYY-MM-DD.md,
dated to the cycle ending. Touch nothing else in umbrella/<slug>/ —
record.md beside it is the umbrella's file, not this function's.

FEDERATED: write the package to
exchange/<slug>/from-function/YYYY-MM-DD-rollup.md in this working
copy. Create the folder if it is missing — it is untracked on purpose;
it is a channel, not repository content. Then say plainly: the file is
staged, and a human moves it across the channel. Nothing in this prompt
sends anything.

## Output

  the rollup package    one file, delivered per shape above

Nothing in stack/ changes. The recap already recorded the cycle; the
rollup only carries it. If you find yourself improving a number or a
sentence for the package, stop — the fix belongs in the stack first, or
not at all.
```

---

## Notes

**Same sitting as the recap.** The recap is the thinking; the rollup is postage. Run them back to back and the rollup costs ten minutes. Run it a week later and you will be tempted to update the story — which is Step 0's job to prevent.

**What you send is all the umbrella has.** In federated mode, literally: the umbrella cannot read your stack and holds only what crossed the channel. A thin rollup makes a blind umbrella, and the fix is a fuller recap next cycle, not a braver rollup — see [`04-cycle-recap.md`](04-cycle-recap.md).

**In shared mode the umbrella could read everything. It works from this instead.** The scan ([`13-umbrella-scan.md`](13-umbrella-scan.md)) reads records and received rollups, not raw sections — which is why the leak check runs identically in both modes. Physical access is not the feed; the carved package is.

**The rollup never upgrades the record.** Tags travel with their facts: `[NEEDS VERIFICATION]` arrives as `[NEEDS VERIFICATION]`, and the umbrella cannot promote it either — only this function's owner can, back here in the stack.

**Commit before and after** in shared mode — the delivered rollup is repository content there. In federated mode the package is untracked by design; there is nothing to commit, because nothing in the stack changed.
