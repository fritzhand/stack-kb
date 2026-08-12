# Conventions — the shared grammar

**This document is the compatibility contract of the stack-kb family. Change it only deliberately.**

Every stack-kb clone, every sibling repo that adopts this grammar, and every tool that parses one of these stacks relies on the definitions below staying stable: the spine names, the front-matter fields, the tag strings, the citation forms, the file names. Inside your own clone you may extend freely — add a worksheet, add a prompt, add a front-matter field your own tooling reads and others ignore. But renaming a spine section, redefining a tag, or dropping a schema field forks you off the family grammar, and off everything built to interoperate with it.

The working rules for an AI operating inside a stack live in [AGENTS.md](../AGENTS.md); the reasoning behind the method lives in [method.md](method.md). This file is the reference both of them lean on.

---

## The spine

Ten numbered sections, identical in every function stack. Each is a folder `NN-slug/` containing exactly one file `slug.md`. Section 10 additionally holds the `recaps/` archive.

| # | Folder | File | Covers |
| --- | --- | --- | --- |
| 01 | `01-mandate` | `mandate.md` | Why the function exists: charter in the owner's words, scope (in and out), position in the org, leadership and team roster, history |
| 02 | `02-stakeholders` | `stakeholders.md` | Whom the function serves: stakeholder register, what each needs and the evidence for it, expectations and service levels, feedback and complaints |
| 03 | `03-services` | `services.md` | What the function delivers: catalog of services and programs, state of each, quality standards, roadmap, what it explicitly does not do |
| 04 | `04-operations` | `operations.md` | How the work gets done: process map, SOP register, systems and tools, vendors, capacity and bottlenecks, the operating calendar |
| 05 | `05-resources` | `resources.md` | What the function holds: facilities and space, equipment, systems as assets, data and records held, who may use what |
| 06 | `06-money` | `money.md` | Budget and costs: current budget, cost structure, funding sources, approval thresholds and spending authority, the financial calendar |
| 07 | `07-compliance` | `compliance.md` | Obligations: regulatory and policy obligations register, audit calendar and findings, risk register, records-retention duties |
| 08 | `08-interfaces` | `interfaces.md` | Dependencies: depends-on register, provides-to register, external partners and agreements. Cross-function edges live here, as register rows |
| 09 | `09-portfolio` | `portfolio.md` | Track record: projects past and current, outputs and reports produced, wins, failures and lessons |
| 10 | `10-pulse` | `pulse.md` + `recaps/` | Metrics and rhythm: three to six metrics with the always-on metric first, commitments carried, append-only recap archive |

Three root files sit beside the sections in `stack/`: [`PROFILE.md`](../stack/PROFILE.md) (the configuration), [`INDEX.md`](../stack/INDEX.md) (the router), [`CONTEXT.md`](../stack/CONTEXT.md) (the one-pager). All three carry front matter with `section: root`.

Two rules make the spine load-bearing:

**Never renumber, never rename.** `06` is money in every stack ever cloned from this template, which is what lets an umbrella compare thirty functions column by column, lets a rollup say "our weakest section is 07" and be understood, and lets a tool hard-code the paths. What a section *means* for a given function is set in the profile's section map — the spine fixes the container; the profile fixes the meaning.

**An empty section is information.** A function that genuinely has nothing for a section keeps the file at `status: tbd` with one line saying why. That line tells the gap scan, the umbrella, and the next owner that the gap is known, not overlooked. Deleting the section would tell them nothing — and would break the ten-column shape everything upstream reads.

---

## Front matter — the schema

Every file in `stack/` opens with a YAML block of eleven fields:

```yaml
---
doc: money
section: 06-money
title: Money — Budget, Costs, Funding, Authority
owner: Amara Osei
updated: 2026-07-24
status: needs-verification
confidence: low
sensitivity: internal
reads: [03-services, 04-operations, 05-resources]
feeds: [07-compliance, 10-pulse]
summary: Current-year budget by line with actuals to June, cost structure
  including allocated staff time, four funding sources with renewal dates,
  approval thresholds. Budget confirmed from the approval letter; actuals
  not yet reconciled with the finance system.
---
```

### `doc`
Short machine name: lowercase, hyphenated, unique within the stack. For a spine section it equals the section slug (`money`); for the root files it is `profile`, `index`, or `context`. Used for cross-references.

### `section`
The numbered folder this file lives in — `06-money` — or `root` for the three root files. Redundant with the path on purpose: it survives copy-paste into a chat window, where the path does not. Umbrella files drop this field (see below).

### `title`
Human title. Shows up in the index. Write it for someone who has never seen this function.

### `owner`
**One named person.** Not "the team," not "the office," not blank.

A file without an owner decays. This is the most reliable finding from every organization that has run a knowledge base: the parts with a named maintainer stay true, and the parts without one become confidently wrong within a quarter. If the function is one person, put that person's name — the point is not delegation, it is that the field can never be empty. In the pristine template the value is `"[TBD]"`, and replacing it is one of the first things prompt 00 does.

### `updated`
`YYYY-MM-DD`. The date a **human** last checked this file — not the date an AI last touched it.

A file whose `updated:` is older than the `staleness-days` set in [`stack/PROFILE.md`](../stack/PROFILE.md) is suspect regardless of its status tag. The default is 90; a function on an annual cycle may set 180. The gap scan flags stale files against whichever value the profile declares.

### `status`

| Value | Meaning | Who may set it |
| --- | --- | --- |
| `source-of-truth` | The function owner has personally confirmed everything in this file | **Function owner only** |
| `needs-verification` | Extracted from a real source but not yet confirmed | AI default |
| `draft` | Partially written, actively being worked on | Anyone |
| `tbd` | Placeholder. The section exists; the content does not | Anyone |
| `conflict` | Two sources disagree and the disagreement is unresolved | Anyone |

An AI may never write `source-of-truth`. It may only propose it: *"You confirmed the budget total in this session — shall I promote this file?"* That asymmetry is the reason the tags mean anything.

### `confidence`
`high` / `medium` / `low`. How much weight this file should carry in a decision.

Distinct from `status`, and worth keeping separate. A file can be `source-of-truth` and `low` confidence — the owner has confirmed that this is genuinely the function's best current estimate, and the best current estimate is a guess. That is honest and useful. Conflating the two loses the distinction between *unverified* and *uncertain*.

### `sensitivity`
`public` / `internal` / `restricted`. How far from the function this file may travel. Full semantics and the carving rules are in [Sensitivity](#sensitivity) below.

### `reads` / `feeds`
The dependency edges. `reads:` lists the sections this file depends on; `feeds:` lists the sections that depend on it.

They do two useful things. They let the AI open the right neighbors without being told — ask for an audit-preparation pack and it pulls `06-money` because `07-compliance` declares it. And they say what goes stale when something changes: if the budget moves, `feeds: [07-compliance, 10-pulse]` says the obligations register and the metrics are now suspect.

**Both lists are intra-stack only.** Every entry is a section of this same stack (`NN-slug`), or the literal `all` on root files (`INDEX.md` reads everything; `CONTEXT.md` and `PROFILE.md` feed everything). A dependency on *another function* is never an edge here — it is a register row in [`08-interfaces`](../stack/08-interfaces/interfaces.md). A tool can rely on this: the reads/feeds graph of any stack closes over its own ten sections and three root files, always.

### `summary`
**One to three lines. The most important field in the block.**

`INDEX.md` is built from these lines. The summary is what the AI reads to decide which file to open, so a vague summary means it either opens the wrong file or opens all of them — and opening all of them is the exact cost this system exists to avoid.

Write it as: *what is in here, plus what state it is in.*

Good:
> Current-year budget by line with actuals to June, cost structure including allocated staff time, four funding sources with renewal dates. Budget confirmed; actuals not yet reconciled.

Bad:
> Financial information about the function.

The first tells a router "open this for cost questions, not for reconciliation answers." The second tells it nothing, so it opens the file to find out — the whole failure mode in one line.

### `subject` / `audience` — umbrella layer only

Skip this if you are a function working on your own stack. These two fields exist only in umbrella files — the per-function `record.md`, briefs, rollup annotations — and they solve a problem `sensitivity` cannot.

`sensitivity` measures one dimension: how far from its owner a file may travel. That works while the function writes about itself. It breaks the moment an umbrella team writes something *about* a function — the file was never on the function's machine, and the people who must read it are the ones who wrote it. `restricted` would say "nowhere," which is wrong; `internal` would say "the function and its leadership," which does not answer whether the function the file is about is among its readers.

| Field | Values | Means |
| --- | --- | --- |
| `subject` | a function slug, or a person | Who the file is about |
| `audience` | `function` · `umbrella-team` · `leadership` | Who may read it |

- `function` — the function that is the file's subject may read it: a brief prepared for that function, a record sent back through the exchange.
- `umbrella-team` — the umbrella team only. The file never travels to the function it is about, and never into anything that function receives.
- `leadership` — written for organizational leadership: the leadership brief. Still carved, still bounded by `sensitivity`.

The two compose with `sensitivity` rather than replacing it: an umbrella team's working read of a function is `sensitivity: internal, audience: umbrella-team` — same distance from the outside world as any internal file, different answer to whether its subject is a reader.

Umbrella files **drop** `section`, `reads` and `feeds`: those three describe a position in the ten-section router, and an umbrella record has none. The other eight fields are unchanged — same parser, same index rows, same habits.

The rule that makes any of this safe to write down: **anything about a person is written as though that person will read it.** In most jurisdictions they can ask to, and a note you would not show them was not worth keeping.

---

## The tags

Five tags, exact strings, part of the contract — tools grep for them.

| Tag | Layer | Means |
| --- | --- | --- |
| `[SOURCE OF TRUTH]` | both | The function owner has personally confirmed this claim. **Human-only.** |
| `[NEEDS VERIFICATION]` | both | Extracted from a source but not confirmed. The AI's default for anything it extracts. |
| `[TBD — what is needed, from where]` | both | Missing. The clause names what is needed and where it would come from. |
| `[CONFLICT]` | both | Two sources disagree. Both are shown, both are cited. Never silently resolved. |
| `[ASSESSMENT — name, date]` | umbrella only | Somebody's judgement, attributed and dated. Never promoted, never merged, never aggregated. |

**The promotion asymmetry.** Anyone — human or AI — may apply the middle three tags. Only a human, and specifically the function owner named in `PROFILE.md`, may apply `[SOURCE OF TRUTH]`. The AI may only propose promotion and wait. This single asymmetry is what makes every other tag trustworthy: a fact marked confirmed was confirmed by someone who can be held to it.

**Why `[ASSESSMENT]` exists.** The first four tags assume a checkable claim: "the office's budget is 4.2 million" can be verified against a document. "That team resists change" cannot — it has no source to check and no action that resolves it. In the umbrella layer, where people write about functions and the people running them, such judgements are unavoidable, so they are fenced: attributed to a named person, dated, never presented as fact, never merged with another person's. Two assessments that disagree both stand, side by side, with their names on them. That is not a `[CONFLICT]` to resolve — it is two people reading the same function differently, which is information.

---

## Inline tags and citations

Front matter describes a whole file. Individual claims inside a file carry their own tag when they differ from the file's overall status:

```markdown
The trades team closes work orders in the facilities system, not by email —
the email queue is only for requests arriving from outside.
[SOURCE OF TRUTH — confirmed 2026-07-24]

The function serves roughly 240 departmental administrators.
[NEEDS VERIFICATION — from the booking system's access list, which includes
dormant accounts. Cross-check against the staff directory.]

Cost of allocated staff time: [TBD — needs the fraction of two shared posts
confirmed by their home department. Cannot be estimated before that.]

The records-storage contract expires either 2027-03-31 or 2027-09-30.
[CONFLICT — the signed contract says March (src: _inbox/storage-contract.pdf,
p. 3); the vendor's renewal notice says September (src: vendor letter
2026-06-02). Resolve with procurement before renewal budgeting starts.]
```

Four rules for inline tags:

1. **Say what would resolve it.** `[TBD]` alone is a shrug. `[TBD — needs the delegation register, from the finance office]` is a task with a start date.
2. **Show both sides of a conflict.** Never silently pick the number you prefer. Inconsistent headline figures across a budget, a report and a briefing are the fastest way to lose credibility with oversight, and they are always discovered by the one person doing arithmetic.
3. **Cite the source.** Six months from now, when the number is challenged in a room you are not in, the citation is the only thing that helps.
4. **Never delete a tag to make a document look finished.** Promote it because a human checked it, or leave it.

### Citation forms

The grammar is `(src: <where>, <page or date>)` — where first, locator second, locator optional when the source is a single dated thing.

| Form | Example | Use for |
| --- | --- | --- |
| Inbox file | `(src: _inbox/budget-fy27.xlsx)` | Anything drawn from gathered material |
| File with page | `(src: _inbox/audit-report-2025.pdf, p. 14)` | Paged documents |
| Meeting | `(src: minutes 2026-05-12)` | Decisions, commitments, anything minuted |
| The owner | `(src: owner, 2026-08-12)` | Something the function owner said in session |
| Web | `(src: https://example.edu/registrar, fetched 2026-08-12)` | Public web claims — always paired with `[NEEDS VERIFICATION]`; an organization's own site is its public claim about itself, not a confirmation |

---

## The INDEX contract

Every stack has `stack/INDEX.md`; an organization running an umbrella has `umbrella/INDEX.md` one level up. The function-level contract has three parts, in this order:

**1. The file table — exactly one row per file.** Six data columns: link, owner, updated, status, sensitivity, summary. The stack index prefixes the section number for spine rows:

```markdown
| 06 | [money](06-money/money.md) | Amara | 2026-07-24 | needs-verification | internal | Current-year budget by line with actuals to June; cost structure including allocated staff time. Budget confirmed; actuals not yet reconciled. |
```

The summary column carries the file's front-matter `summary:`, verbatim or tightened — same substance, never different substance. If the row and the front matter disagree, one of them is lying to the router.

**2. "Status of the base" — the self-audit block.** Counts of sections per status tier (`n / 10`), files past the profile's staleness-days, open `[CONFLICT]` markers, and the biggest open gaps in priority order. It is filled by the gap scan ([`prompts/03-gap-scan.md`](../prompts/03-gap-scan.md)), and it is the block a rollup carries upward when the stack sits under an umbrella — the honest health check on the record itself.

**3. "Reading order for common tasks" — the routing table.** One row per recurring task (leadership briefing, budget defense, audit preparation, onboarding, recap, rollup), listing the two to five files that task actually needs. This is what lets an AI answer without reading the whole stack.

**The same-pass maintenance rule.** Edit a file ⇒ update its `updated:`, `status:` and `summary:` front matter ⇒ update its INDEX row. One pass, every time, no exceptions. This is the one piece of housekeeping the entire system depends on, and the one an AI working in the stack is instructed never to skip. A stale index routes confidently to the wrong place, which is worse than no index at all.

The umbrella index obeys the same contract one level up: one row per function (slug, owner, last update, weakest section, next milestone, one-line summary), plus a maturity matrix of spine sections × functions, an attention table, and a health-of-the-record block. Detail in [umbrella.md](umbrella.md).

---

## PROFILE.md — the configuration

[`stack/PROFILE.md`](../stack/PROFILE.md) is what turns the generic template into one function's stack. It is written once by [`prompts/00-prepare-the-stack.md`](../prompts/00-prepare-the-stack.md) in a conversation with the function owner — before any documents are gathered — and every prompt in the library reads it before anything else. Its eight blocks:

1. **What this stack is** — function name, organization, the mandate in one sentence in the owner's words, and the named function owner: the one person who promotes facts to `[SOURCE OF TRUTH]`.
2. **Shape** — `single-function` | `whole-org` | `part-of-umbrella (shared-repo)` | `part-of-umbrella (federated)`; if under an umbrella, the function's slug and where rollups go.
3. **Cadence** — the recap cycle: `weekly` | `fortnightly` | `monthly` (default weekly); `staleness-days` (default 90; annual-cycle functions may set 180); and the fixed points of the operating year.
4. **The always-on metric** — the one number the function must never lose sight of. Named here, defined and tracked in `10-pulse`, first in every recap.
5. **Section map** — the heart of the profile: ten rows, spine section → what it means for *this* function → what lives there first.
6. **Critical-gap checklists** — three lists the gap scan reads to rank holes by damage rather than count: CANNOT OPERATE WITHOUT, CANNOT ANSWER TO OVERSIGHT WITHOUT, WILL HURT LATER.
7. **Vocabulary** — terms the function uses and terms it avoids; seeds the "Words we use" ledger in `CONTEXT.md`.
8. **Sensitivity defaults** — what this function treats as `restricted` by default, beyond the repo-wide rules.

These block names are part of the contract: the prompts key off them, and a tool reading a stack may rely on the cadence, the staleness-days and the always-on metric being declared here. To write a profile by hand instead of running the prompt, see [profiles.md](profiles.md).

---

## Sensitivity

| Value | May appear in |
| --- | --- |
| `public` | A published report, the website, a presentation — anything |
| `internal` | The function and its leadership only: budgets, vendor terms, capacity problems, stakeholder complaints |
| `restricted` | Nowhere outside the function's own machine: personal data about named people, salaries, audit findings under privilege, anything under a confidentiality obligation |

### Carving

When producing anything shareable — a briefing, a one-pager, a report, a rollup — the AI pulls from `public` freely, from `internal` only on an explicit instruction, and from `restricted` never. Every carved output states what it excluded and why, without quoting it.

Sensitivity is set per file, once, when calm — not re-decided per document under deadline pressure. A file may also be `internal` overall while its prose marks one block restricted-by-default and points to a separate `restricted` file; the salaries block in [`stack/06-money/money.md`](../stack/06-money/money.md) is the model for this pattern. The profile's sensitivity defaults extend the restricted-by-default list per function.

### The two absolute umbrella rules

Wherever an umbrella exists, in both modes — shared-repo and federated — these hold without exception. The mode changes physical access; it never changes these:

1. **`restricted` never crosses into an umbrella artifact.** Not a rollup, not a brief, not a theme, not a signal. No summaries of it, no "anonymized" versions of it.
2. **A rollup inherits the strictest sensitivity of its inputs.** One `internal` source makes the whole rollup `internal`. A rollup can therefore only be `public` if every input was.

The remaining sovereignty rules — the umbrella never edits, never promotes, never re-scores a function's facts — are in [AGENTS.md](../AGENTS.md) and [umbrella.md](umbrella.md).

---

## Naming

- **Slugs** are lowercase, hyphenated, ASCII: `records-office`, `student-finance`. Used for `doc:` values, function slugs, folder and file names.
- **Dates** are `YYYY-MM-DD`, everywhere: front matter, citations, recap filenames, signal rows. No other date format appears in machine-read positions.
- **Spine files** are `NN-slug/slug.md` — a two-digit folder number, and the file repeats the slug without the number: `06-money/money.md`. Never renumbered, never renamed.
- **Recaps** are `stack/10-pulse/recaps/YYYY-MM-DD.md`, dated to the **cycle ending**, per [`recaps/README.md`](../stack/10-pulse/recaps/README.md).
- **Signal ids** are `SIG-YYYY-NNN`: the year the signal was raised, then a zero-padded three-digit serial in order of entry into the register (`SIG-2026-004`). An id is never reused and never reassigned — a dismissed signal keeps its id and its row.
- **Function slugs under an umbrella** name the function's folder — `functions/<slug>/` in shared-repo mode, `exchange/<slug>/` in federated mode — and must match the slug in that function's `PROFILE.md` and its row in `umbrella/INDEX.md`. One slug, three places, no variation.
- **Prompts** are `NN-verb-phrase.md`: function tier `00`–`07`, umbrella tier `10`–`14`. The gap between 07 and 10 is deliberate — the number says which tier you are holding.

---

## Append-only

Some parts of a stack are records of **what was believed at the time**. They are added to and never edited, corrected or consolidated after the fact; a correction is a new entry, not a repaired old one. The reason is the same everywhere: reading twelve entries in a row should show whether the function's judgment is improving — whether predictions happened, whether the reasons given for a miss were real — and a tidied archive shows nothing, because a tidied archive was written by someone who already knew the answer.

Where the doctrine applies:

| Record | Where | What append-only means there |
| --- | --- | --- |
| Cycle recaps | `stack/10-pulse/recaps/` | One file per cycle. A wrong number in the last recap is corrected in the *next* recap, never in place. |
| Pulse history | The History table in [`stack/10-pulse/pulse.md`](../stack/10-pulse/pulse.md) | One row per cycle, never edited retrospectively. |
| Sent rollups | In place (shared-repo) or `exchange/<slug>/from-function/` (federated) | A rollup, once delivered, stands as delivered. Corrections ride the next rollup. |
| Themes archive | `umbrella/themes.md` | Monthly entries accumulate; a past month's read is never rewritten in light of what happened next. |
| What-moved log | `record.md` in the umbrella's per-function record | Dated entries of movement per function; added to, never revised. |
| Signals register | `umbrella/signals.md` | Rows are never deleted. A signal's `status` moves `new` → `reviewed` → `actioned` or `dismissed`, and its `outcome` is filled at close — those two fields are the only ones that change. Id, date, title, evidence and the why-it-matters text never do. |

Everything else in a stack is a living document, rewritten freely under the same-pass maintenance rule. The table above is the complete exception set — and the exceptions protect the record from its own author. Deleting anything anywhere requires asking the owner first; the append-only records are not tidied even with permission, because the untidiness is the data.
