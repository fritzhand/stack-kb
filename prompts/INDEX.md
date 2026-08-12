# Prompt library

Copy a prompt, paste it into an AI that can see this folder, answer what it asks. Each one reads only the files it needs and writes back into the stack.

They assume [`AGENTS.md`](../AGENTS.md) is loaded. If your tool does not pick it up automatically, paste it first — it carries the rules that stop the model inventing numbers.

Numbers in the *Reads* and *Writes* columns are `stack/` sections, not prompt numbers — `stack/04` is operations; prompt 04 is the cycle recap.

---

## Set up

| | Prompt | What it does | Reads | Writes |
| --- | --- | --- | --- | --- |
| 00 | [prepare-the-stack](00-prepare-the-stack.md) | Zero documents needed. Interviews the owner, writes `PROFILE.md`, adapts the skeleton to the function, writes the gather list. **Run this first, on day one.** | interview, or [worksheets/function-intake.md](../worksheets/function-intake.md) | `PROFILE.md`, section epigraphs and registers, `_inbox/GATHER.md` |
| 01 | [bootstrap-the-stack](01-bootstrap-the-stack.md) | Reads the gathered material, fills the sections per the profile, tags every claim, hands you a gap list. Needs a prepared stack and a non-empty inbox. | `_inbox/`, `PROFILE.md` | all of `stack/` |

## Maintain

| | Prompt | What it does | Reads | Writes |
| --- | --- | --- | --- | --- |
| 02 | [refresh-the-stack](02-refresh-the-stack.md) | Folds new material in without flattening your corrections — ADDS / CONFIRMS / CONFLICTS / SUPERSEDES, with an approval gate. | `_inbox/`, affected sections | changed sections |
| 03 | [gap-scan](03-gap-scan.md) | What is missing, unverified, stale or contradictory — ranked by how much it will hurt, against the profile's critical-gap lists. Audit-only. | all of `stack/` | `INDEX.md` only |

## The rhythm

| | Prompt | What it does | Reads | Writes |
| --- | --- | --- | --- | --- |
| 04 | [cycle-recap](04-cycle-recap.md) | **The pulse.** Thirty minutes, every cycle — weekly, fortnightly or monthly, per `PROFILE.md`. Writes the recap, updates the metrics, carves the shareable versions. | `PROFILE.md`, 10, last 4-6 recaps | `10-pulse/recaps/`, 10, touched sections |
| 05 | [meeting-to-actions](05-meeting-to-actions.md) | Transcript → summary, minutes, owned actions with dates, and stack updates routed by the section map. **Run after every meeting.** Works on an empty stack. | transcript, `CONTEXT.md`, `PROFILE.md` | `10-pulse/meetings/`, routed sections |

## Get told what is wrong

| | Prompt | What it does | Reads | Writes |
| --- | --- | --- | --- | --- |
| 06 | [adversarial-review](06-adversarial-review.md) | What an auditor, a review committee, your leadership, or a hostile budget meeting would attack — in order of damage, every attack citing the file that should answer it. **Uncomfortable on purpose.** | all of `stack/`, recent recaps | nothing — a report |

## Produce something

| | Prompt | What it does | Reads | Writes |
| --- | --- | --- | --- | --- |
| 07 | [carve-an-output](07-carve-an-output.md) | A named artifact for a named audience — briefing note, one-pager, annual-report section, budget justification. Public freely, internal on instruction, restricted never; exclusions stated. | `PROFILE.md`, `INDEX.md`, the sections the artifact needs | the artifact, one row in 09 |

## Run an umbrella

For an organization rolling many function stacks into one picture. **A single function working its own stack never needs the first three of these** — and only touches [12](12-function-rollup.md), which runs *inside* a function stack to send the rollup up. The method is in [docs/umbrella.md](../docs/umbrella.md).

| | Prompt | What it does | Reads | Writes |
| --- | --- | --- | --- | --- |
| 10 | [set-up-the-umbrella](10-set-up-the-umbrella.md) | Choose the mode — shared-repo or federated — with the trade-offs stated, write the umbrella skeletons, record the decision. | — | `umbrella/CONTEXT.md`, `umbrella/INDEX.md` |
| 11 | [add-a-function](11-add-a-function.md) | Bring one function under the umbrella: copy the kit (shared) or provision the exchange folder and record (federated), add the INDEX row. | `umbrella/INDEX.md` | `functions/<slug>/` or `exchange/<slug>/`, `record.md`, INDEX row |
| 12 | [function-rollup](12-function-rollup.md) | Runs inside a **function** stack. Carves the rollup package — context summary, status block, latest recap, surfaced signals — excludes restricted, states exclusions, delivers per the profile's shape. | `CONTEXT.md`, `INDEX.md`, latest recap, signals | the rollup package |
| 13 | [umbrella-scan](13-umbrella-scan.md) | Monthly. Reads every record and received rollup — never a function's raw sections in federated mode, never restricted anywhere — fills the themes, updates the matrix from recorded levels, drafts candidate signals for human review. | every `record.md`, received rollups | `umbrella/themes.md`, matrix, candidate signals |
| 14 | [leadership-brief](14-leadership-brief.md) | Top signals, matrix movement and attention items into a one-page brief for a named audience. Every line cites; carving rules apply. | `umbrella/signals.md`, `umbrella/INDEX.md`, records | the brief |

---

## Suggested cadence

**Once** — `00` to prepare the stack, then gather, then `01` to bootstrap. Correct `CONTEXT.md` by hand before anything else runs.

**Per cycle** — `04`, at the cadence `PROFILE.md` sets. Under an umbrella, `12` right after it.

**After every meeting** — `05`. Ten minutes.

**Monthly** — `02` to fold in new material.

**Quarterly** — `03` gap scan.

**Before any review, audit, or budget defense** — `06`, then fix what it finds. Then `07` for whatever the room needs on paper.

**On demand** — `07`, whenever something has to leave the function.

**If you run the umbrella** — `10` once per org; `11` per function added; `13` monthly; `14` monthly, or before leadership meetings. `12` is the one the functions run, per cycle, on their side.

---

## Using them well

**Answer the questions.** These prompts stop and ask rather than assuming. That is the feature. A ten-second answer from you beats an assumption that propagates into six documents.

**Do not skip steps.** The sequence inside each prompt is the sequence a practitioner uses. Jumping to the output produces something confident and unfounded.

**Correct the output.** The AI drafts; the function owner validates. Nothing it writes is true because it wrote it.

**Commit before and after.**

```bash
git add -A && git commit -m "before: cycle recap"
# run the prompt
git diff                 # see exactly what changed
git add -A && git commit -m "10-pulse: recap for cycle ending 2026-08-12"
```

## Writing your own

Every prompt in here follows the same shape, and yours should too:

1. **A `**Requires:**` line outside the fence** — what must already be true before this is worth pasting. For the human holding the mouse.
2. **A minimal, named reading set** — the fence opens "Read AGENTS.md first, then <the files this task needs>." Never "read the stack"; the router exists so nothing has to.
3. **`## Step 0 — Check the ground`** — open the named files, check they hold content rather than `[TBD]`, and state what happens if they do not. Calibrate the tolerance to the cost of proceeding wrongly: prompt 05 carries on happily against an empty stack, because that is how a stack starts to fill; prompt 04 refuses to run without metrics, because a recap without them is a diary entry; prompt 06 refuses against a half-empty stack, because attacking blank files wastes an afternoon; prompt 07 refuses without a named audience, because the audience is what the sensitivity rules key on.
4. **Ask before assuming** — the questions it must put to the owner rather than guess, with an explicit wait.
5. **The work** — numbered steps, in the order a practitioner would do them.
6. **An explicit write-back** — exactly which files change, including front matter and `INDEX.md` rows. A prompt that reads without declaring what it writes leaves the maintenance to a chore that never happens.
7. **Post-fence notes** — the habit, the trap, the reason, written for the human after the paste.

**Do not restate `AGENTS.md` inside the fence.** Every prompt opens by loading it, so repeating the tag table, the citation format or the no-invented-numbers rule spends context on something already in the window. Keep what encodes *this* prompt's file paths, output shape, and any judgement a model would get wrong left to itself — the gap scan's "rank by damage if left open, not by ease of closing" is exactly the kind of line worth its words.
