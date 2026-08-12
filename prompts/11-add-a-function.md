# Prompt 11 — Add a function

One function brought under the umbrella: its record created, its channel provisioned, and a clean handoff to the person who will own its stack.

**Run this once per function, as the umbrella owner,** after [`10-set-up-the-umbrella.md`](10-set-up-the-umbrella.md) has recorded the mode. Fifteen minutes — plus the conversation that finds the function's owner, which this prompt cannot have for you.

**Requires:** an umbrella configured by prompt 10 — mode and owner recorded in `umbrella/CONTEXT.md` — and, for the function being added: a working name, a slug, and ideally the named person who will own its stack and sit for the prompt-00 interview.

---

```
Read AGENTS.md first, then umbrella/CONTEXT.md and umbrella/INDEX.md.

You are bringing one function under this umbrella. What that means
depends on the mode recorded in umbrella/CONTEXT.md, so read the mode
before anything else. In both modes you create the umbrella's record of
the function and add it to the router. In neither mode do you prepare
the function's stack — that is prompt 00's job, run with the function's
owner, after this prompt finishes.

## Step 0 — Check the ground

Read the mode from the "How this umbrella runs" block in
umbrella/CONTEXT.md. If no mode is recorded, this umbrella is not set
up. Stop and say so: prompts/10-set-up-the-umbrella.md comes first.

Check umbrella/INDEX.md and umbrella/ for the function's slug. If a row
or an umbrella/<slug>/ folder already exists, this function has been
added before. Stop and say so — re-adding overwrites a record that may
already hold history.

## Step 1 — Ask, and wait

Four things. Do not proceed until all four are answered.

1. The function's working name and slug — lowercase, hyphenated, the
   same slug that will name its folders, its exchange channel and every
   subject: field that refers to it. If the function was listed at
   setup, use the slug already in umbrella/CONTEXT.md.
2. The function owner — one named person who will sit for the prompt-00
   interview and promote that stack's facts. Not a team, not an office.
   If the answer is "not decided yet", record
   [TBD — named owner, from the function] in the record body and say
   plainly that the handoff in Step 5 cannot happen until the person
   exists.
3. Who on the umbrella side keeps umbrella/<slug>/record.md — one named
   person, often the umbrella owner, who answers for what the record
   says about this function.
4. One line for the routing summary — what the function does, in
   whoever's words you have. If nothing is known yet,
   [TBD — one line from the function owner] is the honest entry.

## Step 2 — Create the umbrella record (both modes)

Copy umbrella/_function-template/ to umbrella/<slug>/ — record.md and
rollups/README.md.

Fill record.md front matter: subject: <slug>, owner: the named person
from Step 1.3, audience: umbrella-team, updated: today, status: draft,
confidence: low, and a summary: line written for routing — the one-liner
from Step 1.4 plus the state: "added YYYY-MM-DD, no rollup received
yet."

Fill "who runs it" with the function owner's name, or the [TBD] from
Step 1.2. Everything else in the record stays [TBD] — the record fills
from rollups, not from this conversation.

Leave the levels table unscored: every cell "—". Levels are scored from
the first real rollup, against umbrella/rubric.md, and never from an
intake conversation or a form. A level assigned at intake is a guess
wearing a number, and it anchors every score that follows it.

## Step 3 — Provision the channel (per mode)

SHARED-REPO mode:

- Copy the function kit — the pristine stack/ and _inbox/ templates —
  into functions/<slug>/, so the function's stack lives at
  functions/<slug>/stack/ and its inbox at functions/<slug>/_inbox/.
- Copy from a pristine source. If this repo's root stack/PROFILE.md
  already names a function, the root stack is in use as someone's
  working stack — say so and copy the kit from a fresh stack-kb clone
  instead.
- Change nothing inside the kit. Epigraphs, registers and the gather
  list are adapted by prompt 00, in the function's own words, not here.

FEDERATED mode:

- Create exchange/<slug>/from-function/ and
  exchange/<slug>/from-umbrella/. These folders are deliberately
  untracked (see .gitignore): they are the channel rollups and briefs
  travel through, not repository content.
- Ask me which real shared location the channel maps to — a shared
  drive, a folder the function can write to, whatever the org already
  runs — and record it in umbrella/<slug>/rollups/README.md. A channel
  that exists only on one laptop is not a channel.
- Do not create a stack anywhere in this repo. The function clones its
  own stack-kb copy — its master, sovereign, on its own access list —
  and deletes umbrella/ from it. This repo never holds that stack.

## Step 4 — Add it to the router

- umbrella/INDEX.md: add the function's row to the Functions table —
  slug, the record keeper as owner, updated: today, weakest section
  "—", next milestone [TBD — from the first rollup], the one-line
  summary. Add the function's column to the maturity matrix, every cell
  "—". Unscored is the correct state, and the matrix saying so is
  information.
- umbrella/CONTEXT.md: update the function's row in the functions list
  — status from expected to starting, the function owner's name.
- Update front matter (updated:, summary:) on both files in the same
  pass.

Show me the record and both updated files, and wait for my yes.

## Step 5 — Hand over

Report, addressed to the function owner, for whichever mode applies.

SHARED-REPO: your stack is at functions/<slug>/. Run
prompts/00-prepare-the-stack.md inside it — it interviews you and needs
no documents. When it asks for shape, answer part-of-umbrella
(shared-repo), slug <slug>, rollups to umbrella/<slug>/rollups/.

FEDERATED: clone stack-kb as your own repo. It is yours — the umbrella
never reads it. Delete umbrella/ from your clone, then run
prompts/00-prepare-the-stack.md. When it asks for shape, answer
part-of-umbrella (federated), slug <slug>, rollups to the
exchange/<slug>/from-function/ channel at the location recorded in Step
3. What you send through the channel is all the umbrella will ever hold
of your stack.

Both: the umbrella's record of this function stays unscored until its
first rollup arrives — prompt 12, run inside the function's stack, once
per cycle.

## Output

  umbrella/<slug>/record.md          created, front matter filled, unscored
  umbrella/<slug>/rollups/README.md  created; channel location recorded
  umbrella/INDEX.md                  Functions row and matrix column added
  umbrella/CONTEXT.md                functions list row updated

  shared-repo mode:  functions/<slug>/   the pristine kit
  federated mode:    exchange/<slug>/from-function/ and /from-umbrella/

Nothing inside any function's stack. If you find yourself editing a
file under functions/<slug>/stack/, stop — that stack belongs to its
owner, starting now.
```

---

## Notes

**The handoff is the point.** Everything this prompt creates is scaffolding; the function exists when its owner sits for [`00-prepare-the-stack.md`](00-prepare-the-stack.md) and answers the interview in their own words. A slug in the INDEX with nobody behind it is a row, not a function — do not add functions faster than you can find their owners.

**Unscored is not a defect.** The levels table and the matrix column start at "—" and stay there until the first rollup gives the umbrella something to score against [`umbrella/rubric.md`](../umbrella/rubric.md) — from the record, not the conversation. A column of dashes tells the truth: nothing has been received. A column of guessed twos tells a story, and the rubric never recovers from it.

**In federated mode, the clone really is theirs.** Do not keep a courtesy copy, do not ask for read access "just in case", do not peek at a path a colleague left open. The trust boundary is the reason the mode was chosen; the first time the umbrella crosses it, every function learns to send thinner rollups.

**Commit before and after.**

Next: the function owner runs [`00-prepare-the-stack.md`](00-prepare-the-stack.md) in their stack; rollups start arriving via [`12-function-rollup.md`](12-function-rollup.md); the first [`13-umbrella-scan.md`](13-umbrella-scan.md) makes sense once rollups exist.
