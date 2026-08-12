---
doc: context
section: root
title: Function Context — the one-pager
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [01-mandate, 02-stakeholders, 03-services, 06-money, 10-pulse]
feeds: [all]
summary: >
  One-page description of the function — what it is, its mandate, who it
  serves, the headline numbers, and current priorities. Read on almost
  every task. Still pristine.
---

# Function Context

> **This is the most important file in the stack.** It is read on almost every task, and it is the difference between an AI that knows your function and one that produces generic output with your letterhead on it.
>
> **Keep it to one page.** If it grows past that, the detail belongs in a section and this file should point at it.
>
> **This is the first thing you correct after bootstrapping, and the first thing you promote to `source-of-truth`.** Everything downstream inherits its errors.

---

## In one sentence

`[TBD]`

> The test: could a colleague from another department repeat this back correctly after hearing it once? Name what you do, for whom, and by what means. No adjectives.
>
> Good: *"We run the college's teaching and lab buildings — maintenance, room bookings, safety inspections and the trades team — for 4,000 students and 300 staff."*
> Bad: *"We enable world-class learning environments through operational excellence."*

## The mandate

`[TBD]`

One paragraph, in the owner's words: why the function exists, what is in scope, what is explicitly out, who it reports to and who governs it. The formal charter and its history live in [01-mandate](01-mandate/mandate.md); this is the version you would say out loud.

## Who we serve

`[TBD]`

The primary stakeholders, described as people in situations — "a department admin trying to book a lab at short notice," not "internal clients." Name the two or three that matter most and what each one needs from you. The full register is in [02-stakeholders](02-stakeholders/stakeholders.md).

## The headline numbers

| | |
| --- | --- |
| **Team** | `[TBD — headcount, split full-time / part-time / contract]` |
| **Annual budget** | `[TBD — current year, approved figure, and its source]` |
| **Services running** | `[TBD — count, from 03-services]` |
| **People served** | `[TBD — who, and roughly how many]` |
| **Always-on metric** | `[TBD — the metric named in PROFILE.md, and its current value]` |
| **Last audit or review** | `[TBD — when, by whom, outcome]` |

Every number here needs a source. If you cannot source it, mark it `[TBD]` — a wrong number in `CONTEXT.md` propagates into every briefing, budget paper and rollup the AI writes for you.

## Current priorities

What the function is actually trying to move, this cycle and this year. Not the mission — the work.

1. `[TBD]` — by `[TBD — date]`
2. `[TBD]` — by `[TBD — date]`
3. `[TBD]` — by `[TBD — date]`

> Good: *"Get every service-level agreement out of email threads and into 03-services by end of term."*
> Bad: *"Continuous improvement."*

---

## Facts an AI keeps getting wrong about us

Add to this list every time you have to correct the same misunderstanding twice. It is cheaper than re-explaining.

- `[TBD]`

## Words we use, and words we don't

| We say | Not |
| --- | --- |
| `[TBD]` | `[TBD]` |

The AI should write in your language, not a better one. If your organization says "estates" and never "facilities," or "learners" and never "customers," say so here. Seed this from the Vocabulary block in [PROFILE.md](PROFILE.md).
