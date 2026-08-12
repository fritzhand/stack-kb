# Prompt 01 — Bootstrap the stack

**Run this once, after preparing.** It turns the material you gathered into a structured knowledge base, shaped by the profile you approved.

Expect it to take a while and to produce something roughly 40% correct. That is the intended outcome. The tags tell you which 40%.

**Requires:** a prepared stack — `stack/PROFILE.md` filled in and corrected by the owner ([`00-prepare-the-stack.md`](00-prepare-the-stack.md) does this) — and readable files in `_inbox/`. The gather list in [`_inbox/GATHER.md`](../_inbox/GATHER.md) does not need to be complete; bootstrap runs on whatever is there and marks the rest.

---

```
You are building a function knowledge base. Read AGENTS.md in this repo
first and follow it exactly — especially the rule that you never invent a
number. Then read stack/PROFILE.md in full: it is the configuration of this
stack, and every judgement you make below — what a section means, what
labels its registers carry, what counts as a critical gap — defers to it.

## What you are doing

Read everything in _inbox/ and use it to fill in stack/. The sections were
prepared for this specific function: epigraphs, register labels and the
section map in PROFILE.md already say what belongs where. You are replacing
[TBD]s with content extracted from the source material, and leaving [TBD]
wherever the sources do not answer the question.

## Step 0 — Check the ground

Two things must hold. If either does not, name it and stop.

First, open stack/PROFILE.md. If its fields are still [TBD] — no function
name, no section map — this stack has not been prepared. Stop and point at
prompts/00-prepare-the-stack.md. Bootstrapping an unprepared stack files
facts against generic section meanings, and the owner then pays twice: once
to prepare, once to re-route everything you filed in the wrong place.

Second, look in _inbox/. If it is empty, stop — there is nothing to build
from, and a stack written without sources is precisely the failure AGENTS.md
describes. Point at _inbox/GATHER.md for what to collect. If the inbox holds
only files you cannot read — scanned PDFs, image-only charts,
password-protected spreadsheets — list them and stop. Bootstrapping from
three readable files out of twenty produces a confident stack about a
function you have mostly not seen, and the owner will not be able to tell
which parts.

## Step 1 — Survey before you extract

Before writing anything, read a sample of every file in _inbox/ and report:

- What is in there: file by file, one line each — what it is and roughly
  how useful
- How the material maps onto the section map in PROFILE.md: which sections
  the inbox can feed, and which it cannot touch
- Which items on _inbox/GATHER.md are covered, and which are still missing
- Any file you could not read (scanned PDF, image-only chart, corrupt,
  password-protected) — list these explicitly, do not silently skip them

Charts and diagrams inside slide decks and PDFs are invisible to text
extraction. If you find pages whose substance is a graph or an org chart,
say so and ask the owner to export those as images so you can read them.

Stop here and show me this survey before continuing.

## Step 2 — Write CONTEXT.md first

stack/CONTEXT.md is the one-pager every other task in this repo reads.

Fill in every field from the sources. Where a field has no source, write
[TBD — what is needed, from where]. The one-sentence description of the
function should match the mandate line in PROFILE.md unless the sources
contradict it — and if they do, flag that, because the owner wrote the
mandate line three weeks ago at most.

Keep the "Words we use, and words we don't" ledger seeded during prepare;
add to it only where the sources show the function's own usage.

Set front matter: status: needs-verification, confidence: low. Do not set
source-of-truth on anything — only the function owner may do that.

Stop and show me CONTEXT.md before continuing.

## Step 3 — Fill the ten sections

Work through stack/01-mandate to stack/10-pulse in order. For each:

- Check the section map row in PROFILE.md first: what this section means
  for THIS function is what governs what you file here.
- Replace [TBD] with content extracted from _inbox/, into the registers as
  labeled — the row labels were prepared for this function on purpose.
- Cite the source of every fact: (src: filename, page or date).
- Leave [TBD — specific thing needed, and where it would come from] where
  the sources are silent. Do NOT fill a table cell with a plausible value
  because the table looks bad empty.
- Where two sources disagree, write [CONFLICT] and show both with
  citations. Never silently pick one.
- In 10-pulse, give the always-on metric named in PROFILE.md its row first.
  If the sources do not give its current value, that is a [TBD] worth
  flagging loudly — it is the number the owner said must never be lost
  sight of.
- Update each file's front matter: owner (from PROFILE.md unless the
  sources name someone else — then ask), updated (today), status,
  confidence, sensitivity (respect the defaults in PROFILE.md's
  sensitivity section), and a summary line written for routing — "what is
  in here, plus what state it is in."

Keep the epigraphs and guidance text in place — they were written for the
owner during prepare, not scaffolding to delete.

## Step 4 — Build the index

Rewrite stack/INDEX.md so every row reflects reality: owner, date, status,
sensitivity and the actual summary line from each file's front matter.

Fill in the "Status of the base" counts honestly.

## Step 5 — The gap report

Finish with a report, not a celebration. Open PROFILE.md's three
critical-gap checklists — CANNOT OPERATE WITHOUT, CANNOT ANSWER TO
OVERSIGHT WITHOUT, WILL HURT LATER — and check every item on them against
what the stack now holds. Then tell me:

1. Every critical-gap item still open, grouped by list. These outrank
   everything else below.
2. The five biggest remaining gaps, ranked by how much damage each will do
   if left open. For each: what is missing, why it matters, and
   specifically how to close it — usually a named item from
   _inbox/GATHER.md still ungathered.
3. Every [CONFLICT] you found, with both versions and both sources.
4. Any claim in the source material that looks wrong, internally
   inconsistent or unsupported. Say so plainly.
5. What percentage of the stack is genuinely sourced versus [TBD]. If your
   honest answer is above 70%, re-check — either the source material is
   unusually complete or you have filled gaps with inference.
6. What to gather next, in order.

## Rules — these override anything else

- NEVER invent a number, date, name, budget line, headcount or deadline.
  No source means [TBD].
- Everything you extract defaults to [NEEDS VERIFICATION]. You may not
  promote anything to [SOURCE OF TRUTH]; only the function owner can.
- Cite every fact.
- Do not modify anything in _inbox/. It is read-only evidence.
- Do not modify PROFILE.md. It is the owner's configuration; if the sources
  contradict it, report the contradiction in Step 5.
- Write plainly. No marketing language, no emoji. Use the function's own
  words for its services and stakeholders where the sources show them.
- A visibly incomplete stack full of honest [TBD] markers is the goal. A
  polished, complete stack full of quiet guesses is the failure mode.

Start with Step 1.
```

---

## After it finishes

1. **Read `stack/CONTEXT.md` line by line.** It will be confidently wrong in places. Fix it by hand.
2. **Promote only what you have personally confirmed** to `status: source-of-truth`.
3. **Commit.**

```bash
git add -A && git commit -m "Stack v0.1 — bootstrapped"
```

4. **Stop for today.** Do not try to correct all ten sections in one sitting. Correcting is slower than generating, and that asymmetry is the real cost of the method. Budget for it across a couple of weeks, at whatever cadence the function's calendar allows.

Next: [`03-gap-scan.md`](03-gap-scan.md), then your first recap with [`04-cycle-recap.md`](04-cycle-recap.md).
