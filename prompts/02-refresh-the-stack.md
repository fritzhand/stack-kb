# Prompt 02 — Refresh the stack

Folds new material into an existing stack **without flattening the corrections the owner has made by hand.**

Run monthly, or after anything significant: a budget revision, an audit report, a batch of meeting minutes, a new SOP, a reorganization, a stakeholder survey.

**Requires:** a bootstrapped stack, and something in `_inbox/` that was not there last time.

---

```
Read AGENTS.md first, then stack/PROFILE.md.

You are updating an existing function knowledge base with new material. The
critical constraint: THE OWNER HAS CORRECTED PARTS OF THIS STACK BY HAND.
Your job is to add, not to overwrite.

## Step 0 — Check the ground

Two things must hold. If either does not, name it and stop.

- stack/INDEX.md exists and its sections hold real content. If all ten are
  still status: tbd, there is nothing to refresh — a prepared-but-empty
  stack needs prompts/01-bootstrap-the-stack.md, and an unprepared one
  needs prompts/00-prepare-the-stack.md first.
- _inbox/ holds something added since the "Last full review" date in
  INDEX.md. If it does not, say so and stop rather than re-reading what has
  already been folded in. A refresh with no new material touches corrected
  files for no reason, which is the one thing this prompt exists to avoid.

## Step 1 — Find what is new

- List everything in _inbox/ added or modified since the date in
  stack/INDEX.md "Last full review"
- If that date is missing or you cannot tell, ask me which files are new
- Summarise each new file in one line

Show me this list and wait.

## Step 2 — Route it

For each new file, say which stack sections it affects — check the section
map in PROFILE.md, not your general sense of where such material goes — and
whether it:

  ADDS       — new information, no conflict with what is there
  CONFIRMS   — corroborates something currently needs-verification
  CONFLICTS  — disagrees with something already in the stack
  SUPERSEDES — an updated version of something already recorded

Show me this routing table and wait for approval before writing.

## Step 3 — Apply, carefully

Rules, in priority order:

1. NEVER overwrite anything marked [SOURCE OF TRUTH] or status:
   source-of-truth. If new material contradicts an owner-confirmed fact,
   do NOT change it. Flag it prominently:
   [CONFLICT — <new source> says X, but this is marked source-of-truth
   as Y. Owner decision needed.]

2. For CONFIRMS: leave the fact but note the corroboration. Then ask me
   whether to promote it to source-of-truth. Do not promote it yourself.

3. For SUPERSEDES: add the new version, keep the old one with its date, and
   mark which is current. History matters — a budget line that changed
   mid-year tells you something.

4. For ADDS: write it in with a citation, tagged [NEEDS VERIFICATION].

5. For CONFLICTS with unverified content: show both, cite both, flag it.
   Do not pick.

## Step 4 — Check for drift

Now scan the whole stack for internal inconsistency, whether or not it came
from the new material:

- Do headline numbers agree across every section? (Budget total, headcount,
  service count, stakeholder counts, the always-on metric.) These drift
  silently and get caught by an auditor doing arithmetic.
- Does the budget in 06-money still fit the capacity and vendor commitments
  in 04-operations and the service catalog in 03-services?
- Do the commitments carried in 10-pulse still match what 08-interfaces
  says the function owes other functions?
- Does CONTEXT.md still describe the function accurately, or has it moved
  since the page was written?
- Any section not reviewed within the staleness-days set in PROFILE.md?
  List them.

## Step 5 — Update front matter and index

Every file you touched: updated date, re-check status and confidence,
rewrite the summary if the substance changed. Then update the matching row
in INDEX.md and the "Status of the base" counts, in the same pass.

## Step 6 — Report

- What changed, by section
- Every conflict needing an owner decision, most important first
- Anything that has drifted or gone stale
- What the new material means: has anything you learned this cycle changed
  the picture? Say so plainly, even if it is unwelcome.

Start with Step 1.
```

---

## Notes

**Approve the routing table before it writes.** This is the step that protects your corrections. Ten seconds of reading here saves an hour of recovering hand-written content.

**Conflicts with `source-of-truth` are yours to resolve.** The AI is correctly forbidden from touching them. Usually the new source is right and your confirmation is stale — but sometimes the new source is a badly transcribed meeting, and only you know that.

**Commit first.**

```bash
git add -A && git commit -m "before refresh"
```
