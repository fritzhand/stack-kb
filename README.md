# stack-kb

**A clone-and-own knowledge base for any function of any organization — prepared with you before it holds a single document.**

`stack-kb` is a markdown template you copy and fill in: one fixed spine of ten sections that works for a Finance office, an HR team, a Registrar, a lab, a communications unit, or a whole small organization — plus an optional umbrella layer that rolls many function stacks up into institutional intelligence. It is the generalized sibling of [startup-stack](https://github.com/fritzhand/startup-stack): same file grammar, same epistemics, same prompt-driven method, but the unit of adoption is a **function**, not a company.

> Every organization, function, person, metric and document used as an example in this repo is invented. Nothing here is drawn from any real organization's data.

## The problem this solves

Most functions carry their institutional knowledge in the heads of two people and in forty unrelated files. The budget lives in a spreadsheet only one person can navigate. The SOPs were written for an audit three years ago and never touched since. The obligations register does not exist; the obligations do. When the person who knows leaves, the function starts over. And every AI conversation about the function starts from zero — so every answer is generic, and the office pays for the model to re-read everything, every time.

Meanwhile the questions leadership asks are not exotic. They are the same ones, in the same order, for every function: *What exactly do you deliver, and to whom? What does it cost? What are you obligated to do, and when were you last audited? What do you depend on from other offices? What is the one number you watch?*

`stack-kb` makes those questions answerable from one place.

## The three loops

```
   PREPARE                    GATHER + BOOTSTRAP                PULSE
   ───────                    ──────────────────                ─────
   no documents needed        _inbox/ fills per GATHER.md       every cycle, one prompt
                              one prompt reads it all           reads the stack, reads
   an interview writes   ──▶  and fills the ten sections,  ──▶  what changed, and writes
   stack/PROFILE.md,          every claim tagged verified,      the recap: what moved,
   adapts the skeleton,       unverified, missing, or in        what did not, what we
   writes _inbox/GATHER.md    conflict                          learned, commitments
```

**Loop 1 — Prepare.** The first session needs zero documents. One prompt ([`prompts/00-prepare-the-stack.md`](prompts/00-prepare-the-stack.md)) interviews the function owner — what the function is, whom it serves, its operating cycle, its vocabulary — writes `stack/PROFILE.md`, adapts the skeleton so each section already speaks this function's language, and writes `_inbox/GATHER.md`: the exact list of documents to collect. Then it stops. Nothing is invented; the stack sits prepared, not filled.

**Loop 2 — Gather and bootstrap.** The owner fills `_inbox/` from the gather list — unsorted, uncleaned; sorting is the AI's job. Then [`prompts/01-bootstrap-the-stack.md`](prompts/01-bootstrap-the-stack.md) reads it all and fills the ten sections, tagging every fact `needs-verification` or `tbd` — never `source-of-truth`, which only the owner can set. The output is deliberately incomplete. A gap you can see is a task.

**Loop 3 — Pulse.** On the cadence the profile sets — weekly, fortnightly, monthly — one prompt produces a recap: what moved, what did not, what was learned, commitments with numbers, and the always-on metric first. That recap is the file the function sends its leadership or its umbrella — and the file the stack reads back next cycle. It is the only part of the system that compounds.

## The three shapes

One template serves three configurations. [docs/shapes.md](docs/shapes.md) has the detail; the choice takes five minutes.

**Shape A — one stack.** A single function, or a whole small org (the org *is* the function). Clone, delete `umbrella/`, run prompt 00.

**Shape B — many functions, one repo.** A shared-repo umbrella: functions live in `functions/<slug>/` inside one repository. The umbrella team can physically read everything, but umbrella artifacts still obey the carving rules. Right for small orgs, one operating team, high trust.

**Shape C — federated.** Each function clones its own sovereign copy. The umbrella org keeps `umbrella/` plus an `exchange/<slug>/` folder per function, and receives carved rollups — never a function's master. Right for large orgs, real trust boundaries (HR, Finance), unions of independent entities.

In every shape, roll-up works the same way:

```
   functions                              umbrella
   ─────────                              ────────
   finance/   stack/  ──  rollup  ──▶     INDEX.md    the maturity matrix, attention table
   hr/        stack/  ──  rollup  ──▶     signals.md  observations leadership could act on
   registrar/ stack/  ──  rollup  ──▶     themes.md   patterns across three or more functions
                                               │
              a rollup is carved:              ▼
              restricted never travels    leadership brief — every line cites its source
```

The adoption path for an institution: start with **one** function's stack, prove it, add the umbrella when the second function starts. Never boil the whole org on day one.

## Prepare first

`startup-stack` assumes you have a folder of raw material on day one. Most functions do not — or they have far too much, scattered across five systems, and no idea what matters. So `stack-kb` inverts the start: the stack learns its shape **before** it holds any data. The prepare session costs the owner half an hour of conversation and leaves behind a profile, an adapted skeleton, and a gather list written for this function specifically. A stack that knows its shape before it has data onboards its owner instead of overwhelming them. [docs/method.md](docs/method.md) treats this as the seventh idea of the method.

## The spine

Ten numbered sections, identical in every function stack. Never renumbered, never renamed — the constancy is what makes roll-up and cross-function comparison possible. What each section *means* for a given function is set in `stack/PROFILE.md`.

| # | Section | Covers |
| --- | --- | --- |
| 01 | [mandate](stack/01-mandate/mandate.md) | Why the function exists: charter in the owner's words, scope, position in the org, team, history |
| 02 | [stakeholders](stack/02-stakeholders/stakeholders.md) | Whom it serves: stakeholder register, what each needs, evidence, service levels, feedback |
| 03 | [services](stack/03-services/services.md) | What it delivers: catalog of services and programs, state of each, standards, what it does not do |
| 04 | [operations](stack/04-operations/operations.md) | How the work gets done: processes, SOPs, systems, vendors, capacity, the operating calendar |
| 05 | [resources](stack/05-resources/resources.md) | What it holds: facilities, equipment, systems-as-assets, data and records, who may use what |
| 06 | [money](stack/06-money/money.md) | Budget, cost structure, funding sources, spending authority, financial calendar, position |
| 07 | [compliance](stack/07-compliance/compliance.md) | Obligations: regulatory and policy register, audit calendar and findings, risks, retention duties |
| 08 | [interfaces](stack/08-interfaces/interfaces.md) | Dependencies: what it needs from other functions, what it provides to them, external partners |
| 09 | [portfolio](stack/09-portfolio/portfolio.md) | Track record: projects past and current, outputs produced, wins, failures and lessons |
| 10 | [pulse](stack/10-pulse/pulse.md) | Metrics and rhythm: 3–6 metrics, the always-on metric, commitments, append-only recap archive |

A function that genuinely has nothing for a section keeps the file at `status: tbd` with one line saying why. An empty section is information.

## What is in here

| Folder | What it is |
| --- | --- |
| [`stack/`](stack/) | **The templates.** `PROFILE.md` (the configuration prompt 00 writes), `INDEX.md` (the router an AI reads first), `CONTEXT.md` (the one-pager it reads next), and the ten spine sections. This *becomes* your knowledge base; you fill it in, you do not copy it out. |
| [`prompts/`](prompts/INDEX.md) | **The prompt library.** Function tier 00–07: prepare, bootstrap, refresh, gap scan, cycle recap, meeting-to-actions, adversarial review, carve-an-output. Umbrella tier 10–14: set up the umbrella, add a function, function rollup, umbrella scan, leadership brief. Each opens with a `Requires:` line and stops if what it needs is missing. |
| [`worksheets/`](worksheets/) | **The repeatable artifacts.** Function intake, cycle recap, SOP entry, decision record, and the signal format. |
| [`umbrella/`](umbrella/) | **Optional — for an org running many function stacks.** The router one level up, the maturity rubric, the signals register, the monthly theme scan, and a function template to copy. Delete it if you are a single function or a small org. See [docs/umbrella.md](docs/umbrella.md). |
| [`docs/`](docs/) | **The method.** [Why it works](docs/method.md), [the shared grammar](docs/conventions.md) precise enough for a sibling repo or tool to interoperate, [the three shapes and migration notes](docs/shapes.md), [running the umbrella](docs/umbrella.md), [authoring a profile by hand](docs/profiles.md), and [the safety rules](docs/safety.md) for giving an AI access to your files. |
| [`_inbox/`](_inbox/) | Where raw material lands before it is processed, and where `GATHER.md` — the gather list prompt 00 writes — lives. Git-ignored by default. |

## Family

| Project | Unit of adoption | Relationship |
| --- | --- | --- |
| [startup-stack](https://github.com/fritzhand/startup-stack) | One startup | The ancestor of the method: same grammar, same loops, written for a founder. If you are a startup, use it instead of this. |
| **stack-kb** (this repo) | One function, or a whole org | The generalization: any function's knowledge, plus the umbrella roll-up. |
| [open-innovation-stack](https://github.com/fritzhand/open-innovation-stack) | An ecosystem | The concept at ecosystem scale: self-owned records, shared conventions, permissioned roll-up across institutions. A proposal, not a template. |

## Where this stands, honestly

The file grammar, the tagging discipline, and the three loops are proven at company scale — `startup-stack` is running practice, not theory — and the same method has run inside one institution's operating team. That much is tested.

The umbrella layer at scale is not. Rolling thirty function stacks into one institutional picture is a **design** in this repository: the mechanics are specified, the sovereignty rules are written, the templates ship — but nobody has yet run it across thirty functions and reported back. If you do, the design will change from what you learn. Treat the function stack as proven, and the large umbrella as an instrumented experiment.

## Getting started

Read [QUICKSTART.md](QUICKSTART.md). The first session needs no documents at all — that is the point. Read [AGENTS.md](AGENTS.md) if you are an AI, or before you point one at this folder.

## License

Two licenses, split the way the sibling projects split them: scripts and machinery are [MIT](LICENSE); methodology prose, section templates, worksheets, prompts and docs are [CC BY 4.0](LICENSE-CONTENT.md). What you write into your own copy is yours, and running the method inside your organization obliges you to nothing. If you republish or redistribute the templates and docs themselves, CC BY 4.0 asks for attribution — [LICENSE-CONTENT.md](LICENSE-CONTENT.md) has a ready-made line.
