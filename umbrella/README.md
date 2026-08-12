# umbrella/

**Optional. If you are a single function or a small org, delete this folder.** It belongs to the other reader of this repo: an organization — a college, an agency, a company, a federation of independent offices — running the method across many functions at once and rolling their stacks up into one institutional picture.

The method is in [docs/umbrella.md](../docs/umbrella.md). This folder is the templates.

---

## The shape

```
umbrella/
├── INDEX.md               the router — one row per function, plus the maturity matrix
├── CONTEXT.md             the org one-pager
├── rubric.md              levels 1-5 per spine section, and what a low score routes to
├── signals.md             the signals register — observations leadership could act on
├── themes.md              cross-function patterns, monthly
└── <function-slug>/       one per function, copied from _function-template/
    ├── record.md          the living picture: stage, focus, levels, next milestone
    └── rollups/           what the function has sent, append-only
```

`_function-template/` is the thing you copy. Rename it to the function's slug — lowercase, hyphenated, the same slug used in every `subject:` field that refers to it and, in federated mode, on its exchange folder.

## The two modes

Chosen once, at setup, with [`prompts/10-set-up-the-umbrella.md`](../prompts/10-set-up-the-umbrella.md). The choice is about where the function stacks physically live.

| | Shared-repo | Federated |
| --- | --- | --- |
| Where a function's stack lives | `functions/<slug>/` in this repo | The function's own repo — its sovereign master |
| What the umbrella team can physically read | Everything | Only what functions send |
| How a rollup arrives | Prompt 12 writes it into `umbrella/<slug>/rollups/` directly | The function pushes to `exchange/<slug>/from-function/`; a human moves it in |
| How the umbrella sends things back | In place | `exchange/<slug>/from-umbrella/` |
| Coordination cost | Low — one repo, one history | Higher — every crossing is deliberate |
| Right for | Small orgs, one operating team, high trust | Large orgs, real trust boundaries (HR, Finance), unions of independent entities |

**The mode changes physical access. It does not change carving rules.** In shared-repo mode the umbrella team *can* read a function's `restricted` files; nothing the umbrella *produces* may contain them. Every umbrella artifact — record, theme, signal, brief — obeys the same carving rules in both modes.

## The sovereignty rules

Non-negotiable, in both modes. They are also in [AGENTS.md](../AGENTS.md), because the AI is bound by them too.

1. **The umbrella never edits a function's stack.** Not a typo, not a stale date. It asks the function.
2. **The umbrella never promotes a function's facts.** Only that function's owner promotes to `[SOURCE OF TRUTH]`.
3. **The umbrella never re-scores outside the quarterly pass**, and it scores from the record, not the conversation.
4. **`[ASSESSMENT]`s are never aggregated.** Each stays attributed to its author and its date.
5. **`restricted` never enters any umbrella artifact.** Not a rollup, not a brief, not a theme, not a signal. No summaries of it, no "anonymized" versions of it.
6. **A rollup inherits the strictest sensitivity of its inputs.** One `internal` source makes the whole rollup `internal`.
7. **Anything written about a person is written as though they will read it.**

## Adding a function

[`prompts/11-add-a-function.md`](../prompts/11-add-a-function.md) walks through it. The short version:

1. Copy `_function-template/` to `<function-slug>/`.
2. Fill in the front matter of `record.md`: `subject:`, `owner:` — one named person on the umbrella team — and a `summary:` line written for routing.
3. Add one row to [INDEX.md](INDEX.md).
4. Shared-repo mode: copy the function kit into `functions/<slug>/` and run [`prompts/00-prepare-the-stack.md`](../prompts/00-prepare-the-stack.md) inside it, with the function's owner. Federated mode: the function clones this repo as its own; the umbrella provisions `exchange/<slug>/` with `from-function/` and `from-umbrella/`.

Score the rubric after the first rollup arrives, not before. A level assigned from an org chart is a guess wearing a number.

## What this folder is not

It is not a copy of anybody's stack. A function's sections live in that function's stack — in federated mode the umbrella never holds a function's master at all, and in shared-repo mode this folder still holds only what the umbrella team wrote plus what the function sent.

And it is not a scoreboard that replaces judgement. The matrix and the rubric exist to route help and to name what to teach next, not to rank functions against each other. An umbrella that reads the numbers without reading the records will act on stale data with confidence, which is exactly the failure this method exists to prevent.
