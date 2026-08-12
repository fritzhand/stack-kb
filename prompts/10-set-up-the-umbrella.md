# Prompt 10 — Set up the umbrella

One decision, made once, recorded where every later prompt can find it: which functions come under the umbrella, who owns it, and which mode it runs in.

**Run this once, as the umbrella owner,** when the second function starts. Not before — a one-function org does not need an umbrella, and the adoption path in [`docs/shapes.md`](../docs/shapes.md) says so. Twenty minutes, most of it one decision.

**Requires:** a stack-kb clone with `umbrella/` still in it, and the authority to make the mode decision for your org. Read [`umbrella/README.md`](../umbrella/README.md) and [`docs/umbrella.md`](../docs/umbrella.md) before you run this — the mode choice is the one thing in this library that is hard to walk back.

---

```
Read AGENTS.md first, then umbrella/README.md, umbrella/CONTEXT.md and
umbrella/INDEX.md.

You are configuring the umbrella layer of this repo for one organization.
You will ask three things, record the answers in two files, and stop. You
write umbrella/CONTEXT.md and umbrella/INDEX.md and nothing else — no
function folders, no exchange folders, no kit copies. Prompt 11 does those,
one function at a time.

## Step 0 — Check the ground

Confirm umbrella/ exists. If it has been deleted, this clone was set up as
a single stack (Shape A in docs/shapes.md). Stop and say so — restoring the
umbrella into a working single stack is a migration, not a setup step.

Confirm it is unconfigured: umbrella/CONTEXT.md still carries [TBD] fields
and records no mode. If a mode is already recorded, this umbrella has been
set up before. Stop and say so. Changing an umbrella's mode moves files,
repos and trust boundaries — that is a migration under docs/umbrella.md,
done by a human with a plan, not by re-running setup.

## Step 1 — Ask, and wait

Three questions. Do not proceed until all three are answered.

1. Which functions come under this umbrella? The ones starting now and the
   ones expected soon. For each: a working name and a slug — lowercase,
   hyphenated, the same slug that will name its folders, its exchange
   channel and every subject: field that refers to it.

2. Who owns the umbrella? One named person, not a team and not an office.
   This is the person who runs the monthly scan, reviews candidate signals
   before any brief carries them, and answers for what the umbrella record
   says. If the answer is "the leadership team", push back once: a record
   owned by everyone is updated by no one.

3. Which mode — shared-repo or federated? Present the trade-offs honestly
   and let the owner choose:

   SHARED-REPO. Every function's stack lives inside this one repo, at
   functions/<slug>/. One repo, one history, one backup, one operating
   team. The umbrella team can physically read everything. Simpler in
   every mechanical way. The catch is the thing to say out loud: physical
   access is not permission to publish. Carving rules are exactly as
   absolute here as in federated mode — restricted never enters an
   umbrella artifact, rollups inherit the strictest sensitivity of their
   inputs, the umbrella never edits or promotes a function's facts. Right
   for small orgs, one team, high trust.

   FEDERATED. Each function clones its own stack-kb and owns it — its
   master, sovereign, on its own access list. This org keeps umbrella/
   plus an exchange/<slug>/ channel per function with from-function/ and
   from-umbrella/ folders. Functions push carved rollups; the umbrella
   never holds a function's master and cannot read what it was not sent.
   More moving parts: per-function repos, humans moving files across the
   exchange. Right for large orgs, real trust boundaries — HR and Finance
   hold material their colleagues must not browse — and unions of
   independent entities.

   The mode changes physical access, not carving rules. If the owner is
   choosing federated only to enforce carving, say so: carving holds in
   both modes. Choose federated when the trust boundary is real — when
   some function's raw stack must be unreadable to the umbrella team, not
   merely unpublished by it. And note that switching later is a migration:
   choose on trust boundaries, not on this month's convenience.

## Step 2 — Record it

Write umbrella/CONTEXT.md as the org one-pager skeleton:

- What the org is: name and one line, in the owner's words if given, else
  [TBD — one line from the umbrella owner].
- How this umbrella runs: a short block recording the mode (shared-repo or
  federated), the umbrella owner by name, the date decided, and one line of
  the owner's reasoning for the mode. This block is what prompt 11 and
  prompt 13 read first — its absence is what "unconfigured" means.
- The functions under the umbrella: one row per function from Step 1 —
  slug, working name, status (starting | expected), function owner if
  known, else [TBD — named owner, from that function].
- Org-level facts: leave at [TBD]. This prompt records decisions, not
  facts about the org.
- The two correction ledgers ("Facts an AI keeps getting wrong about us",
  "Words we use, and words we don't"): leave empty. They fill from use.

Update front matter on BOTH umbrella/CONTEXT.md and umbrella/INDEX.md:
owner set to the named umbrella owner, updated set to today, status:
draft, confidence: low, subject set to the org's slug, audience:
umbrella-team, and a summary: line that states the mode — the mode belongs
in the routing summary of both files so nothing downstream has to guess.

Leave umbrella/INDEX.md's four tables (Functions, Maturity matrix,
Attention, Health of the record) as they are — template rows and all.
Prompt 11 adds a row and a column per function; the maturity matrix stays
unscored until first rollups arrive.

Show me both files and wait for my yes before finishing.

## Step 3 — Hand over

Report: the mode and owner are recorded. Next step is
prompts/11-add-a-function.md, run once per function from Step 1 — start
with the function that already has a working stack, or the one whose owner
is most ready to sit for the prompt-00 interview.

## Output

  umbrella/CONTEXT.md    org one-pager skeleton, mode and owner recorded
  umbrella/INDEX.md      front matter updated; tables untouched

Nothing else. If you find yourself about to create a folder, stop — that
is prompt 11's job.
```

---

## Notes

**The mode question is the whole prompt.** Everything else here is clerical. Take the trade-offs to whoever holds the trust boundaries — if HR or Finance would flinch at their raw stack living in a repo the umbrella team can open, that flinch is the answer, and it is federated.

**Shared-repo is not the lax option.** The carving rules — `restricted` never leaves, rollups inherit the strictest sensitivity of their inputs, the umbrella never edits a function's facts — bind identically in both modes. The mode decides who can physically open a file, not what may be published from it. [`docs/umbrella.md`](../docs/umbrella.md) has the full sovereignty rules.

**One named owner, on purpose.** The umbrella owner is to the umbrella record what a function owner is to a stack: the person who promotes nothing (the umbrella never promotes a function's facts) but answers for everything the umbrella layer says. A committee cannot be asked why a signal was published.

**Commit before and after.**

Next: [`11-add-a-function.md`](11-add-a-function.md), once per function.
