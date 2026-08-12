# Prompt 00 — Prepare the stack

**Run this once, before anything else.** It shapes a blank clone into a stack that fits your function — before you gather a single document.

This is the prompt that makes stack-kb different from a folder of templates. You do not start by collecting files. You start by telling the stack what it is for, and it configures itself around your answers: the profile, the section epigraphs, the register labels, the gather list. Then it stops. Nothing gets filled in. The stack sits prepared, and you gather at your own pace against a list that was written for your function specifically.

Expect 30–45 minutes, most of it you answering questions.

**Requires:** nothing but your time. No documents, no inbox, no preparation. This is the only prompt in the library designed to run against a completely empty repo — writing the configuration is its job. If you would rather write than talk, fill in [`worksheets/function-intake.md`](../worksheets/function-intake.md) first and the interview shrinks to whatever it left open.

---

```
Read AGENTS.md first, then stack/PROFILE.md, stack/INDEX.md and _inbox/GATHER.md.

## What you are doing

You are preparing a fresh stack-kb clone for one specific function of one
specific organization. You will interview the owner, write stack/PROFILE.md
from their answers, adapt the section skeleton to fit, and rewrite the gather
list. You will not fill in a single fact. Every value in every section stays
[TBD] when you are done — a prepared stack is a shaped container, not a
filled one.

## Step 0 — Check the ground

Open stack/PROFILE.md.

If its fields are still [TBD] — no function name, no section map — this is a
fresh stack. Proceed.

If PROFILE.md already names a function and carries a filled section map, this
stack has been prepared before. Stop and say so. If the owner has new material
to fold in, prompts/02-refresh-the-stack.md is the prompt for that. If they
genuinely want to re-prepare — the function changed shape, or the first
interview went wrong — they may re-run this, but warn them first: Step 3
rewrites epigraphs and register labels across all ten sections, and on a
stack that already holds content that is surgery, not setup. Get an explicit
"yes, re-prepare" before touching anything, and tell them to commit first.

## Step 1 — Interview the owner

First, offer the shortcut: if the owner has filled worksheets/function-intake.md,
ask them to say so. Read it, then ask ONLY the questions it leaves open.

Otherwise interview them directly. Ask a few questions at a time and wait for
answers before the next round — a wall of fifteen questions gets skimmed, and
skimmed answers make a generic profile, which defeats the point.

Round 1 — what this is and where it sits:
- What is this function? Give me its mandate in your own words — a sentence
  or two, the way you would say it out loud to a new hire.
- Where does it sit? Who does it report to, and what governs it — a statute,
  a policy, a board, a dean, a director?
- Which shape is this stack? A single function; a whole small org; or one
  function under an umbrella. If umbrella: shared-repo or federated, what is
  the function's slug, and where do rollups go?

Round 2 — who it serves and when it moves:
- Who does the function serve? Internal and external — name the groups.
- What is the operating cycle? Weekly rhythm, monthly, annual? What are the
  fixed points of the year — budget close, audit, peak season, enrollment,
  reporting deadlines?
- What recap cadence fits: weekly, fortnightly or monthly? And after how many
  days should an unreviewed file be treated as suspect? (Default 90;
  annual-cycle functions often set 180.)

Round 3 — the sharp questions:
- What is the one number this function must never lose sight of? The one
  that, if it goes wrong quietly, everything else is decoration.
- What is the function on the hook for right now — commitments made,
  deliverables owed, deadlines standing?
- Three lists, in your own words: what could you not OPERATE without knowing?
  What could you not ANSWER TO OVERSIGHT without — the things an auditor, a
  board or your boss will ask for? What will HURT LATER if nobody writes it
  down now?

Round 4 — words and secrets:
- What vocabulary does this function use? And which terms do you avoid, or
  get called by outsiders that are wrong for you?
- What do you treat as most sensitive — the material that is restricted by
  default and must never leave this stack?

Record answers in the owner's words. Do not polish, do not translate into
management language. "We keep the buildings running and the complaints
answered" is a better mandate line than anything you could improve it into.

## Step 2 — Write stack/PROFILE.md

Fill every field of the profile from the interview:

1. What this stack is — function name, org, the mandate sentence verbatim,
   the named owner (the person who promotes to source-of-truth).
2. Shape — single-function | whole-org | part-of-umbrella (shared-repo) |
   part-of-umbrella (federated), plus slug and rollup destination if under
   an umbrella.
3. Cadence — recap cycle, staleness-days, the year's fixed points.
4. The always-on metric — named, with the owner's reason why.
5. Section map — the 10-row table: each spine section, what it means for
   THIS function, and what lives there first. Propose interpretations from
   the interview; where the owner said nothing that maps to a section, say
   what the section usually holds and ask rather than guess.
6. Critical-gap checklists — draft CANNOT OPERATE WITHOUT, CANNOT ANSWER TO
   OVERSIGHT WITHOUT and WILL HURT LATER directly from the Round 3 answers.
   These are drafts of the owner's judgement, not yours: mark each list
   [NEEDS VERIFICATION] so the owner confirms them before the gap scan
   treats them as the standard.
7. Vocabulary — terms used, terms avoided, from Round 4.
8. Sensitivity defaults — what is restricted by default, from Round 4.

Anything the interview did not cover gets [TBD — what is needed, from where],
not a plausible guess about what functions like this usually do.

Set front matter: owner (the named person), updated (today), status: draft,
confidence: low, and a summary line written for routing.

Stop and show me PROFILE.md. Wait for corrections before touching the
skeleton — everything in Steps 3 and 4 is derived from it, so an error here
propagates into eleven files.

## Step 3 — Adapt the skeleton in place

Work through stack/01-mandate/mandate.md to stack/10-pulse/pulse.md in
order, using the corrected section map. For each file:

- Rewrite the blockquote epigraph at the top so it names the failure mode
  this section prevents FOR THIS FUNCTION, in the function's vocabulary. A
  registrar's 04-operations fails differently from a lab's.
- Rewrite register row labels and column headers to fit what the section
  map says lives there. Keep exactly one seeded example row per register,
  and keep every value in it [TBD].
- Add NO facts. No names, no numbers, no dates, nothing from your general
  knowledge of how such functions work. If the interview surfaced a fact
  worth keeping, it belongs in PROFILE.md or in GATHER.md as a thing to
  collect evidence for — not in a section file. Preparing shapes the
  container; bootstrapping fills it.
- Update the file's front matter in the same pass: updated (today),
  status stays tbd, and a summary line like "Prepared for <function>:
  <what will live here>. No content yet — awaiting bootstrap."
- Update the file's row in stack/INDEX.md in the same pass.

Then seed stack/CONTEXT.md's "Words we use, and words we don't" ledger from
the Round 4 vocabulary. Leave every factual field in CONTEXT.md at [TBD].

## Step 4 — Rewrite the gather list

Replace the template content of _inbox/GATHER.md with a gather list for
this function, drawn from the interview and the section map. For each item:

- What it is (the document, export or record)
- Why it matters — which section it feeds and what stays [TBD] without it
- Where it usually lives — the system, the person, the shared drive, the
  filing cabinet; use what the owner told you about their systems, and mark
  a guess as a guess

Order the list by yield: the items that fill the most sections first.
Keep it honest — ten to twenty items an owner can actually collect, not
fifty that guarantee they never start. Note at the top: partial gathering
is fine; bootstrap runs on whatever is in the inbox and marks the rest.

## Step 5 — Stop and hand over

Do not gather. Do not fill anything. Report to the owner:

- PROFILE.md is written from your answers — read it once more and correct
  anything that is not in your words, especially the three critical-gap
  lists, which are still [NEEDS VERIFICATION] until you confirm them.
- The ten sections are shaped for your function and deliberately empty.
  Every [TBD] is a question the stack is waiting to have answered with
  evidence, not a defect.
- _inbox/GATHER.md holds your gather list. There is no pressure to collect
  anything today — the stack keeps.
- When the inbox has material, run prompts/01-bootstrap-the-stack.md. It
  reads the profile you just approved and fills the sections from evidence
  only.
```

---

## After it finishes

1. **Read `stack/PROFILE.md` line by line.** It is either your function in your words, or it is wrong. The section map and the three critical-gap lists deserve the closest read — the gap scan will hold the stack to those lists forever after.
2. **Do not feel behind.** An empty prepared stack is the intended state, not a failure to launch. Gathering against a named list, at your pace, is the design.

Why prepare before you gather: a stack that knows its shape before it has data onboards its owner instead of overwhelming them. Handed ten generic templates and told "collect your documents," most owners stall — they cannot see what the stack wants or why. Handed a profile in their own words and a gather list where every item says why it matters and where it usually lives, the same owners collect half of it in a week. The interview costs 40 minutes once and pays for itself the first time you open GATHER.md instead of staring at an empty folder.

**Commit before and after.**

```bash
git add -A && git commit -m "before prepare"
# run the prompt
git add -A && git commit -m "Stack prepared for <function> — profile, skeleton, gather list"
```

Next: gather what [`_inbox/GATHER.md`](../_inbox/GATHER.md) asks for, then [`01-bootstrap-the-stack.md`](01-bootstrap-the-stack.md).
