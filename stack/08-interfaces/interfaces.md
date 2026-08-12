---
doc: interfaces
section: 08-interfaces
title: Interfaces — Dependencies, Provisions, Partners
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [01-mandate, 04-operations]
feeds: [10-pulse]
summary: What this function needs from other functions and what breaks when it is
  late, what this function provides to others and the record that proves
  delivery, and the external partners and agreements it depends on.
---

# Interfaces

> The failure mode this section prevents: **the dependency discovered at the deadline.**
>
> No function fails alone. It fails because the data arrived late, the approval sat in someone's queue, the other office assumed you were handling it. Every one of those failures was a dependency that existed for years and was written down nowhere — visible only at the moment it broke.

---

This is the cross-function section. Dependencies between functions live **here, as register rows** — never in front matter, whose `reads:`/`feeds:` fields are for this stack's own sections only. If this stack sits under an umbrella, the umbrella reads this file (via your rollup) to build the organization's dependency map; the quality of that map is exactly the quality of these registers.

## The handshake rule

Every row in these registers describes a relationship with two ends, and **the other end has a stack too**. A row in your depends-on register should appear, mirrored, in the counterpart function's provides-to register — same deliverable, same cadence, same expectations. When the two registers disagree — you believe finance owes you monthly figures by the 5th, finance's stack says quarterly on request — that is not a formatting problem. It is two functions operating on different understandings of the same commitment, and it will surface eventually as a missed deadline and an argument about whose fault it was.

Mark such a mismatch `[CONFLICT]`, cite both registers, and surface it upward — to the umbrella if there is one, to whoever manages both functions if not. Finding these mismatches on paper, before they find you in operation, is most of what this section is for. If the counterpart has no stack, a short email confirming the expectation, saved and cited, does the same job.

## Depends-on register

What this function needs from others to do its own work. The last column is the one that earns the table its place: **what actually breaks when this arrives late.**

| What we need | From which function | In what form | By when / cadence | Contact (role) | What breaks when it is late | Confirmed by other side? |
| --- | --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. approved staffing figures]` | `[TBD]` | `[TBD — report / data feed / approval / physical delivery]` | `[TBD]` | `[TBD — role, not name]` | `[TBD — the specific downstream failure, with its own deadline]` | `[TBD — yes, with citation / no]` |

How to fill this the first time: walk the process map in [04-operations](../04-operations/operations.md) and mark every step where the input comes from outside the function. Each mark is a row. Then check the mandate in [01-mandate](../01-mandate/mandate.md) — the things the function is accountable for but does not fully control are usually dependencies wearing a different name.

Be concrete in the "what breaks" column. "Delays our work" is not an answer; "the statutory return in [07-compliance](../07-compliance/compliance.md) misses its filing date" is. A dependency whose failure consequence you cannot name is either not a real dependency or not yet understood.

A dependency that is late for a second consecutive cycle belongs on the pulse (→ [10-pulse](../10-pulse/pulse.md)) — by then it is a pattern, not an incident.

## Provides-to register

What this function delivers to others. The load-bearing column here is **the record that proves delivery** — when the counterpart says they never received it, "we sent it" is an assertion and a dated log entry is a fact.

| What we provide | To which function | Cadence | Form | The record that proves delivery | Agreed where? |
| --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. monthly usage report]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD — the log, sent-folder, ticket, or register entry]` | `[TBD — SLA, email, minutes, or "assumed — never agreed"]` |

If the honest entry in "agreed where?" is *assumed — never agreed*, write exactly that. An unagreed provision is one the counterpart can escalate about and you cannot defend, and it is also work you could be doing for no one who wants it. Both are worth discovering.

This register is also the honest measure of the function's load. If [03-services](../03-services/services.md) is the catalog of what you deliver to stakeholders, this is the catalog of what you deliver to peers — and functions routinely undercount the second one, then wonder where the capacity in [04-operations](../04-operations/operations.md) went.

## External partners and agreements

The relationships that cross the organization's boundary: vendors with contracts, partner institutions, service providers, membership bodies. (Operational vendor detail — systems, support arrangements — lives in [04-operations](../04-operations/operations.md); this register tracks the *agreements* and their lifecycles.)

| Partner | What for | Agreement | Status | Expiry / renewal | Owner | Where the agreement lives |
| --- | --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. the records-storage vendor]` | `[TBD]` | `[TBD — contract / MoU / informal]` | `[TBD — active / expiring / lapsed / draft]` | `[TBD]` | `[TBD]` | `[TBD — file location]` |

Three states worth flagging the moment you see them: an agreement that has **lapsed** while the work continues (you are operating on goodwill, and goodwill has no termination clause); an **informal** arrangement that a critical dependency runs through; and an expiry date inside the next two cycles with no renewal started. Any of the three belongs on the pulse.

## Sanity checks

- Does every external input in the [04-operations](../04-operations/operations.md) process map have a row in the depends-on register?
- Does every internal customer implied by [03-services](../03-services/services.md) or known from [02-stakeholders](../02-stakeholders/stakeholders.md) appear in the provides-to register?
- Has each depends-on row been confirmed by its counterpart — and is every unconfirmed row honestly marked so?
- Do any two rows describe the same relationship differently? Fix that here before someone else finds it.
