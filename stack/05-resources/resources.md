---
doc: resources
section: 05-resources
title: Resources — Space, Equipment, Systems, Data and Records
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [04-operations]
feeds: [06-money, 07-compliance]
summary: >
  What the function holds: facilities and space, equipment with condition and
  utilization, systems held as assets, and the data and records the function
  keeps — with who may access what and what must be retained. All values [TBD]
  — not yet prepared.
---

# Resources

> An asset register with no utilization column is a list of purchases, not resources. Every function holds things — rooms, equipment, systems, data — and almost none of them measure how much those things are actually used. The utilization nobody measures is where budget goes to disappear: the instrument bought for a project that ended, the room "always booked" that sits empty half the week, the license renewed annually for software two people open. **For every asset in this file, the second question after "what is it?" is "how much is it used, and how do we know?"**

---

## Facilities and space

What the function occupies or controls, one row per space.

| Space | Location | Used for | Capacity | Utilization (measured how?) | Who books / controls access |
| --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. workshop, room 104]` | `[TBD]` | `[TBD]` | `[TBD — seats / benches / sqm]` | `[TBD — % and source, or "not measured"]` | `[TBD]` |

"Not measured" is a legitimate entry — and if it fills the column, that is the file's top finding. Space is usually a function's largest cost after people, and the utilization number is what turns "we need more space" from an opinion into an argument. If any measurement exists — a booking log, a swipe count, even a week of headcounts — cite it (src: file, date). Space costs feed [06-money](../06-money/money.md).

**Space we control but do not use:** `[TBD — the honest row nobody volunteers; it is also the answer when another function needs room]`

## Equipment

Anything the function owns or is responsible for that would need replacing if it broke.

| Item | Condition | Utilization known? | Booked / accessed how | Maintenance owner | Replacement cost |
| --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. large-format printer]` | `[TBD — working / degraded / down]` | `[TBD — yes: usage log / no]` | `[TBD — booking sheet, walk-up, one keyholder]` | `[TBD]` | `[TBD]` → [06-money](../06-money/money.md) |

The "booked how" column is diagnostic. Equipment accessed through one keyholder is equipment with a single point of failure ([04-operations](../04-operations/operations.md) has the register for those), and equipment with no booking record is equipment whose utilization can never be known — the two failure modes travel together. A shared booking sheet, however crude, fixes both at once: it opens access and it produces the usage record for free.

| | |
| --- | --- |
| **Items down or degraded right now** | `[TBD]` |
| **Items unused for over a year** | `[TBD — candidates for transfer or disposal, not storage]` |
| **Maintenance budget exists?** | `[TBD]` → [06-money](../06-money/money.md) |

## Systems as assets

Systems from the tools table in [04-operations](../04-operations/operations.md) that the function owns, licenses or is accountable for — as holdings, not workflows: what they cost to keep, what they hold, and what losing them would mean.

| System | What it holds | License / ownership | Annual cost | If it disappeared tomorrow |
| --- | --- | --- | --- | --- |
| `[TBD — e.g. records database]` | `[TBD]` | `[TBD — owned / licensed until date / free tier]` | `[TBD]` → [06-money](../06-money/money.md) | `[TBD — restorable from backup / years of records gone]` |

A system holding years of records on a free tier or a lapsed license is a resource one billing change away from being a loss. The "if it disappeared" column is the backup question in disguise — answer it honestly, and if the answer is bad, it outranks most other gaps in this stack.

## Data assets and records held

The least visible holdings and often the most consequential. What the function keeps, where, who may see it, and what it is obliged to retain.

| Data / record set | Where it lives | Who may access | Retention duty | Contains personal data? |
| --- | --- | --- | --- | --- |
| `[TBD — e.g. case files, 2019–present]` | `[TBD — system, drive, cabinet]` | `[TBD — named roles, not "the team"]` | `[TBD — kept how long, per what rule]` → feeds [07-compliance](../07-compliance/compliance.md) | `[TBD]` |

Three questions per row, none optional. **Who may access it** — "the team" is not an answer; access is roles and names, and any row where the honest answer is "anyone with the drive link" is a finding. **How long must it be kept** — retention duties are obligations, and the register in [07-compliance](../07-compliance/compliance.md) is where they are tracked against the rules that impose them; a record destroyed too early and a record kept too long are both compliance failures. **Does it contain personal data** — those rows carry legal weight, trend `restricted`, and are the first thing to check before anything from this stack is shared or carved.

**Records we hold that nobody has looked at in years:** `[TBD — holding data is a cost and a liability, not a default; every row should have a reason or an end date]`

**Where the master copy of each record set lives:** `[TBD — if two places both believe they are the master, that is a [CONFLICT] to record and resolve, not a redundancy to be pleased about]`
