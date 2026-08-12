---
doc: umbrella-index
title: Umbrella Index — the router
subject: "[TBD — the org]"
audience: umbrella-team
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
mode: "[TBD — shared-repo | federated]"
summary: >
  One row per function with owner, freshness, weakest section and next
  milestone, plus the maturity matrix, the attention list and the health
  check on the umbrella's own record. Still pristine — no functions yet.
---

# Umbrella index

> **This is the router.** An AI working across the umbrella reads this file first, decides which functions a task needs, and opens only those records. It is the same mechanism as [`stack/INDEX.md`](../stack/INDEX.md), one level up.
>
> **Maintenance rule:** edit a `record.md` → update its `summary:` → update its row here. Same pass, every time.

**Organization:** `[TBD — org name]`
**Index owner:** `[TBD — one named person]`
**Last umbrella scan:** `[TBD — YYYY-MM-DD]`

The umbrella's mode — shared-repo or federated — is recorded in this file's front matter by [`prompts/10-set-up-the-umbrella.md`](../prompts/10-set-up-the-umbrella.md). The mode changes where function stacks live, never the carving rules.

---

## Functions

| Function | Owner | Updated | Weakest section | Next milestone | Summary |
| --- | --- | --- | --- | --- | --- |
| [`[TBD — slug]`](_function-template/record.md) | `[TBD]` | — | `[TBD]` | `[TBD]` | One line, written for routing: what the function does, what it is focused on now, and what is in the way. |

Copy that row per function, pointing at its `<function-slug>/record.md`. Keep the summary to one line — the moment it runs to three, this file stops being a router and becomes another document nobody reads.

**Owner** is the one named person on the umbrella team who owns the relationship, from the record's front matter — not the function's own owner, who is named in the record itself. **Weakest section** is the lowest score in [rubric.md](rubric.md), and it is what routes the function to help.

## Maturity matrix

The same numbers, arranged the other way. This is the view that tells you what to teach rather than who to help.

| Section | `[TBD — slug]` | `[TBD — slug]` | `[TBD — slug]` | Median |
| --- | --- | --- | --- | --- |
| 01 mandate | | | | |
| 02 stakeholders | | | | |
| 03 services | | | | |
| 04 operations | | | | |
| 05 resources | | | | |
| 06 money | | | | |
| 07 compliance | | | | |
| 08 interfaces | | | | |
| 09 portfolio | | | | |
| 10 pulse | | | | |

Replace the column heads with your function slugs, one column per function. Read down a column to see one function. Read across a row to see the org. A row where most functions sit at 1 or 2 is next month's workshop, and it is the only org-level signal you get for free — see [themes.md](themes.md). Levels come from each function's `record.md`, re-scored quarterly; the scan that fills this matrix ([`prompts/13-umbrella-scan.md`](../prompts/13-umbrella-scan.md)) copies recorded levels and never re-scores.

## Attention

Not a ranking. A list of which functions need something this month and what it is.

| Function | What is happening | What it needs | Who | By |
| --- | --- | --- | --- | --- |
| `[TBD]` | | | | |

Three things belong here and nothing else: a function that has gone quiet, a function that is about to hit something it is not prepared for — an audit, a budget close, a peak season, a leadership review — and a function that has been given contradictory guidance. Anything else is either a routing question for [rubric.md](rubric.md) or noise.

## Health of the record itself

The honest check on this folder, run at each umbrella scan with [`prompts/13-umbrella-scan.md`](../prompts/13-umbrella-scan.md).

| | Count |
| --- | --- |
| Functions with a record | 0 |
| Records not updated in 30+ days | — |
| Functions with no rollup received in 60+ days | — |
| Records with no named owner | — |
| Functions that have sent nothing at all | — |

A record nobody has touched in a quarter is not a record of a function. It is a record of a function as it was in March, and treating it as current is exactly the failure this whole method exists to prevent.
