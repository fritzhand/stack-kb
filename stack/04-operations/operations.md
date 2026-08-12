---
doc: operations
section: 04-operations
title: Operations — Process, SOPs, Systems, Vendors, Capacity, Calendar
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [03-services]
feeds: [05-resources, 06-money, 10-pulse]
summary: >
  How the work actually gets done: the process map, the SOP register, systems
  and tools with their single points of failure, vendors, the capacity ceiling,
  and the operating calendar. All values [TBD] — not yet prepared.
---

# Operations

> The failure this file prevents has a name in every office: the process that exists only in one person's head. It works perfectly — until that person is on leave, or leaves. Then a routine task becomes an archaeology project, a deadline gets missed that was never missed before, and the org discovers that a function it thought was a system was actually a person. **If a process is written down nowhere, this file is where it gets written down first.**

---

## The process map

For each core service in [03-services](../03-services/services.md), the steps from request to done. No step is too obvious to write down — the obvious ones are where the time hides, and they are the ones that vanish when the person who does them is away.

**Process: `[TBD — name the service this map delivers]`**

| # | Step | Who does it | Where (system / place) | Time | Record produced |
| --- | --- | --- | --- | --- | --- |
| 1 | `[TBD — e.g. receive request]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD — e.g. row in request log]` |
| 2 | `[TBD — e.g. check and approve]` | | | | |
| 3 | `[TBD — e.g. do the work]` | | | | |
| 4 | `[TBD — e.g. confirm to requester]` | | | | |
| 5 | `[TBD — e.g. file the record]` | | | | |

Copy this block per process. The "record produced" column is load-bearing: **the record is the data.** A step that produces a record as a by-product of doing the work is a step that feeds the metrics in [10-pulse](../10-pulse/pulse.md) for free. A step that produces no record is a step nobody can later prove happened — which matters the day [07-compliance](../07-compliance/compliance.md) meets an auditor.

**Total time, request to done:** `[TBD]`
**Steps that only one person knows how to do:** `[TBD — name the step and the person; this is the epigraph's list]`

## SOP register

A written procedure for anything done repeatedly, and for anything only one person currently knows. The register is the index; each SOP uses [`worksheets/sop-entry.md`](../../worksheets/sop-entry.md) — definition, owner, steps with who does each, and the record each step produces.

| # | SOP | Owner | Frequency | Record it produces | Written? | Last reviewed |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `[TBD — e.g. month-end reporting]` | `[TBD]` | `[TBD]` | `[TBD]` | ☐ | `[TBD]` |

Two rules that make SOPs work rather than decorate a folder. First, review them with the people who do the work — an SOP drafted from the top down, or by an AI, is wrong in specific ways only the operator knows: a missing step, the wrong approver, a number that changed last year. Second, the "written? ☐" rows in this table, sorted by how bad the person's absence would be, are the function's real risk register — start there.

## Systems and tools

What runs the function. The single-point-of-failure column asks: if this system died, or the one person who understands it left, does the function stop?

| System | Job it does | Owner / admin | Cost per year | Single point of failure? |
| --- | --- | --- | --- | --- |
| `[TBD — e.g. ticketing system]` | `[TBD]` | `[TBD]` | `[TBD]` → [06-money](../06-money/money.md) | `[TBD — yes: only X knows it / no: documented + second admin]` |

Include the unofficial systems: the personal spreadsheet the whole process depends on, the shared drive folder with one person's naming scheme, the inbox that functions as a queue. They are the likeliest single points of failure precisely because they appear in no inventory and no budget. Systems that are assets in their own right (owned, licensed, holding the function's data) also appear in [05-resources](../05-resources/resources.md).

## Vendors

External parties the operation depends on.

| Vendor | Provides | Contract? | Ends | Cost | If they stop tomorrow |
| --- | --- | --- | --- | --- | --- |
| `[TBD]` | `[TBD]` | ☐ | `[TBD]` | `[TBD]` → [06-money](../06-money/money.md) | `[TBD — the fallback, or "no fallback"]` |

A verbal arrangement is not a contract, and a contract nobody can find is barely one. Any vendor with "no fallback" in the last column is a risk with a name — record it, and record the renewal date before it records itself as an outage. Formal agreements with external partners also register in [08-interfaces](../08-interfaces/interfaces.md).

## Capacity and bottlenecks

| | |
| --- | --- |
| **Current workload** | `[TBD — requests, cases, jobs per week or per cycle; cite the record it comes from]` |
| **Maximum the team can handle at current staffing** | `[TBD — honest, not aspirational]` |
| **Currently running at** | `[TBD — % of maximum, or "unknown — workload not measured"]` |
| **The bottleneck** | `[TBD — the one step, person or system that caps everything]` |
| **What breaks first in peak period** | `[TBD]` |

"Unknown — workload not measured" is an honest and common answer, and it means every capacity conversation the function has is opinion versus opinion. The fix is not a study; it is the "record produced" column above — count what the records already count. Whatever number emerges is a candidate metric for [10-pulse](../10-pulse/pulse.md), and the headcount behind the maximum lives in [01-mandate](../01-mandate/mandate.md).

## The operating calendar

The year, as the function actually lives it. For most functions inside institutions this table is load-bearing: the work is not flat, it comes in waves tied to fixed dates, and capacity planning without the calendar is planning for a year that does not exist.

| When | What happens | Deadline or peak? | Owner | Depends on |
| --- | --- | --- | --- | --- |
| `[TBD — e.g. start of term / fiscal year-end / audit season]` | `[TBD]` | `[TBD — hard deadline / peak load / quiet period]` | `[TBD]` | `[TBD — what must be ready beforehand]` |

Mark the quiet periods too — they are when SOPs get written, systems get fixed and this stack gets updated, and they disappear if nobody claims them. The calendar's fixed points should match the cadence recorded in [PROFILE.md](../PROFILE.md); deadlines that carry regulatory force also belong in [07-compliance](../07-compliance/compliance.md).

**The single worst week of the year:** `[TBD — name it; the whole calendar is planned backwards from it]`
