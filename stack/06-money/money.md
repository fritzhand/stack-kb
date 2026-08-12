---
doc: money
section: 06-money
title: Money — Budget, Costs, Funding, Authority
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [03-services, 04-operations, 05-resources]
feeds: [07-compliance, 10-pulse]
summary: The current budget with allocation against actual, what the function
  costs to run, where the money comes from and when each source renews, who may
  approve what spending, and the financial calendar.
---

# Money

> The failure mode this section prevents: **the function that cannot say what it costs.**
>
> When the budget review comes, that function defends its allocation with adjectives. The function that can put its cost structure, its spending against plan, and its funding renewal dates on one page defends its allocation with arithmetic — and usually keeps it.

---

## Current budget

The approved budget for the current cycle, by line, allocation against actual. The period and the line names come from your finance system — use theirs, not invented ones, so this table reconciles against their reports without translation.

**Budget period:** `[TBD — e.g. FY start and end dates]`
**Approved by / on:** `[TBD — who signed it off, and the date]`
**Where the master budget lives:** `[TBD — system or file, and who maintains it]`

| Line | Allocated | Actual to date | Committed (not yet spent) | Remaining | Notes |
| --- | --- | --- | --- | --- | --- |
| Staff | `[TBD]` | | | | |
| Non-staff operating | `[TBD]` | | | | |
| Equipment and capital | `[TBD]` | | | | |
| Contracted services | `[TBD]` | | | | |
| Everything else | `[TBD]` | | | | |
| **Total** | `[TBD]` | `[TBD]` | | | |

**Actuals as at:** `[TBD — date of the last figures, and their source]`

Rename, add or delete lines to match your actual chart of accounts. The distinction that matters most is the one between *spent* and *committed* — a purchase order raised but not invoiced is money you no longer have, and a "remaining" column that ignores commitments overstates your position every time.

An allocation with no actuals beside it is not a budget, it is a wish. If the actuals column is `[TBD]`, the first job of this file is to find out who holds the real figures and how often you can get them.

## Cost structure

What this function costs to run in a normal period — not the budget line names, the real shape of the cost. This is the number leadership asks for and most functions cannot produce.

| Cost | Amount per period | Basis | Source |
| --- | --- | --- | --- |
| `[TBD — e.g. staff time allocated to this function]` | `[TBD]` | `[TBD — headcount × fraction of time × loaded cost]` | `[TBD]` |

Include the costs that do not appear in your own budget:

- **Allocated staff time.** People who work partly for this function but sit on another budget. A function run on borrowed fractions of five people has a real cost even if its own budget shows almost nothing.
- **Space and systems charged centrally.** If the organization does not recharge them, note them anyway with an estimate labeled as one — the point is an honest total, not a clean one.
- **Your own time**, if you are the owner. A function that only works because its owner is uncosted is not cheaper than it looks; it is more fragile than it looks.

**Total cost to run this function per period:** `[TBD — the honest total, with the estimate parts labeled]`

## Funding sources

Where the money comes from, and — the column that catches people out — when each source ends or renews. A function funded three ways is resilient right up until the renewal dates it never wrote down.

| Source | Type | Amount per period | Conditions attached | Renewal / end date | Owner of the relationship | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. core allocation from the parent org]` | `[TBD — allocation / grant / cost recovery / earned income]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |

The four types, roughly: **allocation** (the parent organization funds you as a line in its budget), **grants** (external money with conditions and end dates), **cost recovery** (other units pay for your services), **earned income** (outsiders pay). Most functions are a mix. Know your mix, because each type fails differently — an allocation is cut, a grant expires, cost recovery evaporates when a big internal customer leaves.

Grant conditions belong in [07-compliance](../07-compliance/compliance.md) as obligations — a funder condition is a compliance duty, not just a funding note. This table names the condition; that register tracks the evidence.

Any renewal date within the next two cycles belongs on the pulse: → [10-pulse](../10-pulse/pulse.md).

## Approval thresholds and spending authority

Who may approve what, up to how much. **This is the table every new team member needs in week one**, and the one that is most often carried in people's heads instead of on paper. When the one person who knows the thresholds is on leave, spending either stops or goes wrong — both are expensive.

| Spend type | Up to | Approved by | Then by | Instrument | Source |
| --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. routine supplies]` | `[TBD — amount]` | `[TBD — role, not person]` | `[TBD — the next level, if any]` | `[TBD — purchase order / card / reimbursement]` | `[TBD — the delegation document this comes from]` |

Write roles, not names — names change and the table rots. And cite the delegation document each row comes from. If no such document exists and the thresholds are custom and habit, say so plainly: that is a finding worth surfacing before an auditor surfaces it, and it belongs in the risk register in [07-compliance](../07-compliance/compliance.md).

**Who may sign contracts on behalf of the function:** `[TBD — and up to what value]`
**What requires approval outside the function entirely:** `[TBD — e.g. anything above a threshold, all hiring, all capital]`

## Financial calendar

The fixed points of the financial year. Missing one of these is never recoverable in the same cycle.

| Event | Date | What we must produce | Owner | Notes |
| --- | --- | --- | --- | --- |
| Budget submission for next period | `[TBD]` | `[TBD]` | `[TBD]` | |
| Mid-period review / reforecast | `[TBD]` | | | |
| Year-end close | `[TBD]` | | | |
| Audit | `[TBD]` | | | Detail in [07-compliance](../07-compliance/compliance.md) |
| Grant reporting deadlines | `[TBD — one row per grant if you hold any]` | | | |

These dates also belong in the operating calendar in [04-operations](../04-operations/operations.md) — the financial calendar is a subset of the operating one, and the two must agree. Budget submission season is a peak period whether or not it feels like one.

## Sanity checks

Before this file is shown to anyone, check it against its neighbors:

- Does the staff cost here match the roster and allocated time implied by [04-operations](../04-operations/operations.md)? A budget that funds four people for a function whose process map needs six is a finding, not a formatting issue.
- Does every service in the [03-services](../03-services/services.md) catalog have its cost visible somewhere in this file? A service with no cost attached is a service nobody can decide to keep or cut.
- Does equipment spend here reconcile with the asset register in [05-resources](../05-resources/resources.md)?
- Do the totals here match what the central finance system says? If they do not, that is a `[CONFLICT]` — record both figures with both sources and resolve it with finance, do not quietly pick one.

## Salaries and personal compensation

Individual salaries, pay grades tied to named people, and anything else that identifies what a specific person earns are **restricted by default**, whatever this file's overall sensitivity says. Keep them out of this file. If the function needs them recorded, put them in a separate file marked `sensitivity: restricted`, note here that it exists and who may see it, and never let its contents enter a rollup, a recap, or any carved output. Aggregate staff cost — the total, or cost by role band — is the internal-grade number and is what belongs in the cost structure above.

**Where restricted compensation detail lives, if anywhere:** `[TBD — file or system, and who has access]`
