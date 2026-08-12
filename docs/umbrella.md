# Running the umbrella

How an organization runs this method across many functions at once — and keeps an institutional picture that survives any one person leaving.

This is the deeper end of [shapes.md](shapes.md). That page is about choosing a configuration. This one is about what the umbrella keeps, what it may never do, and the rhythm that makes it worth keeping.

---

## The problem you already have

Your functions are competent. The problem is that what leadership learns about them does not accumulate anywhere.

Every review meeting starts with twenty minutes of what-is-the-state, because the last written account is a slide deck from the previous cycle, prepared for a different question. A function tells its story four times to four offices — planning wants one format, finance another, the audit committee a third, the director's office a summary of all three — and each retelling is typed fresh, drifts slightly, and lands in a folder the next asker never opens. Meanwhile the questions leadership most wants answered are the ones nobody holds:

- Which functions are actually stuck, as opposed to quiet.
- Where the same problem is appearing often enough this quarter to be worth fixing once, centrally.
- Whether the function about to face an audit, a funder, or a statutory deadline is ready for it.

The umbrella exists to make those answerable from the record — without becoming the thing that defeats it, which is a central office that edits everyone's files and is trusted by no one.

## The shape of it

Three zones, and which one holds what is the whole design:

**Each function owns its stack.** Its master, its owner, its sensitivity decisions. In federated mode this is physically enforced — the stack is a separate repo the umbrella cannot open. In shared-repo mode it is enforced by rule. Either way, the function's stack is the function's.

**The umbrella owns a record per function.** Not a copy of their stack — *its* picture of the function: who runs it, where it stands, the maturity levels with reasons, what has been received, what is owed. It lives in `umbrella/`, built on [`umbrella/_function-template/`](../umbrella/_function-template/).

**Carved rollups connect them.** Per cycle, each function runs [`prompts/12-function-rollup.md`](../prompts/12-function-rollup.md) and produces a package — context summary, status block, latest recap, surfaced signals — with `restricted` excluded and the exclusions stated. In federated mode the package travels through `exchange/<slug>/`; in shared-repo mode it lands in place, where the umbrella reads it.

```
function stacks             the exchange              the umbrella
(theirs, sovereign)         (both, narrow)            (yours)

  stack/          carve →   from-function/    read →   umbrella/
   01 … 10                  the rollup package          INDEX.md   record.md
                         ←  from-umbrella/     ←        signals.md themes.md
                            briefs, records
```

In shared-repo mode the middle zone is not a folder but a rule: rollups are produced in place, and the umbrella's artifacts are built from rollups and records, not from browsing.

## The two modes

The org picks one at setup, in [`prompts/10-set-up-the-umbrella.md`](../prompts/10-set-up-the-umbrella.md), and the choice is recorded in `umbrella/CONTEXT.md` where every later prompt can find it.

**Shared-repo.** Every function's stack lives inside one repository, at `functions/<slug>/`. One repo, one history, one backup, one operating team. The umbrella team can physically open anything. Simpler in every mechanical way: no exchange folders, no humans ferrying files, no per-function access administration. The honest cost: functions know they can be read. A function that believes the umbrella team browses its salary discussions will not write honestly about its salary discussions — the same dynamic, at organizational scale, that makes a founder's stack private in the sibling project. Shared-repo works where that trust genuinely exists: small orgs, one team, people who already share an office and a drive.

**Federated.** Each function's stack is its own sovereign repo, on its own access list. The umbrella keeps `umbrella/` plus an `exchange/<slug>/` channel per function, and receives only what functions deliberately send. The honest cost: moving parts. Per-function repos to administer, rollups that arrive late or not at all, an exchange that depends on humans or plumbing to move files. Federated is right where the trust boundary is real — HR and Finance hold material their colleagues must not be able to browse, or the "org" is a union of independent entities that answer to their own boards.

**The absolute rule: the mode changes physical access, not carving rules.** This is the sentence to say out loud at setup. In shared-repo mode the umbrella team *can* read a function's restricted files; it still may not put a word of them into any umbrella artifact. `restricted` never enters a rollup, a record, a theme, a signal, or a brief — in either mode, with no exceptions, no summaries, no anonymized versions. A rollup inherits the strictest sensitivity of its inputs: one `internal` source makes the whole rollup `internal`. If you find yourself choosing federated only to enforce carving, stop — carving binds identically in both modes. Choose federated when some function's raw stack must be *unreadable* to the umbrella team, not merely unpublished by it.

## The sovereignty rules, and why

These bind in both modes. They are stated as rules for the AI in [AGENTS.md](../AGENTS.md); this is the reasoning, because a rule whose reason is understood survives its first inconvenient afternoon.

**The umbrella never edits a function's stack.** Not a typo, not a stale date. The moment the umbrella fixes things, two versions of the truth exist and the function stops feeling responsible for its own record — which is the beginning of the record going stale for good. The umbrella asks; the function fixes.

**The umbrella never promotes a function's facts.** `[SOURCE OF TRUTH]` means *the function owner confirmed this*. An umbrella that promotes is asserting knowledge it structurally cannot have — it was not in the room, and it is precisely the office most likely to want a tidy answer before the answer is known.

**The umbrella never re-scores outside the quarterly pass.** Levels that move whenever someone glances at them are noise, and functions learn to manage the glance instead of the work. Scored quarterly, from the record rather than the conversation, a level change means something happened.

**`[ASSESSMENT]`s are never aggregated.** An assessment is one named person's judgement on one date. Two people reading the same function differently is information; an average of them is fiction. Aggregation also launders judgement into fact — "two reviewers noted concerns" reads as a finding, and it follows the function around long after either reviewer would have revised their view.

**In federated mode, the umbrella never holds a function's master.** Not even as a backup, not even briefly, not even because the exchange is down. The whole trust proposition of federation is that a function's owner can point at the exchange folder and say *that is everything they have of ours*. One cached copy of a master and that sentence is false — and every function that hears about it starts carving thinner.

And the rule above all of them, for anything written about a person: **write it as though they will read it.** In most places they can ask to. More usefully: a judgement you would not put in front of the person is one you have not finished thinking about.

## Levels, and why they route

Ask "how is that function doing" and you get an anecdote. Ask "what level is their compliance section" and you get something you can compare, act on, and watch move.

[`umbrella/rubric.md`](../umbrella/rubric.md) scores each function 1 to 5 per spine section — Asserted, Written, Evidenced, Repeatable, Managed. The levels describe what is *observably true in the record*, not how impressive the function sounded in the review meeting, which is the thing everyone accidentally scores instead. The spine's constancy is what makes the scores comparable: every function has an `06-money`, so "06 at level 2" means the same shape of gap everywhere.

The rubric earns its place three times over:

- **It routes.** A function at level 1–2 on a section has a named next step — the rubric's routing table says who in the org helps and which prompt or worksheet closes the gap. The score is the referral.
- **It shows movement.** Level 2 to level 3 on compliance over a quarter is progress you can state to a board without inventing a metric.
- **It aggregates.** Six functions stuck at the same level on the same section is not six coaching problems. It is next quarter's workshop, and it is the cheapest org-level signal you will get.

Score the ten sections, never their internals. What a function keeps inside its `04-operations` is its own business; that it is at level 2 on operations is comparable across the org.

## Signals, and the human-review doctrine

A signal is one observation leadership could act on: two functions procuring the same system separately, a capability sitting idle in one office while another buys it in, a compliance deadline no function has claimed. The format is defined in [`worksheets/signal.md`](../worksheets/signal.md); the register is [`umbrella/signals.md`](../umbrella/signals.md). A signal without a citation does not enter the register — "why it matters" is an argument, but the evidence line is `(src: ...)` or the signal does not exist.

Signals come from two directions: functions surface them upward inside their rollups, and the monthly scan ([`prompts/13-umbrella-scan.md`](../prompts/13-umbrella-scan.md)) drafts candidates from patterns across records and rollups.

The doctrine: **nothing reaches a brief unreviewed.** The scan produces candidates; a human — the umbrella owner — reads each one, checks the citations, and marks it `reviewed`, `actioned`, or `dismissed` before [`prompts/14-leadership-brief.md`](../prompts/14-leadership-brief.md) may carry it. The progression is deliberate: human-curated first, rules later if the curation proves a pattern, and never auto-published. An automated pipeline that pushes machine-drafted observations straight into a leadership brief will be wrong in public within a month, and the register's credibility does not survive that. The dismissals are kept, with reasons — a signal dismissed three times for the same reason is teaching you what the scan over-weights.

## The operating cadence

Four rhythms, nested. Each layer reads only what the layer below already produced — that is what keeps every step short.

| Rhythm | What happens | Prompt |
| --- | --- | --- |
| Per cycle (each function's own cadence) | The function runs its recap, then carves and delivers its rollup | [04](../prompts/04-cycle-recap.md), then [12](../prompts/12-function-rollup.md) |
| Monthly | The scan: read every record and received rollup, update the maturity matrix from recorded levels, fill [`umbrella/themes.md`](../umbrella/themes.md), draft candidate signals | [13](../prompts/13-umbrella-scan.md) |
| Monthly, or before leadership meetings | The umbrella owner reviews candidate signals; the brief carves the top signals, matrix movement and attention items for a named audience, every line cited | [14](../prompts/14-leadership-brief.md) |
| Quarterly | Re-score the maturity matrix — from the record, not the conversation, per the rules in [`umbrella/rubric.md`](../umbrella/rubric.md); every score names what would raise it | — |

Themes have their own discipline: a pattern needs three functions — two is a coincidence — and guidance the umbrella has given five times becomes a document, because the sixth telling is where the wording starts to drift.

## What success looks like

**Leadership stops asking for data that is already in the KB.** The first time a director answers their own question from `umbrella/INDEX.md` before the meeting instead of opening it with what-is-the-state, the twenty minutes come back. The function that told its story four times now tells it once, per cycle, in its rollup — and the four offices read the same account.

**Signals lead to actions.** The register's health is read from its `status` column: a growing pile of `new` means the scan runs but nobody reviews; everything `dismissed` means the scan is drafting noise; a steady trickle into `actioned`, with outcomes filled in, means the umbrella is doing the one thing that justifies its existence — noticing things across functions that no single function could.

**The brief takes minutes, not days.** Because the rollups already exist. If assembling the leadership brief still means chasing functions for numbers, the cadence upstream is broken — fix the rollup habit, not the brief.

**And one negative signal worth watching:** if functions start carving their rollups thinner cycle by cycle, the umbrella has spent trust somewhere — usually by editing, re-scoring, or letting a judgement travel. Find the breach; the thinning is the symptom.

## Starting

**Do not automate first.** Run one cycle by hand: one function's rollup carved manually, one record updated, one candidate signal reviewed by a human, one brief assembled from it. If the umbrella owner does not think the picture is better than what the review meeting produces today, automating it produces the same picture faster, which is not the goal.

**Start with one function and a manual rollup.** The adoption path in [shapes.md](shapes.md) applies: the umbrella starts when the second function starts, and the first months are a pilot, not a deployment. Three functions rolling up reliably beat thirty functions on a memo.

**Decide the boring things before the first record exists.** Who owns the umbrella — one named person, because a committee cannot be asked why a signal was published. How long records, and especially `[ASSESSMENT]`s, are kept, and what is deleted when a function leaves the umbrella. Who answers when someone asks what the umbrella holds about them or their function. These are ten minutes of decisions now, written into `umbrella/CONTEXT.md`, and an unpleasant afternoon later. [safety.md](safety.md) has the retention and access-request detail.

## Where to go next

- [shapes.md](shapes.md) — choosing shared-repo or federated, and the layouts
- [`umbrella/README.md`](../umbrella/README.md) — the folder itself, file by file
- [`umbrella/rubric.md`](../umbrella/rubric.md) — the five levels and the scoring rules
- [`prompts/10-set-up-the-umbrella.md`](../prompts/10-set-up-the-umbrella.md) — where setup actually starts
- [safety.md](safety.md) — read the section on writing about named people before the first record
