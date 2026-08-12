# The method

`stack-kb` packages a way of working, not just a folder of templates. This page explains the seven ideas it is built on, in enough detail that you could re-derive the whole thing from scratch.

The method was not designed in the abstract. It is the generalization of [startup-stack](https://github.com/fritzhand/startup-stack), which came out of running practice: a structured folder that produces an organization's reports, briefings and monthly metrics from one place, and years of watching the same twenty questions go unanswered because the answers lived in forty unrelated files. A function of an organization has the founder's problem in a different costume. The questions come from an auditor or a committee instead of an investor, the missing number is a budget line instead of a customer-acquisition cost, and the person who cannot answer is an office head instead of a founder. Same disease, same cure.

Six of the seven ideas are inherited and retold here for functions. The seventh — prepare before you gather — is new, and it exists because a function's starting condition is not a startup's.

---

## 1. A knowledge base is not software

The intimidating part is a myth. There is nothing to install, nothing to procure, no system to integrate, no IT ticket to raise. A knowledge base is a well-labelled set of folders and plain-text files that describe your function, arranged so that an AI given access to that folder starts every task already knowing your mandate, your people, your numbers and how you like things done.

Most function owners never start because they picture a system that has to be specified, approved and rolled out before it is useful. The truth is the opposite: it starts as a folder of labelled placeholders and a thirty-minute conversation, and it improves a little at a time from there.

What makes it work is not the technology. It is that **the act of writing it down forces the questions**. You cannot fill in `06-money/money.md` without knowing what the function actually costs to run — including the borrowed fractions of people who sit on other budgets. You cannot fill in `02-stakeholders/stakeholders.md` without being specific about whom you serve and what evidence you have of what they need. Function owners routinely discover, an hour into their stack, that the spending thresholds everyone follows are written down nowhere, or that the number leadership always asks for has never had an agreed definition.

## 2. Front matter and an index are what make it cheap

This is the technical heart of the system, and it is a small block of YAML at the top of every file.

Every file opens with a small block of tags — what the file is, who owns it, when a human last checked it, whether it is confirmed, and a one-sentence summary. `stack/INDEX.md` collects every one of those summary lines into a single table.

```
Ask a question
      │
      ▼
 Read INDEX.md          ~1,500 tokens — one line per file
      │
      ├─ decide which 1–2 sections are relevant
      ▼
 Open those sections    ~3,000 tokens
      │
      ▼
 Answer

versus, without an index:

 Read everything        ~60,000 tokens, every single time
```

An AI is billed by how much text it reads and writes, and it gets measurably worse as its context fills with irrelevant material. The index is the difference between a base that gets *cheaper and sharper* as it grows and one that gets more expensive and vaguer. At ten files the difference is annoying. At sixty files — which is where a real function lands after a year of minutes, SOPs and recaps — it is the difference between a tool the office uses daily and one it abandoned.

The `reads:` and `feeds:` edges in front matter do the same job one level down. `06-money` declares that it reads `04-operations`; so when you ask for a budget defense, the AI knows to open the capacity picture and the operating calendar without being told, and knows not to open the stakeholder complaints log. The same file's `feeds: [07-compliance, 10-pulse]` says what goes stale when the budget moves: the obligations register and the metrics, and nothing else.

## 3. Tag honestly — the gaps are the product

Every fact in the stack carries a status: `source-of-truth`, `needs-verification`, `tbd`, or `conflict`.

This looks like bureaucracy. It is the entire quality system, for two reasons.

**It makes the AI safe to use.** A model asked to summarize your function will produce a fluent, complete, confident document. Perhaps a third of it will be inference presented as fact — a headcount it reasoned toward, an obligation it borrowed from how such offices usually work, a utilization figure that sounded right. Without tags, you cannot tell which third. With tags, the model's own uncertainty is on the page, and the rule that *only the function owner promotes a fact to source-of-truth* means nothing gets confirmed by accident.

**It converts anxiety into a task list.** An owner who does not know when the function was last audited feels vaguely exposed. An owner whose stack says `Last audit: [TBD — needs the most recent audit letter, from the audit office]` has a job to do on Tuesday. Gaps you can see are work. Gaps you cannot see are dread.

The corollary is uncomfortable and worth stating plainly: **a polished stack is a suspicious stack.** If a first bootstrap comes back with every field filled and no `[TBD]` markers, the model has invented things. Send it back.

## 4. The owner validates; the AI never gets the last word

This is the hardest-won rule in the method, and it is the one people skip. Take the plainest possible case: an AI drafts a standard operating procedure from the process documents in the inbox, and the draft is put in front of the person who actually runs the process. It comes back corrected — the owner of step three is wrong, a step that exists only in one technician's head never made it into any document the AI could read, and the approval threshold in step five changed last year without the policy file catching up. Every one of those corrections was invisible from inside the files. Validation is not a formality. **Any AI-drafted document should be treated as wrong until the person who owns the reality has corrected it.**

For a function stack that means:

- The AI extracts and structures. It is very good at this and it will save you a week.
- The AI proposes. It can say "this reads like a capacity problem, not a demand problem."
- The AI never confirms. It cannot know whether the vendor actually agreed to those terms, whether the minute records what happened or what was meant to happen, or whether the figure in last year's annual report was ever true.

The practical rhythm: bootstrap in an afternoon, then correct one section per sitting over a couple of weeks. Correcting is slower than generating, and that asymmetry is the whole cost of the system. Budget for it or the stack is fiction.

## 5. Private master, shared derived

You keep one master stack containing everything, including the parts that would be actively harmful to circulate: vendor terms, capacity problems, audit findings, salary detail, the complaint that names a colleague, the agreement that lapsed while the work continued.

Everything that leaves — the leadership brief, the board paper, the published service catalog, the rollup an umbrella receives — is **carved** from the master, never sent as the master. The `sensitivity:` field on each file is what makes carving mechanical rather than a judgment call made while tired, the night before a committee.

```
stack/  (master — everything)
  │
  ├─ public   ──▶ published report, website copy, the service catalog
  ├─ internal ──▶ leadership brief, board paper, umbrella rollup
  └─ restricted ─ never leaves the function
```

Functions lose trust, and occasionally break the law, because a file that was fine internally went out with one paragraph nobody re-read. Declaring sensitivity once, at the file level, when you are calm, is much safer than deciding it repeatedly, per document, under deadline pressure.

Where an umbrella layer exists, two of its rules are absolute in both modes: `restricted` never enters an umbrella artifact — not a rollup, not a brief, not a theme, not a signal — and a rollup inherits the strictest sensitivity of its inputs, so one `internal` source makes the whole rollup `internal`. The mode an organization chooses changes who can physically read what; it never changes these rules. [conventions.md](conventions.md) states them precisely; [umbrella.md](umbrella.md) shows them in operation.

## 6. The pulse is the only part that compounds

A knowledge base that is built once and never updated decays into a static report within a quarter. Every organization that has tried this discovers the same thing: without a named owner and a fixed rhythm, the base stops being true, and a base that is not true is worse than none, because people still quote it.

The rhythm here is the **cycle recap**: thirty minutes, one file, fixed shape, every cycle, forever. Unlike a startup — where weekly is the only defensible answer — a function picks its cadence in `stack/PROFILE.md`: weekly, fortnightly or monthly, whichever rhythm the work actually has. An admissions office in peak season and an audit office on an annual cycle do not share a heartbeat, and pretending they do is how recaps get skipped. The shape does not vary with the cadence: the numbers first — the always-on metric leading, whatever else is happening — then what moved, what did not, what you learned, commitments with numbers attached, and where you need help.

Three properties make it work:

**Fixed shape.** Same headings every cycle. Comparability is the whole point — you should be able to read six recaps in a row and see a trend without doing any work. This is also what makes recaps roll up: an umbrella comparing ten functions' recaps can only do so because they share a shape.

**It reads from the stack and writes back into it.** The recap prompt pulls current numbers out of `10-pulse/pulse.md` and pushes what changed back in. Doing the recap *is* the maintenance. There is no separate "update the knowledge base" chore, which is good, because that chore never gets done.

**It is honest about the bad cycles.** A recap where three of five metrics went sideways is more useful than one that finds something reassuring to say. The pattern that sinks functions is not a bad cycle; it is four bad cycles that each got narrated as "in hand," so that when the problem surfaces, the record shows months of reassurance and no warning.

## 7. Prepare before you gather

`startup-stack` assumes you have a folder of raw material on day one, because founders usually do — a deck, a spreadsheet, a plan. A function's starting condition is different: either almost nothing is written down in one place, or five systems and three filing cabinets hold far too much and nobody can say which part matters. Handing either situation a set of generic templates and saying "collect your documents" is how the project stalls in week one.

So `stack-kb` inverts the start. The first session costs the owner thirty minutes and zero documents. One prompt interviews them — what is this function, in your own words; whom does it serve; what is its operating cycle; what is the one number you must never lose sight of — and writes three things: `stack/PROFILE.md`, the configuration; the adapted skeleton, every section's epigraph and register labels rewritten in the function's own language with every value still `[TBD]`; and `_inbox/GATHER.md`, a checklist of the foundational documents for this function specifically, each item saying why it matters and where it usually lives. Then it stops. Nothing is invented. The stack sits prepared, not filled.

A stack that knows its shape before it holds data onboards its owner instead of overwhelming them. The same owner who would stall in front of ten empty templates will work through a list of fifteen named documents at their own pace, because every item on it already says which sections it fills. The gather list turns "digitize the office" — a project nobody starts — into a checklist, which is a thing people finish. And the items the owner cannot get are information too: an unticked box with a note saying why is the honest zero this whole method runs on.

Preparing shapes the container; bootstrapping fills it. Keeping those two jobs separate is what keeps the first week survivable.

---

## What the method deliberately does not do

**It does not run the function.** The AI builds structure; people do the work. Work orders still get closed, invoices still get paid, stakeholders still get answered by humans. The stack makes the compiling and the reporting cheap; it does not make the operating happen.

**It does not replace professional advice.** Several sections touch regulated ground — employment and personnel matters, contracts, audit, data retention. They exist to make sure you *ask* the right professional — legal, accounting, HR — the right question, with your facts already organized. They are not the answer.

**It does not make the reports matter.** A recap nobody reads and a leadership brief nobody acts on change nothing. The method makes the honest picture cheap to produce; leadership reading it, and being seen to act on it, is what makes it worth producing. If rollups go up for three months and nothing comes back down, that is an organizational finding the stack can reveal and cannot fix.

---

## About the examples

The worked examples throughout this repo are constructed. Where one resembles a real office, the resemblance is to a category, not to an organization: functions are generic, institutions are unnamed, and no figure in any example is a real organization's number. Nothing here is drawn from an identifiable engagement.

---

## Reading order

- [conventions.md](conventions.md) — the shared grammar: front matter, tags, citations, the index contract, naming — the compatibility contract of the family
- [shapes.md](shapes.md) — the three shapes, and migrating from a startup-stack or an institutional knowledge base
- [profiles.md](profiles.md) — authoring a function profile by hand
- [umbrella.md](umbrella.md) — running the umbrella: the two modes, the sovereignty rules, the operating cadence
- [safety.md](safety.md) — guardrails for giving an AI access to your files
