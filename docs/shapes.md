# The three shapes

One template, three configurations. The choice takes five minutes and is made once, at clone time — changing shape later is a migration, not a setting. This page describes each shape, how to set it up, and how to move an existing knowledge base in.

The short version: one stack for one function (or one small org); one repo for several functions under a shared-repo umbrella; a federation when each function must own its own repo. If you are not sure, you are Shape A. Everybody starts as Shape A.

---

## Shape A — one stack

**Who it is for.** A single function — a finance office, a registrar, a lab, a programme office — or a whole small organization treated as one function. If the org is small enough that one named person can own the whole picture, the org *is* the function, and this is your shape.

**The layout.**

```
my-function-stack/
├── AGENTS.md
├── stack/
│   ├── PROFILE.md          the configuration — prompt 00 writes this
│   ├── INDEX.md            the router
│   ├── CONTEXT.md          the one-pager
│   └── 01-mandate … 10-pulse
├── prompts/                00–07; the umbrella tier sits unused
├── worksheets/
└── _inbox/                 raw material + GATHER.md; git-ignored
```

**Setup.**

1. Clone, strip the git history, commit the empty state ([QUICKSTART.md](../QUICKSTART.md) Step 1 has the exact commands).
2. Delete `umbrella/`. It is for organizations running many stacks, and an unused umbrella folder invites someone to fill it.
3. Run [`prompts/00-prepare-the-stack.md`](../prompts/00-prepare-the-stack.md). Shape in `PROFILE.md`: `single-function` (or `whole-org`).
4. Gather against `_inbox/GATHER.md`, then run [`prompts/01-bootstrap-the-stack.md`](../prompts/01-bootstrap-the-stack.md).

**What to delete.** `umbrella/`. The umbrella prompts (10–14) may stay — each checks the ground before running and stops when there is no umbrella to serve — but deleting them too is fine if the clutter bothers you. Everything else stays.

## Shape B — many functions, one repo

**Who it is for.** A small organization putting several functions under one umbrella, with one operating team and high trust: the umbrella team can physically read every function's stack. One repo, one history, one backup. This is the shared-repo umbrella mode; the trade-offs against federated are argued in [umbrella.md](umbrella.md).

**The layout.**

```
org-stacks/
├── AGENTS.md
├── umbrella/               INDEX, CONTEXT, rubric, signals, themes,
│                           and _function-template/ (record + rollups)
├── functions/
│   ├── finance/            a full function kit: stack/ + _inbox/
│   ├── registrar/          another
│   └── <slug>/             one per function, added by prompt 11
├── stack/                  the pristine kit — the master prompt 11 copies
├── prompts/
├── worksheets/
└── _inbox/                 stays empty at root; each function has its own
```

**Setup.**

1. Clone, strip history, commit the empty state.
2. Keep `umbrella/`.
3. Run [`prompts/10-set-up-the-umbrella.md`](../prompts/10-set-up-the-umbrella.md) once. It records the mode (`shared-repo`), the umbrella owner, and the function list.
4. Run [`prompts/11-add-a-function.md`](../prompts/11-add-a-function.md) once per function. It copies the kit into `functions/<slug>/` and hands over to prompt 00, run *inside* that folder with that function's owner. Shape in each function's `PROFILE.md`: `part-of-umbrella (shared-repo)`.
5. Each function then lives its own loops — gather, bootstrap, recap — inside its own folder. Per cycle it runs [`prompts/04-cycle-recap.md`](../prompts/04-cycle-recap.md) then [`prompts/12-function-rollup.md`](../prompts/12-function-rollup.md); the rollup lands in place, where the umbrella reads it.

**What to delete.** Nothing. The root `stack/` is not a working stack in this shape — it is the pristine template prompt 11 copies for each new function. Do not fill it; a fact written into the master template is copied into every function added after it.

## Shape C — federated

**Who it is for.** Large organizations with real trust boundaries — HR and Finance hold material their colleagues must not be able to browse — and unions of independent entities rolling up to a shared body. Each function's stack is its own sovereign repo, on its own access list. The umbrella receives carved rollups and never holds any function's master.

**The layout.** Two kinds of clone.

Each function clones its own copy and sets it up exactly as Shape A:

```
finance-stack/              the function's sovereign repo
├── stack/                  its master; the umbrella never reads it
├── prompts/
└── _inbox/
```

The umbrella org clones once and keeps the umbrella side:

```
org-umbrella/
├── AGENTS.md
├── umbrella/               INDEX, CONTEXT, rubric, signals, themes,
│                           _function-template/, one record per function
├── exchange/               git-ignored; provisioned by prompt 11
│   └── <slug>/
│       ├── from-function/  carved rollups travel in
│       └── from-umbrella/  briefs and records travel back
└── prompts/
```

**Setup.**

1. Each function: Shape A setup in its own repo — clone, delete `umbrella/`, run prompt 00. Shape in `PROFILE.md`: `part-of-umbrella (federated)`, with the function's slug and the exchange path rollups go to.
2. The umbrella org: clone, keep `umbrella/`, run [`prompts/10-set-up-the-umbrella.md`](../prompts/10-set-up-the-umbrella.md) once (mode: `federated`).
3. Run [`prompts/11-add-a-function.md`](../prompts/11-add-a-function.md) per function. In this mode it provisions `exchange/<slug>/` and copies `umbrella/_function-template/` into a record for that function.
4. Rollups travel via [`prompts/12-function-rollup.md`](../prompts/12-function-rollup.md), run inside each function's own repo, per cycle. The carved package lands in `exchange/<slug>/from-function/` — by a shared folder, a push, or a human moving a file; the mechanism is deliberately dull. The umbrella's briefs and records travel back through `from-umbrella/`.

**What to delete.** In each function's repo: `umbrella/`, as in Shape A. In the umbrella org's repo: the root `stack/` and `_inbox/` are recommended deletions — the umbrella holds no function's stack, and an empty one at the root is an invitation to start holding one, which is exactly what this shape exists to prevent. Note that `exchange/` is git-ignored by default: what travels through it is carved deliverables, not repository content.

---

## The adoption path for an institution

Start with **one** function. Not the org chart, not a rollout plan, not a steering committee — one function whose owner is willing, one Shape A stack, one prepare interview, one bootstrap, four or five recap cycles. Prove that the stack answers real questions faster than the old way, in that function's own estimation.

Add the umbrella **when the second function starts**, not before. A one-function org does not need an umbrella; prompt 10 says so in its own preamble. When the second function's owner sits for the prepare interview, that is the moment to run prompt 10 and choose a mode — and the first function's working stack is the evidence that persuades the second owner to bother.

Never boil the whole org on day one. And a warning that deserves its own paragraph: **a method proven by a small team does not naively survive contact with hundreds of staff.** The function-stack loop is tested at the scale of one team that wanted it. An umbrella across thirty functions is a design, not a practice — the maintainers of this repo say so plainly in the [README](../README.md). At scale, the things that were free at small scale get expensive: owners who never asked for a stack, cadences that clash with real workloads, sensitivity boundaries that were obvious in a team of six and are contested in a division of six hundred. The profile mechanism exists precisely so each function adapts the template to itself — but adaptation takes a willing owner, and willingness does not roll out by memo. Grow function by function, at the speed at which owners volunteer, and treat each new function's first month as a pilot rather than a deployment.

---

## Lineage and migration

This repo is the generalized sibling of [startup-stack](https://github.com/fritzhand/startup-stack). Same file grammar, same tags, same loops — which means **a startup's stack IS a Shape A stack-kb with a different spine**. Migrating is mapping sections across, not rebuilding: the front matter survives, the tags travel with the facts, and the history moves untouched.

### From startup-stack

| startup-stack | stack-kb | Note |
| --- | --- | --- |
| 01-company | 01-mandate | Identity, entity, team, history — the company's mandate is "why this company exists" |
| 02-customer | 02-stakeholders | Customers are a startup's stakeholder register; the evidence discipline carries over unchanged |
| 03-market | 02-stakeholders + 08-interfaces | Market research is a startup lens, not a spine section. Demand and competitor evidence lands in 02; ecosystem and partner edges in 08 |
| 04-product | 03-services | The product is what the function delivers |
| 05-gtm | 02 + 03 | Channels and pipeline split: whom you reach belongs with the stakeholders, what you put in front of them with the services |
| 06-operations | 04-operations | Direct |
| 07-money | 06-money | Direct |
| 08-capital | 06-money | Investors and grants are funding sources. The data room's restricted-by-default discipline carries over into 06's sensitivity notes |
| 09-brand | 03-services | Public-facing standards live with the catalog — or keep a profile extension if brand is genuinely load-bearing for you |
| 10-pulse | 10-pulse | Unchanged. Move `recaps/` as it is — the append-only history is the most valuable thing you are carrying |

### From the institutional 9-section pattern

Several institutions independently converge on roughly the same nine sections for an operating team's knowledge base. If yours did, the mapping is:

| Institutional section | stack-kb |
| --- | --- |
| Organization | 01-mandate |
| Facilities | 05-resources |
| Funding | 06-money |
| Portfolio | 09-portfolio |
| Programs | 03-services |
| Finance | 06-money |
| Legal | 07-compliance |
| Partnerships | 08-interfaces |
| Operations | 04-operations |

Funding and Finance both land in `06-money` — one file, two topic blocks, which is where they always belonged. Note the two sections the 9-section pattern has no answer for: `02-stakeholders` and `10-pulse`. Most institutional KBs lack exactly these — a register of who the function serves and evidence of what they need, and a compounding cadence. Migrating is the moment to add both; they are the two sections most worth having.

### Migration notes, for either origin

- **Map, do not rewrite.** Move content block by block into the target section. Where one source section splits across two targets (03-market, 05-gtm), split it and leave a one-line pointer in each half's summary.
- **Tags and history travel.** A fact that was `[NEEDS VERIFICATION]` before the move is `[NEEDS VERIFICATION]` after it. Do not re-verify on migration, do not re-promote, do not touch past recaps. `[SOURCE OF TRUTH]` survives the move because the owner's confirmation was of the fact, not the filename.
- **Citations keep working.** `(src: ...)` references point at `_inbox/` files and dates, not at spine sections — move the inbox folder as-is and nothing breaks.
- **Then run the standard maintenance pass.** Update every moved file's front matter (`updated:`, `summary:`, and `section:` to its new home), rebuild `stack/INDEX.md`, and run [`prompts/00-prepare-the-stack.md`](../prompts/00-prepare-the-stack.md) against the moved content only if `PROFILE.md` does not exist yet — it will, correctly, refuse to re-prepare a stack that already has one.
- **Expect a few homeless facts.** Anything that fits no target section goes to the closest one with a `[TBD — confirm placement, from the owner]` note, not into a new eleventh section. The spine does not grow; that constancy is what the umbrella depends on.

---

## Where to go next

- [QUICKSTART.md](../QUICKSTART.md) — the first session, step by step
- [umbrella.md](umbrella.md) — running the umbrella: modes, sovereignty, cadence
- [profiles.md](profiles.md) — authoring a function profile by hand
- [conventions.md](conventions.md) — the shared grammar every shape speaks
