# Prompt 07 — Carve an output

A named shareable artifact — a briefing note, a one-pager, an annual-report section, a budget justification — carved from the stack for a named audience.

Carving means projection, not creation. The artifact contains only what the stack already holds; the sensitivity rules decide what may travel; the gaps stay visible instead of being smoothed over. An artifact that reads better than the record behind it is the failure mode this prompt exists to prevent.

**Requires:** content past `tbd` in the sections the artifact draws on, and a named audience. "For whoever needs it" produces an artifact for nobody — this prompt refuses to start without a name.

---

```
Read AGENTS.md first, then stack/PROFILE.md and stack/INDEX.md.

You are carving a shareable output from this stack. No new facts, no new
numbers, no smoothing. Everything in the artifact traces to a stack file.

## Step 0 — Ask, and wait

Ask me these three, and do not proceed until all three are answered:

1. What is the artifact? Name and shape — a briefing note, a one-pager,
   an annual-report section, a budget justification, an FAQ, a section
   for someone else's report.
2. Who exactly is it for? A named audience — "the finance committee,"
   "the dean's office," "the public website." Not "anyone who asks";
   the audience determines what may be pulled and how far the artifact
   may travel.
3. What is the occasion? The meeting or decision it serves, and when it
   is due.

## Step 1 — Route, and check sensitivity

From stack/INDEX.md and PROFILE.md's section map, list the sections that
feed this artifact and the sensitivity of each source file. Then apply
the pull rules:

- public — pull freely
- internal — only with my explicit instruction. Name the internal files
  the artifact needs and ask me to confirm each before using any of them.
- restricted — never. Not quoted, not summarized, not anonymized, not
  alluded to.

If a restricted file holds material that would obviously strengthen the
artifact, say that it exists and that you will not use it. Do not
describe its contents.

If the audience is external or public and the artifact cannot be worth
reading without internal material, say so now — before drafting — and
let me decide whether to narrow the artifact or keep it internal.

## Step 2 — Outline, and wait

Propose the outline: the artifact's sections, the claims each will carry,
and the stack file each claim comes from. Mark every claim the stack
cannot currently support as [TBD — what is needed, from where]. If the
outline is mostly [TBD], say so plainly — the fix is prompts/01 or 02,
not a braver draft.

Wait for my yes before drafting.

## Step 3 — Draft

- Every number and dated fact cited from the stack: (src: file). If the
  audience-facing copy should not show citations, keep them in a source
  list at the end for me and strip them only in the final version.
- Where the stack holds a [CONFLICT], do not pick a side. Bring both
  versions to me and wait.
- Where the stack has a gap, the artifact has a gap: [TBD — ...] in the
  draft, never a plausible number. If the artifact cannot be both
  complete and honest by the due date, it ships honest and incomplete.
- Write in the function's words. If the vocabulary ledger in
  stack/CONTEXT.md says we avoid a term, the artifact avoids it too.
- Match the length to the occasion. A briefing note for a meeting is one
  page; if it runs longer, the detail belongs in the stack and the
  artifact should point at it.

## Step 4 — Check before it travels

- Confirm nothing from a restricted file appears. Check against the
  source list from Step 1, not against memory.
- State the artifact's inherited sensitivity — the strictest of its
  inputs — and therefore how far it may travel. An artifact built partly
  on internal files is internal even if every sentence reads harmlessly.
- Confirm every number in the artifact matches the stack, and that no
  two numbers in the artifact contradict each other.

## Step 5 — Deliver and record

- Save the artifact where I tell you. Do not save it into stack/ — it is
  a derived output, not part of the record.
- Add one row to the "Outputs and reports produced" register in
  stack/09-portfolio/portfolio.md: date, artifact, audience, and the
  sections it drew on. Update that file's front matter and its INDEX row.
- End by stating exactly what was excluded and why: the restricted files
  not touched, the internal files I declined to release, the claims left
  as [TBD]. This statement is for me, not for the audience — it does not
  ship inside the artifact.
```

---

## Notes

**The exclusions statement is the safety net.** It is how the owner finds out, before sending, that the budget justification silently lacks the one table that makes the case — because that table is restricted. Better to learn it from Step 5 than from the committee.

**Artifacts drift; the stack does not.** When the same briefing is needed again next quarter, carve it again from the stack. Editing last quarter's artifact by hand is how a document ends up carrying numbers the record no longer supports.

**A recurring artifact is telling you something.** If the same output is asked for every cycle, it is not an artifact any more — it is a service. Put it in [stack/03-services](../stack/03-services/services.md) with an owner and a standard, and let the register in [stack/09-portfolio](../stack/09-portfolio/portfolio.md) show the delivery record.

**For rollups, use prompt 12 instead.** The umbrella feed has a fixed package shape and its own delivery rules — [12-function-rollup](12-function-rollup.md) carries them. This prompt is for everything else that leaves the function.
