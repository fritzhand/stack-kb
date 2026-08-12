---
doc: signals
title: Signals — the register
subject: "[TBD — the org]"
audience: umbrella-team
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
summary: >
  The append-only register of signals — single sourced observations that
  leadership could act on. Nothing reaches a brief at status new; a human
  reviews every entry first. Still pristine — no signals recorded.
---

# Signals

A signal is **one observation that leadership could act on**, written in one row with its evidence attached. It is the smallest unit of institutional intelligence this layer produces: not a report, not a dashboard, one thing that is true across the record and would otherwise stay unnoticed because no single function can see it.

Four types, and every signal is exactly one of them:

- **match** — two functions hold pieces that fit: a capability in one, a need in another, and neither knows about the other.
- **gap** — something the organization needs that no function currently provides, owns or records.
- **opportunity** — an opening evidenced in the record — a deadline, a funding window, an underused asset — that no plan yet claims.
- **alert** — something heading toward a date, a limit or a failure while the relevant section sits at level 1 or 2.

**The citation rule: no citation, no entry.** The evidence column carries `(src: ...)` citations to records, rollups or minutes. An observation nobody can trace is an opinion, and opinions carry `[ASSESSMENT — name, date]` in a record, not a row in this register. `restricted` material never appears here, cited or otherwise.

**The human-review rule: nothing reaches a brief at `status: new`.** Signals arrive three ways — a function surfaces one inside its rollup, the monthly scan ([`prompts/13-umbrella-scan.md`](../prompts/13-umbrella-scan.md)) drafts candidates, or a person adds one directly. However it arrives, it enters at `new`, and a named human moves it to `reviewed` before [`prompts/14-leadership-brief.md`](../prompts/14-leadership-brief.md) may pick it up.

**The progression doctrine: human-curated first, rules later, never auto-published.** Start by writing signals by hand from what you actually notice. Once the same kind of signal has been written by hand several times, a rule for spotting it is worth automating. What never changes is the last step: no signal reaches leadership without a person having read it and put their name on it.

The full format — including the two-or-three-sentence "why it matters" — is [`worksheets/signal.md`](../worksheets/signal.md). This register holds one row per signal; when a signal needs more than a line of context, write the worksheet and cite it from the evidence column.

---

## The register

IDs run `SIG-YYYY-NNN`, numbered in order of entry within the year. Status is `new`, `reviewed`, `actioned` or `dismissed`; outcome is filled when the signal closes.

| ID | Date | Type | Title | Functions | Evidence | Proposed action | Owner | Status | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `[TBD — SIG-YYYY-NNN]` | `[TBD]` | `[TBD — match, gap, opportunity or alert]` | `[TBD — one line]` | `[TBD — slugs]` | `[TBD — (src: ...)]` | `[TBD]` | `[TBD — one named person]` | new | |

## Append-only

Rows are never deleted and never rewritten. A signal that turns out to be wrong is moved to `dismissed` with its outcome filled in — *"dismissed 2026-09: the two registers described different equipment"* — and it stays in the table.

The dismissed rows are worth as much as the actioned ones. They are the record of what the organization considered and why it was set aside, and they are what stops the same false signal being rediscovered, re-argued and re-dismissed every quarter.
