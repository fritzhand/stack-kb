# Authoring a function profile by hand

How to write `stack/PROFILE.md` yourself, section by section, instead of having [`prompts/00-prepare-the-stack.md`](../prompts/00-prepare-the-stack.md) interview you into one.

---

## What a profile is

`stack/PROFILE.md` is the configuration that makes a generic template fit a function. The spine is identical in every stack — same ten sections, same numbers, same names — and that constancy is what makes cross-function comparison and rollup possible. The profile is where the fit happens: it says what each section *means* for this function, what cadence the work actually has, which gaps genuinely hurt, and which one number must never go unwatched.

Every prompt in the library reads it before anything else. The bootstrap fills sections according to its map. The gap scan ranks holes against its checklists. The recap runs on its cadence and opens with its metric. An unfilled profile leaves you with a stack that is a shell wearing the right labels — the prompts will run, and they will produce a knowledge base about a generic office that does not exist.

## What prompt 00 does, and when to write by hand instead

[`prompts/00-prepare-the-stack.md`](../prompts/00-prepare-the-stack.md) does three jobs in one sitting: it interviews the owner and writes the profile from their answers; it adapts the section skeleton — epigraphs and register labels rewritten in the function's language, every value still `[TBD]`; and it writes `_inbox/GATHER.md`, the list of documents to collect. It runs against a completely empty repo and invents nothing.

Write the profile by hand instead when:

- **You would rather think in writing.** The interview is a crutch for people who answer better out loud. If you are the owner and you know the function cold, an hour with this page open beats forty minutes of being asked.
- **You are correcting a prompt-00 draft.** The most common case. The prompt drafts; the owner corrects. Correcting well is authoring, and everything below applies.
- **The function is odd.** A profile for a function that fits no pattern — a one-person office, a function mid-merger, a mandate under dispute — is better reasoned slowly on paper than negotiated with a model.

Hand-writing the profile covers one of prompt 00's three jobs. The skeleton adaptation and the gather list still need doing: either do them by hand too, or run prompt 00 afterwards and tell it the profile is written — it treats a filled profile the way it treats a filled intake worksheet, and asks only about what is left open.

Either way, the same discipline as everywhere else in this repo: what you do not know gets `[TBD — what is needed, from where]`, not a plausible guess about what functions like this usually do.

## The section map

The heart of the profile: a ten-row table, one row per spine section, two columns of substance — what the section means for *this* function, and what lives there first.

Two rules make a map good:

**The middle column is written in the function's words, about this function.** Not a paraphrase of the spine table in the [README](../README.md) — that already exists. If the row for 04-operations could be pasted into any other function's profile without anyone noticing, it is not doing its job.

**The right column names actual documents and registers, not categories.** "Operational documents" tells the bootstrap nothing. "The work-order SOP and the contractor call-out procedure" tells it exactly what to look for in the inbox and what to mark `[TBD]` if it never arrives.

A worked fragment — the facilities office of a mid-size college, invented for this page:

| Section | What it means for THIS function | What lives there first |
| --- | --- | --- |
| 01-mandate | Why the college runs its own facilities office rather than contracting the estate out; the reporting line to the operations director; the six-person team and who covers what | The 2019 charter memo; the current org chart; the out-of-hours cover rota |
| 04-operations | How a fault becomes a fixed fault: the work-order system, the maintenance calendar (term-time vs vacation windows), the contractor call-out procedure and its out-of-hours phone tree | The work-order SOP; the annual maintenance calendar; the contractor register with contract end dates |
| 05-resources | The estate itself: fourteen buildings, the space register, the plant that can shut a building down (boilers, lifts, the substation), and who may book or access what | The space register export; the boiler and lift service schedules; the key and access-card policy |
| 10-pulse | The weekly numbers the head of facilities already reads on Monday: open work orders, overdue work orders, call-outs, spend against the maintenance budget | The always-on metric — work orders past their due date — plus the weekly recap archive |
| … | *(six more rows — every section gets one, even the thin ones)* | … |

A section that genuinely has little here still gets a row — write what it *would* hold and why it is currently empty. For this office, 03-services might say: "a service catalog has never been written; stakeholders learn what we do by asking. First artifact: the list of what we will and will not attend to, which currently exists as folklore." That row is worth more than three well-stocked ones, because it names the gap.

## Critical-gap checklists that bite

Three lists — CANNOT OPERATE WITHOUT, CANNOT ANSWER TO OVERSIGHT WITHOUT, WILL HURT LATER — that the gap scan ([`prompts/03-gap-scan.md`](../prompts/03-gap-scan.md)) reads to rank holes by damage rather than by count.

The one rule: **each item names a concrete artifact, not a virtue.**

- ✗ "good financial records"
- ✓ "the approved budget for the current year, with actuals against it (06-money)"
- ✗ "clear processes"
- ✓ "the contractor call-out SOP, including the out-of-hours phone tree (04-operations)"
- ✗ "compliance awareness"
- ✓ "the fire-safety inspection report for each building, with open findings and their due dates (07-compliance)"

The test is mechanical: could the gap scan verify the item is present or absent by looking at the stack? A virtue can be argued about forever; an artifact is there or it is not. If you cannot phrase an item as a nameable document, register, or number-with-a-source, you have not yet decided what you actually need — which is worth knowing, and worth a `[TBD — name the artifact, from the owner]` in the list itself.

Sorting between the three lists is a judgement about damage, not importance. CANNOT OPERATE WITHOUT: the day-to-day stops, or runs blind, without it. CANNOT ANSWER TO OVERSIGHT WITHOUT: a board, auditor, or funder will ask, and today the answer would be assembled from memory in the corridor. WILL HURT LATER: survivable this quarter, expensive in a year — the SOP that exists only in one person's head is the canonical resident. Keep each list short; ten items per list means nothing is critical.

## Cadence

Two numbers and a calendar, all honest to the function's actual clock rather than to what sounds diligent.

**The recap cycle** — weekly, fortnightly, or monthly. Weekly for ops-heavy functions: a facilities office or a service desk generates enough movement in a week that a monthly recap would be an essay. Monthly for compliance-heavy or annual-cycle functions: an audit office recapping weekly will spend most cycles writing "no change," and a recap that is usually empty trains everyone to stop reading it. Fortnightly is the honest compromise for functions in between. Pick the rhythm at which there is genuinely something to say.

**Staleness-days** — how old a file's `updated:` date may be before the file is treated as suspect regardless of its status tag. Default 90. An annual-cycle function may honestly set 180; a function in the middle of a restructure might set 30 for a quarter. The number is a promise about how often a human re-reads — do not set 30 to look rigorous and then not re-read.

**The fixed points of the operating year** — budget close, audit window, peak season, statutory filing dates. The gap scan uses these to warn you *before* a fixed point arrives with its section still at `tbd`. A fixed point without a date is a `[TBD — date, from the finance or compliance calendar]`, not a guess.

## The always-on metric

The one number the function must never lose sight of — the generalization of a startup's runway. It opens every recap whether or not anything else does. Three tests make a good one:

1. **It moves.** Cycle to cycle, visibly. Headcount fails this test; open work orders past their due date passes.
2. **It is already recorded.** It comes out of a system somebody keeps anyway — the ticketing tool, the finance system, the submissions log. A metric that requires a new measurement ritual dies within a month, and takes the recap habit with it.
3. **Its absence would be noticed.** If a recap shipped without it, someone would ask where it went. If nobody would, it is not the always-on metric — it is a number you like.

Invented examples that pass: work orders past due date (facilities); days to close the month (a finance office); grant submissions currently in the pipeline (a research office); unresolved record-correction requests (a registrar). Ones that fail, and why: an annual satisfaction score (does not move between recaps); "efficiency" (recorded nowhere); anything computed specially for the recap (test 2).

If the owner cannot name it yet, leave the `[TBD]` standing. A wrong always-on metric steers every recap slightly off course; an honest gap steers nobody.

## Vocabulary and sensitivity defaults

**Vocabulary** seeds the "Words we use, and words we don't" ledger in `stack/CONTEXT.md`. Write pairs: *we say X, not Y*. The avoided words matter as much as the used ones — the office that calls them "residents" and never "tenants," the team that says "maintenance backlog" and bristles at "failure list," has told the AI something it will otherwise get wrong in every document it drafts. The owner's words, not better ones.

**Sensitivity defaults** name the subject matter this function treats as `restricted` before anyone asks: anything about a named individual, salary and personnel detail in 06, audit findings under privilege in 07, unsigned agreements in 08. Sensitivity is still set per file in front matter — the defaults are what the prompts apply when a file's subject matter matches, and the profile is where the function's own additions to the repo-wide rules in [safety.md](safety.md) get written down.

## A profile is a claim like any other

The profile obeys the same epistemics as everything else in the stack. Written by a prompt, a deputy, or a consultant, it is `[NEEDS VERIFICATION]` until the function owner has read every line and corrected it — the section map and the critical-gap checklists most of all, because the gap scan will hold the stack to those lists forever after. Written by the owner themselves, it is still a first claim about the function, and the bootstrap will disprove parts of it: sections that turn out to mean something else once real documents arrive, a metric that turns out not to be recorded anywhere after all. Revisit the profile after the first bootstrap and after the first quarter of recaps. Update `updated:`, `status:` and `summary:` when you do, like any other file — the profile is not above the rules it configures.
