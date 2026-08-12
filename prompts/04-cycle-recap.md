# Prompt 04 — The cycle recap

**The pulse.** Thirty minutes, once a cycle, forever. The cycle — weekly, fortnightly or monthly — is whatever [`stack/PROFILE.md`](../stack/PROFILE.md) says it is.

The only part of this system that compounds. Run it in the first cycle, before anything impressive has happened — the discipline is what you are building, not the report.

**Requires:** `stack/PROFILE.md` with a recap cycle chosen, and `stack/10-pulse/pulse.md` with its metrics defined. Nothing else — this prompt is meant to run on a thin stack, and the first recap has no previous one to read.

---

```
Read AGENTS.md first, then stack/PROFILE.md, stack/CONTEXT.md,
stack/10-pulse/pulse.md and the most recent files in stack/10-pulse/recaps/ —
the last four to six, if that many exist.

You are producing this cycle's recap. Fixed shape, one page, thirty minutes.
The cycle length — weekly, fortnightly or monthly — is set in PROFILE.md.
Use it everywhere below: "cycle" means that period, and the recap is dated
to the cycle ending.

## Step 0 — Check the ground

If PROFILE.md has no recap cycle set, stop and ask me to pick one — weekly,
fortnightly or monthly — and record it in PROFILE.md before going on.

If pulse.md has no metrics defined yet, stop and ask me to name three to six
first — a recap without metrics is a diary entry.

An empty recaps/ folder is fine and means this is the first recap; say so
and carry on.

## Step 1 — Set up

- Confirm the cycle ending date.
- If this is the first recap, help me define the 3-6 metrics first, using
  the rules and the starter shapes in stack/10-pulse/pulse.md. Metric #1 is
  always the always-on metric named in PROFILE.md. Every metric must fall
  out of records the function already keeps — if gathering it needs special
  effort each cycle, it is the wrong metric and it will be abandoned by the
  fourth cycle.
- Otherwise: pull last cycle's values and the open commitments from
  pulse.md and the last recap.

## Step 2 — Ask me for this cycle

Ask, and wait. Do not proceed on assumptions.

1. This cycle's value for each metric — the always-on metric first
2. What actually happened — delivered, closed, fixed, signed, hired, filed
3. Which of last cycle's commitments did NOT get done, and why
4. What did you learn? A complaint pattern, a process that failed, a
   deadline that surprised you, a question from leadership or an auditor
   you could not answer from the record
5. What are you committing to next cycle?
6. What do you need help with, and from whom?

If I give a vague answer to 2 or 5, push back once and ask for the number.

## Step 3 — Write the recap

Use worksheets/cycle-recap.md. Six sections, in order:

1. THE NUMBERS — table with this cycle, last cycle, delta. The always-on
   metric from PROFILE.md first, always, whatever else is happening.
2. WHAT MOVED — concrete and countable. "Closed 41 work orders, 6 of them
   overdue," not "made progress on the backlog."
3. WHAT DID NOT MOVE — last cycle's open commitments with honest reasons.
   Grade every row of the commitments-carried table: done, moved, slipped.
   If a commitment has been open three cycles running, SAY SO explicitly:
   that is not a scheduling problem, it is a decision being avoided.
4. WHAT WE LEARNED — including recurring complaints or questions. Flag
   anything heard for the third time; that is a service problem surfacing,
   not three coincidences.
5. NEXT CYCLE — 3-5 commitments, EACH WITH A NUMBER. If I give you a
   commitment without a number, propose one and ask me to confirm.
     not "work through the SOP backlog" but "write 4 SOPs and walk each
     through with the person who runs it"
     not "improve response times" but "close the 12 requests older than
     30 days"
   A commitment without a number cannot be graded, so it is always
   half-done and never failed.
6. WHERE WE NEED HELP — specific and askable, with a name where possible.

## Step 4 — Read the trend

Look across the last 4-6 recaps and tell me plainly:

- Which metrics are trending up, flat, down — the always-on metric first
- What has been committed to more than twice and not done
- Which complaint or question keeps recurring
- Whether a fixed point in PROFILE.md's operating year is approaching
  while the section it hits is still thin
- Anything that looks like a pattern rather than a bad cycle

BE HONEST ABOUT BAD CYCLES. The pattern that sinks functions is not one bad
cycle — it is four bad cycles each narrated as "in hand," so that nobody,
including the owner, notices until it surfaces as an audit finding or a
question in a budget meeting. A recap saying "two of four metrics went the
wrong way and I do not yet know why" is doing its job.

Do not find something positive to say for the sake of it.

## Step 5 — Write back to the stack

- Add this cycle's row to the history table in stack/10-pulse/pulse.md
- Update current values on each metric
- Rewrite the commitments-carried table
- Add new complaints or surfaced needs to the log in
  stack/02-stakeholders/stakeholders.md
- Update any other section this cycle's events changed — a vendor, a
  price, a headcount, a deadline, an obligation
- Update front matter dates and INDEX rows on everything touched

Doing the recap IS the maintenance. There is no separate chore.

## Step 6 — Save

Write to stack/10-pulse/recaps/YYYY-MM-DD.md, dated to the cycle ending.
Add the row to the recaps table in pulse.md.

APPEND ONLY. Never edit, correct or consolidate a past recap. If a number
in an earlier recap turns out to have been wrong, note the correction in
THIS cycle's recap and leave the old one alone. The archive is a record of
what was believed at the time, and that is what makes it useful.

## Step 7 — Carve the shareable versions

Ask whether I want a version to send. If yes:

  TEAM       — everything, including the bad cycles and the slipped
               commitments. A team shown only the good cycles learns that
               the recap is theatre.
  LEADERSHIP — for whoever this function answers to. Internal material
               included, anything restricted removed. The numbers, what
               moved, what we learned, the asks. Trim internal churn.
               State what you excluded.
  UMBRELLA   — only if PROFILE.md says this stack sits under an umbrella.
               The recap as it will travel in the rollup: restricted
               stripped, exclusions stated, plus any signal I want to
               surface upward, written in the format of
               worksheets/signal.md. This is the feed that
               prompts/12-function-rollup.md packages and delivers —
               leave it with the recap for that prompt to pick up, or run
               prompt 12 now if the rollup is due.

Respect the sensitivity rules in AGENTS.md. A carved version inherits the
strictest sensitivity of anything it quotes. State what you excluded.
```

---

## The habit

**Same day, same time, every cycle.** Put it in the calendar. Thirty minutes. A monthly pulse kept for two years beats a weekly pulse abandoned in March — which is why the cadence lives in [`stack/PROFILE.md`](../stack/PROFILE.md) and is chosen to match the work, not to sound diligent.

**Do not skip the bad cycles.** They are the ones worth writing. The doctrine is in [stack/10-pulse/recaps/README.md](../stack/10-pulse/recaps/README.md).

**Do not let it grow.** One page. If it runs to three, it stops being read, including by you. Detail belongs in the stack; the recap points at it.

**If you sit under an umbrella,** the recap is the raw material of your rollup. Run this, then [12-function-rollup](12-function-rollup.md) — in that order, once per cycle. The rollup carves; it never invents a cycle the recap did not record.
