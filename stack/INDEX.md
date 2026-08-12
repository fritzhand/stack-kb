---
doc: index
section: root
title: Stack Index — the router
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [all]
feeds: []
summary: >
  One row per file with owner, freshness, status, sensitivity and a routing
  summary, plus the health check on the stack itself and reading orders for
  common tasks. Still pristine — no section has content yet.
---

# Stack index

> **This is the router.** An AI working in this stack reads this file first, decides which sections a task needs, and opens only those. Reading everything on every question is the cost this file exists to avoid.
>
> **Maintenance rule:** edit a file → update its `updated:`, `status:` and `summary:` front matter → update its row here. Same pass, every time. A stale index routes confidently to the wrong place, which is worse than no index at all.

**Function:** `[TBD — from PROFILE.md]`
**Stack owner:** `[TBD — one named person]`
**Last full review:** `[TBD — YYYY-MM-DD]`

---

## Start here

| File | Owner | Updated | Status | Sensitivity | What it is |
| --- | --- | --- | --- | --- | --- |
| [PROFILE.md](PROFILE.md) | TBD | — | tbd | internal | **The configuration.** What this function is, its shape, cadence, always-on metric, section map and critical-gap lists. Prompts read it before anything else. |
| [CONTEXT.md](CONTEXT.md) | TBD | — | tbd | internal | **The one-pager.** Everything the AI needs to not sound generic about this function. Read this on almost every task. |

## Sections

| # | Section | Owner | Updated | Status | Sensitivity | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | [mandate](01-mandate/mandate.md) | TBD | — | tbd | internal | Why the function exists: charter and scope in the owner's words, position in the org, leadership and team roster, history. |
| 02 | [stakeholders](02-stakeholders/stakeholders.md) | TBD | — | tbd | internal | Who the function serves: the stakeholder register, what each needs and the evidence for it, expectations and service levels, feedback and complaints. |
| 03 | [services](03-services/services.md) | TBD | — | tbd | internal | What the function delivers: the catalog of services and programs, the state of each, quality standards, the roadmap, what it explicitly does not do. |
| 04 | [operations](04-operations/operations.md) | TBD | — | tbd | internal | How the work gets done: process map, SOP register, systems and vendors, capacity and bottlenecks, the operating calendar. |
| 05 | [resources](05-resources/resources.md) | TBD | — | tbd | internal | What the function holds: facilities and space, equipment, systems as assets, data and records held, who may use what. |
| 06 | [money](06-money/money.md) | TBD | — | tbd | internal | Budget and costs: the current budget, cost structure, funding sources, approval thresholds and spending authority, the financial calendar. |
| 07 | [compliance](07-compliance/compliance.md) | TBD | — | tbd | internal | Obligations: the regulatory and policy obligations register, audit calendar and findings, risk register, records-retention duties. |
| 08 | [interfaces](08-interfaces/interfaces.md) | TBD | — | tbd | internal | Dependencies: what this function needs from other functions, what it provides to them, external partners and agreements. The umbrella reads this section to map the org. |
| 09 | [portfolio](09-portfolio/portfolio.md) | TBD | — | tbd | internal | Track record: projects and initiatives past and current, outputs and reports produced, wins, failures and lessons. |
| 10 | [pulse](10-pulse/pulse.md) | TBD | — | tbd | internal | The three to six metrics that matter — the always-on metric first — commitments carried, and the archive of cycle recaps. |

## Recaps

| Latest | Archive |
| --- | --- |
| `[TBD]` | [10-pulse/recaps/](10-pulse/recaps/) |

---

## Status of the base

Fill this in after each gap scan ([`prompts/03-gap-scan.md`](../prompts/03-gap-scan.md)). It is the honest health check on the stack itself — and the block a rollup carries upward when this stack sits under an umbrella.

| | Count |
| --- | --- |
| Sections at `source-of-truth` | 0 / 10 |
| Sections at `needs-verification` | 0 / 10 |
| Sections still `tbd` | 10 / 10 |
| Files past staleness-days (see [PROFILE.md](PROFILE.md), default 90) | — |
| Open `[CONFLICT]` markers | — |

**Biggest open gaps, in priority order:**

1. `[TBD]`
2. `[TBD]`
3. `[TBD]`

---

## Reading order for common tasks

Rather than opening everything, route:

| Task | Read |
| --- | --- |
| Leadership briefing | PROFILE · CONTEXT · 09 · 10 · latest recap |
| Budget request or defense | PROFILE · CONTEXT · 03 · 04 · 06 |
| Audit preparation | PROFILE · CONTEXT · 06 · 07 · 05 |
| New team member onboarding | PROFILE · CONTEXT · 01 · 03 · 04 |
| Cycle recap | PROFILE · CONTEXT · 10 · last recap |
| Umbrella rollup | PROFILE · CONTEXT · this file's status block · 10 · latest recap |
| Stakeholder or service question | CONTEXT · 02 · 03 |
| Process or SOP work | CONTEXT · 04 · 07 |
| Cross-function dependency question | CONTEXT · 08 · 04 |
