# Prompt 03 — Gap scan

What is missing, unverified, stale or contradictory — ranked by how much damage it will do.

Run after bootstrapping, then quarterly, and before any audit, review or leadership presentation. It is the honest health check on the stack itself, and it converts vague unease into a task list.

**Requires:** a stack with something in it, and a `stack/PROFILE.md` whose critical-gap checklists the owner has confirmed — the scan measures against those lists, so unconfirmed lists produce a scan against a guess. A partly filled stack is exactly what this is for.

---

```
Read AGENTS.md first, then stack/PROFILE.md.

You are auditing this function knowledge base for completeness and
reliability. You are not filling anything in. You are only reporting.

## Step 0 — Check the ground

If stack/INDEX.md is missing, or all ten sections are still status: tbd,
stop. The finding would be "everything is missing", which the owner already
knows and which no report improves. prompts/01-bootstrap-the-stack.md comes
first (or prompts/00-prepare-the-stack.md if PROFILE.md is still [TBD]).

If PROFILE.md's critical-gap checklists are still tagged
[NEEDS VERIFICATION], proceed, but say so at the top of the report: the
scan is measuring against lists the owner has not yet confirmed.

Anything past that is fair game. A half-filled stack is what this prompt
is for.

## Step 1 — Count

Read stack/INDEX.md and every section file. Take staleness-days from
PROFILE.md — do not assume 90. Report:

- Sections by status: source-of-truth / needs-verification / draft / tbd /
  conflict
- Sections by confidence: high / medium / low
- Files not reviewed within staleness-days
- Files with no named owner
- Total [TBD] markers, by section
- Total [CONFLICT] markers
- Facts with no citation

## Step 2 — The critical gaps

Some blanks matter far more than others, and which ones depends on the
function. PROFILE.md carries the owner's three checklists:

  CANNOT OPERATE WITHOUT
  CANNOT ANSWER TO OVERSIGHT WITHOUT
  WILL HURT LATER

Check every item on all three lists against what the stack actually holds.
An item counts as present only if it is written down, cited, and not [TBD]
— "the owner probably knows it" is exactly the condition these lists exist
to eliminate. Report each list with ☐ / ✓ per item.

Then check two things the lists themselves might miss:

- The always-on metric named in PROFILE.md: does 10-pulse hold a current,
  cited value for it? A stale or missing value here outranks almost
  anything else.
- Commitments: does 10-pulse carry the function's open commitments with
  owners and dates, or have they evaporated into memory?

## Step 3 — Rank them

Produce a ranked list. For each gap:

| Rank | Gap | Section | Why it hurts | How to close it | Effort |

Rank by DAMAGE IF LEFT OPEN, not by ease of closing. Something an auditor
will ask for in writing outranks something that is merely untidy.

"How to close it" must be an action, not a restatement. Not "document the
approval thresholds" but "ask the finance office for the delegation-of-
authority memo and file it against 06-money; if no memo exists, that
absence is the finding."

## Step 4 — Consistency check

- Do headline numbers agree across CONTEXT.md, every section, and any
  document in _inbox/? List every discrepancy.
- Does the budget in 06-money fit the operations described in
  04-operations and the services promised in 03-services?
- Does what 08-interfaces says this function provides to others match what
  03-services says it delivers?
- Do the compliance obligations in 07-compliance have corresponding
  procedures or calendar entries in 04-operations?
- Do the metrics in 10-pulse trace to records that 04-operations says are
  actually kept?

## Step 5 — The honest read

Three or four paragraphs, written as a coach who has read the whole stack:

- What is genuinely strong here
- What is being avoided — the question this owner has not asked themselves
- The single most important thing to fix before the next fixed point on
  the operating calendar in PROFILE.md, and why
- Anything in this stack you would not believe if you were the auditor,
  the board, or the person this function reports to

Be direct. Vague encouragement is worse than useless.

## Step 6 — Update the index

Fill in the "Status of the base" block in stack/INDEX.md: the counts, the
stale files, the open conflicts, and the top gaps from Step 3. Change
nothing else — this prompt writes one block of one file.
```

---

## Reading the result

**The ranked list is your roadmap.** Work down it. Do not work across the stack evenly — the top three gaps matter more than the remaining thirty combined.

**Step 5 is the one to sit with.** "What is being avoided" is where a good scan earns its keep, and it is usually correct in a way that is annoying.

**Expect this to be uncomfortable the first time.** A first scan on a real function typically finds no written spending authority, obligations with no owner, metrics nobody can trace to a record, and at least one commitment that lives only in somebody's head. That is normal. It is also exactly why running it is worth an hour — better you find these than the audit does.

If the critical-gap checklists themselves felt wrong during the scan — items missing, items that no longer matter — fix them in [`stack/PROFILE.md`](../stack/PROFILE.md) by hand. The lists are the owner's standard, and they are allowed to evolve.
