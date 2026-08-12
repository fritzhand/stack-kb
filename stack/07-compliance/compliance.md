---
doc: compliance
section: 07-compliance
title: Compliance — Obligations, Audits, Risks, Records
owner: "[TBD]"
updated: "[TBD]"
status: tbd
confidence: low
sensitivity: internal
reads: [05-resources, 06-money]
feeds: [10-pulse]
summary: The register of everything this function must do because law, regulator,
  policy or funder says so, the audit calendar and findings log, the risk
  register, and records-retention duties.
---

# Compliance

> The failure mode this section prevents: **the audit finding that outlives the audit that raised it.**
>
> A finding raised, acknowledged, and still open when the next audit arrives is worse than the original problem — it tells the auditor, accurately, that the function does not act on what it knows. One register, honestly kept, is the difference between a finding and a repeat finding.

---

## Obligations register

Everything this function must do because something outside it says so. Four sources, in descending order of consequence: **law**, **regulator**, **internal policy**, **funder condition**. If you cannot name the source, it is not an obligation — it is a habit, and it belongs in [04-operations](../04-operations/operations.md), not here.

| Obligation | Source | Type | Owner | Evidence of compliance | Next due | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. annual statutory return]` | `[TBD — the specific law, regulator, policy, or grant agreement, with a citation]` | `[TBD — law / regulator / policy / funder]` | `[TBD — one person]` | `[TBD — the document or record that proves it was done]` | `[TBD]` | `[TBD]` |

The **evidence** column is the register's spine. "We comply" is an assertion; a filed return with a date is evidence. If the evidence column for a row is empty, you may be complying — but you cannot demonstrate it, and to an auditor those are the same thing.

How to fill this the first time: read the function's founding or delegation documents (→ [01-mandate](../01-mandate/mandate.md)), the conditions attached to every funding source in [06-money](../06-money/money.md), and the organization's policy register if one exists. Every funder condition in the money file should appear here as a row. Ask the person who has run the function longest what gets filed, reported, or renewed every year — the annual rhythm is usually the obligations list, unwritten.

**Obligations we suspect exist but have not confirmed:** `[TBD — name them; a suspected obligation left unwritten is how surprises happen]`

## Audit calendar

Who examines this function, and when. Internal audit, external audit, funder audits, accreditation and inspection visits all count.

| Audit / review | By whom | Frequency | Last done | Next expected | What they examine | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. internal audit of financial controls]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |

If the honest answer is "nobody audits us," write that. It is information: it usually means the first audit, when it comes, will be the hardest one, because nothing has ever been tested.

## Findings log

Every finding from every audit or review, and what happened to it. Append rows; never delete them. A closed finding stays in the log with its closure evidence — the log is the function's memory of what has been found wrong and fixed, and it is the first thing the next auditor will ask for.

| Finding | Raised by / date | Severity | Owner | Action agreed | Status | Closed on / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| `[TBD — the finding in the auditor's words, not softened]` | `[TBD]` | `[TBD — critical / major / minor]` | `[TBD]` | `[TBD]` | `[TBD — open / in progress / closed]` | `[TBD]` |

Record the finding in the auditor's words. Paraphrasing a finding into something gentler is how it gets deprioritized and then rediscovered. Any finding still open after one full audit cycle goes on the pulse (→ [10-pulse](../10-pulse/pulse.md)) and stays there until it closes.

## Risk register

The things that could go seriously wrong for this function, honestly scored. Not a hundred rows — the five to ten that matter. A risk register with forty entries and no owners is compliance theater; a register with eight risks, each with a named owner and a real mitigation, is a working document.

| Risk | Likelihood | Impact | Mitigation in place | Owner | Last reviewed |
| --- | --- | --- | --- | --- | --- |
| `[TBD — what specifically goes wrong, not a category name]` | `[TBD — low / medium / high]` | `[TBD — low / medium / high]` | `[TBD — what actually exists today, not what is planned]` | `[TBD]` | `[TBD]` |

Write the risk as an event, not a topic. "Key person dependency" is a topic; "the only person who can run month-end close leaves with two weeks' notice" is a risk you can mitigate. The mitigation column records what exists **today** — a planned mitigation is a `[TBD]`, and pretending otherwise is exactly the false comfort a risk register exists to prevent.

Two standing candidates for any function: the single points of failure visible in [04-operations](../04-operations/operations.md), and any funding source in [06-money](../06-money/money.md) whose renewal is not confirmed.

## Records retention

What records this function must keep, for how long, and who says so. This reads directly from the data assets register in [05-resources](../05-resources/resources.md) — every record series held there should have a retention answer here, and every retention duty here should point at a record that actually exists there. A mismatch in either direction is a gap worth naming.

| Record series | Retention required | Required by | Where held | Disposal method | Owner |
| --- | --- | --- | --- | --- | --- |
| `[TBD — e.g. financial transaction records]` | `[TBD — duration]` | `[TBD — the law, policy or funder condition]` | `[TBD — → 05-resources]` | `[TBD]` | `[TBD]` |

Retention cuts both ways: keeping records too briefly is a compliance failure, and keeping personal data longer than the rule allows is one too. If any record series contains personal data, note the applicable data-protection duty as a row in the obligations register above.

**Requests for records (access requests, legal holds) — who handles them:** `[TBD]`

## Restricted by default

Two categories in this section are **restricted regardless of this file's overall sensitivity**: unresolved audit findings whose disclosure would prejudice their resolution, and anything under legal privilege — legal advice received, and records relating to live disputes. Keep those in a separate file marked `sensitivity: restricted`, note here that it exists and who may see it, and never let its contents enter a rollup, recap, or carved output. The *existence* of an audit and the *count* of open findings are internal-grade facts and can travel; the contents of a privileged file cannot.

**Where restricted compliance material lives, if anywhere:** `[TBD — file or system, and who has access]`
