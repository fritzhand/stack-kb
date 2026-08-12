---
doc: profile
section: root
title: Stack Profile — the configuration of this stack
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: []
feeds: [all]
summary: >
  The configuration of this stack — what the function is, its shape, its
  cadence, the always-on metric, the section map, the critical-gap
  checklists, vocabulary and sensitivity defaults. Still the pristine
  template; prompt 00 has not run yet.
---

# Stack Profile

> **This file is what turns a generic template into YOUR stack.** It is written once, by [prompts/00-prepare-the-stack.md](../prompts/00-prepare-the-stack.md), in a short conversation with the function owner — before a single document has been gathered. Every prompt in this repo reads it before anything else: the section map tells them what each spine section means for this function, the cadence tells them when a file counts as stale, and the critical-gap checklists tell them which holes actually hurt. Until this file is filled, the stack is a shell wearing the right labels. To write it by hand instead of running the prompt, see [docs/profiles.md](../docs/profiles.md).

---

## What this stack is

| | |
| --- | --- |
| **Function** | `[TBD — the function's name, as the organization actually says it]` |
| **Organization** | `[TBD]` |
| **Mandate in one sentence** | `[TBD — the owner's words, not better ones. If the owner says "we keep the buildings running," write that, not "we deliver estate excellence."]` |
| **Function owner** | `[TBD — one named person]` |

The function owner is the person who promotes facts to `[SOURCE OF TRUTH]`. Nobody else does — not the AI, not the umbrella team, not a helpful colleague. One name, never a team: a stack owned by "the office" is owned by nobody, and it will be confidently wrong within a quarter.

## Shape

**This stack's shape:** `[TBD — one of the four below]`

| Shape | Means |
| --- | --- |
| `single-function` | One function's stack, standing alone. Also the right answer for a whole small org — the org IS the function. |
| `whole-org` | A small organization using one stack for everything, sections read org-wide. |
| `part-of-umbrella (shared-repo)` | This function lives inside a shared repo alongside sibling functions; the umbrella team can physically read it. Carving rules still apply to every umbrella artifact. |
| `part-of-umbrella (federated)` | This repo is the function's sovereign master. The umbrella never reads it directly; it receives carved rollups through an exchange folder. |

If under an umbrella:

| | |
| --- | --- |
| **Function slug** | `[TBD — the slug the umbrella's INDEX uses for this function]` |
| **Where rollups go** | `[TBD — shared-repo: in place, the umbrella reads them; federated: the exchange path, e.g. exchange/<slug>/from-function/]` |

See [docs/shapes.md](../docs/shapes.md) for how to choose, and [docs/umbrella.md](../docs/umbrella.md) for what the umbrella may and may not do with what it receives.

## Cadence

| | |
| --- | --- |
| **Recap cycle** | `[TBD — weekly / fortnightly / monthly. Default weekly. Pick the rhythm the work actually has, not the one that sounds diligent.]` |
| **Staleness-days** | `90` — a file whose `updated:` is older than this is suspect regardless of its status tag. Default 90; a function on an annual cycle (an audit office, a graduation office) may set 180. |
| **Fixed points of the operating year** | The dates the function cannot move and must never be surprised by. |

| Fixed point | When | Sections it hits |
| --- | --- | --- |
| `[TBD — e.g. budget submission deadline]` | `[TBD — date or month, from the finance calendar]` | `[TBD — e.g. 06-money]` |

Fill the fixed points honestly: budget close, audit window, peak season, statutory filing dates, the annual report. The gap-scan and recap prompts use these to warn you *before* a fixed point arrives with a section still at `tbd`.

## The always-on metric

**The metric:** `[TBD — named here, defined and tracked in 10-pulse]`

The one number this function must never lose sight of — the equivalent of a startup's runway. For a facilities office of a mid-size college it might be open work orders past their due date; for a finance office, days to close; for a grants office, submissions in the pipeline. It appears in every recap whether or not anything else does. If the owner cannot name it yet, leave the `[TBD]` — prompt 00 will push on this, and [10-pulse](10-pulse/pulse.md) holds the definition once it exists.

## Section map

The heart of the profile. The spine is fixed — same ten sections in every function's stack, which is what makes cross-function comparison and rollup possible. What varies is what each section *means* here. This table is how a generic spine becomes this function's spine.

| Section | What it means for THIS function | What lives there first |
| --- | --- | --- |
| [01-mandate](01-mandate/mandate.md) | `[TBD]` | `[TBD]` |
| [02-stakeholders](02-stakeholders/stakeholders.md) | `[TBD]` | `[TBD]` |
| [03-services](03-services/services.md) | `[TBD]` | `[TBD]` |
| [04-operations](04-operations/operations.md) | `[TBD]` | `[TBD]` |
| [05-resources](05-resources/resources.md) | `[TBD]` | `[TBD]` |
| [06-money](06-money/money.md) | `[TBD]` | `[TBD]` |
| [07-compliance](07-compliance/compliance.md) | `[TBD]` | `[TBD]` |
| [08-interfaces](08-interfaces/interfaces.md) | `[TBD]` | `[TBD]` |
| [09-portfolio](09-portfolio/portfolio.md) | `[TBD]` | `[TBD]` |
| [10-pulse](10-pulse/pulse.md) | `[TBD]` | `[TBD]` |

A section that genuinely has nothing here is still mapped — write what it *would* hold and why it is empty. Never delete or renumber a section; an empty section is information.

## Critical-gap checklists

Three lists the gap scan ([prompts/03-gap-scan.md](../prompts/03-gap-scan.md)) reads to rank holes by damage rather than by count. Ten missing nice-to-haves matter less than one missing item from the first list.

**CANNOT OPERATE WITHOUT** — the day-to-day stops, or runs blind, without these.

- ☐ `[TBD — e.g. for a facilities office: the current maintenance contract register, from 04-operations]`

**CANNOT ANSWER TO OVERSIGHT WITHOUT** — the question a board, auditor, or funder will ask that currently has no sourced answer.

- ☐ `[TBD — e.g. budget vs actuals for the current year, from 06-money]`

**WILL HURT LATER** — survivable this quarter, expensive in a year.

- ☐ `[TBD — e.g. SOPs that exist only in one person's head, from 04-operations]`

## Vocabulary

Terms this function uses, and terms it avoids. This seeds the "Words we use" ledger in [CONTEXT.md](CONTEXT.md) — the AI writes in the function's language, not a better one.

| We say | Not |
| --- | --- |
| `[TBD]` | `[TBD]` |

## Sensitivity defaults

Anything this function treats as `restricted` by default, beyond the repo-wide rules in [docs/safety.md](../docs/safety.md). Typical candidates: anything about a named individual, salary and personnel detail in [06-money](06-money/money.md), audit findings under privilege in [07-compliance](07-compliance/compliance.md), unsigned agreements in [08-interfaces](08-interfaces/interfaces.md).

- `[TBD — what is restricted by default here, and why]`

Sensitivity is set per file in front matter; this list is the default the prompts apply when a file's subject matter matches. `restricted` never enters a rollup, a brief, or any shared output — in any shape, under any umbrella mode.
