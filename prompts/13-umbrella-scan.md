# Prompt 13 — Umbrella scan

Every function's record and every received rollup read at once → what repeats, what moved, which handshakes disagree, and candidate signals drafted for a human to review.

**Monthly, as the umbrella owner.** Half an hour. It is the only org-level signal an umbrella gets for free, and the one most often replaced by asking function heads how things are going.

**Requires:** an umbrella configured by [`10-set-up-the-umbrella.md`](10-set-up-the-umbrella.md), `umbrella/<slug>/record.md` per function, and rollups received for the period. Three functions with records past `[TBD]` is the floor for patterns — the scan still maintains the tables below that, and the themes entry honestly reports the month as below threshold.

---

```
Read AGENTS.md first, then umbrella/README.md, umbrella/CONTEXT.md and
umbrella/rubric.md.

You are scanning the whole umbrella for what repeats, what moved and
what disagrees. Output is this month's entry in umbrella/themes.md,
three tables in umbrella/INDEX.md, and candidate signals in
umbrella/signals.md — drafted for a human, published by nobody.

## Step 0 — Check the ground

Read the mode from umbrella/CONTEXT.md. If none is recorded, stop:
prompts/10-set-up-the-umbrella.md has not run.

Ask me for the period if I have not given one. Default to the last
calendar month.

Count the functions in umbrella/INDEX.md whose record.md exists and is
past [TBD]. If fewer than three, say so: the matrix, attention and
health tables still get maintained below, but the patterns step will
report the month as below threshold — with two functions there is
nothing to find that a conversation would not find faster.

In federated mode, check exchange/*/from-function/ for rollups that
arrived but were never filed into umbrella/<slug>/rollups/. List any
you find and ask me before filing them — filing is clerical, but what
enters the record should be deliberate, so name each file and get a
yes.

## Step 1 — Read, inside hard boundaries

Read every umbrella/<slug>/record.md, and every rollup received in the
period in umbrella/<slug>/rollups/.

The boundaries. These are hard limits, not preferences:

- In federated mode, never read a function's raw sections. Not its
  stack/, not its inbox, not a path a human left open. The umbrella
  holds what functions sent — records and received rollups — and this
  scan reads exactly that.
- In shared-repo mode you may additionally open one thing per function:
  functions/<slug>/stack/08-interfaces/interfaces.md, for Step 4 —
  interfaces is the section built to be read across functions. Raw
  sections beyond that stay closed. The scan works from what was sent,
  in both modes, or the rollup stops meaning anything.
- In any mode, skip any file marked sensitivity: restricted. None
  should be reachable; if one has arrived inside a rollup, stop reading
  it and report it to me — that is a leak to fix, not material to use.
- Never aggregate [ASSESSMENT]s. If records carry attributed
  judgements, each stays one person's read of one function, with the
  name and date on it. Nothing in this scan counts them, averages them,
  or synthesizes an umbrella-wide view of anyone from them.

## Step 2 — The maturity matrix

Update the matrix in umbrella/INDEX.md — spine sections down, functions
across, the median per row. Use the levels recorded in each record.md,
with their "why this level" lines. Do not re-score anything: you have
not read the evidence, and a scan that quietly re-scores is how a
rubric stops meaning anything. A function with no scored levels keeps
"—" — unscored means no rollup has been scored yet, and the matrix
saying so is information.

## Step 3 — Patterns

A pattern needs three functions. Two is a coincidence.

For each, write the underlying gap, not the symptom. "Nobody can answer
budget questions" is a symptom. "Four functions carry cost figures
built from estimates rather than invoices" is the gap, and it names the
fix.

If there are no patterns this month, write that the month was empty. Do
not assemble three unrelated functions into a theme because the table
looks bad empty — an empty month honestly reported is the scan working.

## Step 4 — Handshakes

From whatever 08-interfaces registers are available to you — the raw
registers in shared-repo mode, whatever interface rows the rollups
carried in federated mode. If little is available, say so plainly; do
not infer edges the record does not hold.

Compare pairs: one function's provides-to register against the other's
depends-on register. Flag every mismatch as a [CONFLICT] candidate,
both sides cited:

- one function provides monthly what the other records as weekly
- a function depends on something no function records providing
- two functions each record the other as owning the same handoff

The umbrella does not resolve these and does not edit either register.
Each flag names the two functions that need to reconcile it.

## Step 5 — Asked five times

From the WHERE WE NEED HELP sections of the period's rollups and the
open questions in the records: anything the umbrella has now answered,
or been asked, five times belongs in writing rather than in a sixth
answer. Name where it should live — a shared document, an SOP in the
owning function's stack, a line in umbrella/CONTEXT.md.

## Step 6 — What moved

Levels that changed in the period — up or down — and the recorded cause
of each. The cause column is the point: if three functions moved the
same way for the same reason, that is something the org did that works,
and it is the one thing leadership reliably asks that a thin record
cannot answer. A level that went down is reported as down, not softened
into "consolidating."

## Step 7 — What to run next

Two or three, not ten. For each: the topic, why now, who it is for, and
whether it is a workshop, a clinic, or something that should simply be
written down once and sent.

## Step 8 — The attention table

Update the attention table in umbrella/INDEX.md, only from what is
observable in the record:

  gone quiet     no rollup received in 60 days
  unprepared     a fixed point approaching — budget close, audit, peak
                 season — with the relevant section unscored or at
                 level 1-2
  contradictory  guidance or handshakes that cannot both be followed,
                 from Step 4 or from the records

Each row gets what it needs, who should do it, and by when. A flag with
no owner is a worry, not an action.

## Step 9 — Candidate signals

Draft signals from Steps 3-8 into umbrella/signals.md, each in the full
worksheets/signal.md format: id (SIG-YYYY-NNN, continuing the
register's numbering), date, type (match | gap | opportunity | alert),
title in one line, the functions involved, evidence as (src:) citations
into records and rollups, why it matters in two or three sentences, a
proposed action, a proposed owner, status: new.

A signal without a citation does not enter the register. And nothing
you draft is published: status: new means awaiting human review, and
prompt 14 will not carry a signal that has not moved past it. Do not
mark anything reviewed yourself — that word is mine.

## Step 10 — The health of the record

Update the health table in umbrella/INDEX.md: records not updated in 30
days, functions with no rollup received in 60, records with no named
owner.

Say plainly if the record is too thin for this scan to mean much. That
finding is more useful than the scan.

## Output

  umbrella/themes.md     this period's entry: patterns, handshake
                         flags, asked-five-times, what moved, what to
                         run next. Append-only — add the month, never
                         edit or consolidate an earlier one.
  umbrella/INDEX.md      maturity matrix, attention table, health table
  umbrella/signals.md    candidate signals appended, all status: new

Update front matter (updated:, summary:) on all three in the same pass.
Records and function stacks are untouched — if you find yourself
editing umbrella/<slug>/record.md, stop. The record keeper updates the
record from what this scan reports; the scan itself writes only the
three files above.
```

---

## Notes

**It reads what was sent, never what it could reach.** The federated boundary is absolute, and the shared-repo discipline mirrors it on purpose: the one raw section the scan may open is `08-interfaces`, because that section exists to be read across functions. Everything else arrives carved, through [`12-function-rollup.md`](12-function-rollup.md), or not at all. An umbrella that browses raw stacks gets thinner rollups within a quarter, and then it knows less, not more.

**The patterns are the deliverable, and three is the floor.** An umbrella that finds a theme in every pair of functions will schedule twelve workshops a year and run none of them well.

**Step 5 is the cheapest thing in this file.** An answer given five times is a document nobody has written yet. Writing it once buys back an hour every month, indefinitely.

**Step 6 is the half that gets skipped.** Orgs reliably record what is wrong and rarely record what moved — which leaves them unable to answer the one question their leadership actually asks, and unable to tell which of their own interventions worked.

**If the scan is thin, do not fix the scan.** It is measuring the record, and the record is fixed by functions running [`04-cycle-recap.md`](04-cycle-recap.md) and [`12-function-rollup.md`](12-function-rollup.md) every cycle.

**Commit before and after.**

Next: review the new candidates in [`umbrella/signals.md`](../umbrella/signals.md) yourself — ten minutes, and it is the gate everything downstream depends on — then [`14-leadership-brief.md`](14-leadership-brief.md) when the brief is due.
