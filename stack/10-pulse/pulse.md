---
doc: pulse
section: 10-pulse
title: Pulse — The Metrics That Matter
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [01-mandate, 03-services, 06-money]
feeds: []
summary: The three to six metrics this function turns on, how each is defined and
  where it comes from, the running history, the commitments carried between
  cycles, and the archive of recaps.
---

# Pulse

> The heartbeat of the stack. Three to six metrics, defined once, measured every cycle, forever.
>
> The recap ritual is [prompts/04-cycle-recap.md](../../prompts/04-cycle-recap.md), run at the cadence set in [PROFILE.md](../PROFILE.md). This file holds the definitions and the running history that the recap reads from and writes back to.

---

## The rules

**Three to six. Not fifteen.** Nobody reads fifteen numbers every cycle and forms a view. If you want to add a metric, remove one.

**The record is the data.** Each metric must fall out of records the function already keeps — the ticket queue, the finance system, the case log, the booking sheet. **If a metric needs a special effort to gather every cycle, it is the wrong metric.** You will stop gathering it by the fourth cycle, and then you will stop doing the recap. If the metric you want has no record behind it, the fix is upstream: create the record in [04-operations](../04-operations/operations.md), then measure it.

**Define it once, precisely.** "Requests handled" means what, exactly — received, resolved, or closed-including-abandoned? Ambiguity here means your trend line is measuring your mood.

**The always-on metric leads.** Metric #1 is always the one named in [PROFILE.md](../PROFILE.md) — the number this function must never lose sight of, whatever else is happening. For a startup that number is runway; for your function it is whatever plays the same role: the number that determines which of your other problems is actually the problem. It appears first in every recap, without exception, forever.

**Cadence comes from the profile.** Weekly, fortnightly or monthly, per [PROFILE.md](../PROFILE.md). Pick the cycle the function actually operates on, then never miss one. A monthly pulse kept for two years beats a weekly pulse abandoned in March.

---

## The metrics

### 1. `[TBD — the always-on metric, named in PROFILE.md]`

| | |
| --- | --- |
| **Definition** | `[TBD — precise enough that two people would compute the same number]` |
| **Source** | `[TBD — which record, which system, who pulls it]` |
| **Cadence** | `[TBD — per PROFILE.md]` |
| **Current** | `[TBD]` |
| **Target and date** | `[TBD]` |
| **Why this one** | `[TBD — why this is the number the function must never lose sight of]` |

### 2. `[TBD — metric name]`

| | |
| --- | --- |
| **Definition** | `[TBD]` |
| **Source** | `[TBD]` |
| **Current** | `[TBD]` |
| **Target and date** | `[TBD]` |

### 3. `[TBD]`

| | |
| --- | --- |
| **Definition** | |
| **Source** | |
| **Current** | |
| **Target and date** | |

### Choosing the set

If you do not know where to begin, triangulate from three files: the mandate in [01-mandate](../01-mandate/mandate.md) says what the function exists to do — at least one metric should measure that directly, or the pulse is measuring activity instead of purpose. The catalog in [03-services](../03-services/services.md) says what gets delivered — volume, timeliness or quality of the main service is usually metric #2. And [06-money](../06-money/money.md) supplies the financial vital sign — budget consumed against period elapsed, cost recovery achieved, or the nearest funding renewal, whichever can go wrong fastest.

Generic starting shapes, by what kind of work the function does:

| Kind of function | Reasonable starting three |
| --- | --- |
| Request-serving (service desk, registry, approvals) | Requests resolved · Time to resolution · Backlog size |
| Asset-keeping (facilities, equipment, collections) | Utilization · Downtime or faults open · Maintenance on schedule |
| Money-handling (finance, procurement) | Processing time · Error or exception rate · Budget consumed vs period elapsed |
| Output-producing (comms, reporting, a lab) | Outputs delivered on schedule · Quality or rework rate · Pipeline in progress |
| Compliance-heavy (any function under audit) | Obligations met on time · Findings open · Oldest open finding, in cycles |

Take three, sharpen the definitions until they are yours, and start. A mediocre metric measured honestly for a year beats a perfect metric still under discussion.

---

## History

Updated by the cycle recap. One row per cycle, never edited retrospectively.

| Cycle ending | `[M1 — always-on]` | `[M2]` | `[M3]` | Note |
| --- | --- | --- | --- | --- |
| `[TBD]` | | | | |

## Quality signals

Not headline metrics, but checked monthly whatever the recap cadence. A function can keep its throughput numbers up while its quality collapses, and this is where you would see it first.

| | Current | Last month |
| --- | --- | --- |
| Would stakeholders recommend the function (survey or equivalent) | `[TBD]` | |
| Complaints received | `[TBD]` | |
| Rework / error / correction rate | `[TBD]` | |
| Delivery against stated service levels | `[TBD]` | |
| Staff turnover or absence, if the team is large enough to trend | `[TBD]` | |

**Where stakeholder feedback is recorded:** `[TBD — → 02-stakeholders holds the register; this row names the running log]`

## Commitments carried

The open items from the last recap. Each recap reads this table, grades every row — done, moved, or slipped — and rewrites it. A commitment enters with a number and a date or it does not enter at all.

| Commitment | Committed on | Target | Cycles carried | Status |
| --- | --- | --- | --- | --- |
| `[TBD]` | | | | |

**Anything carried for three consecutive cycles is not a scheduling problem.** It is a decision the function is avoiding — the work is not actually wanted, not actually possible, or not actually this function's to do. Say so in the recap and either recommit with a real plan or strike it deliberately. Carrying it a fourth time just teaches the table to lie.

## Recaps

Archive: [recaps/](recaps/) — one file per cycle, append-only. Never edited, corrected or consolidated after the fact. The doctrine is in [recaps/README.md](recaps/README.md).

| Cycle ending | File | Headline |
| --- | --- | --- |
| `[TBD]` | | |
