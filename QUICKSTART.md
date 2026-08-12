# Quickstart — your first session

The goal of your first session is a **prepared stack, not a filled one**. A profile that says what this function is, a skeleton that already speaks its language, and a gather list that tells you exactly what to collect. No documents are needed today. That is the point.

If you try to fill the stack today you will not finish it, and you will conclude the method does not work. It works. It just does not work in one sitting — and it does not start with data. It starts with a conversation.

---

## What you need before you start

**A paid AI subscription.** Free tiers cannot do this. The work is long-context and file-heavy, and it will exhaust a free allowance quickly. Budget for a paid plan on the order of a normal monthly software subscription — the exact figure depends on the provider and tier, so check before you rely on it.

**A tool that can see your files.** A chat window in a browser is not enough — you need the AI working on top of a folder on your computer. The Claude desktop app, Claude Code, ChatGPT's Codex app, Cursor, or any equivalent file-aware tool works.

**A named function owner.** One person who owns this stack, answers the prepare interview, and is the only one who promotes facts to source-of-truth. A committee cannot own a stack.

**Thirty minutes of reading first.** [docs/safety.md](docs/safety.md). Handing an AI write access to your function's files is powerful and it is exactly where things go wrong. Read it before Step 2.

What you do **not** need today: a folder of raw material. Gathering comes after preparing, and it goes much better with a list in hand.

---

## Step 1 — Take a copy (5 min)

```bash
git clone https://github.com/fritzhand/stack-kb my-function-stack && \
  cd my-function-stack && \
  rm -rf .git && git init && \
  git add -A && git commit -m "Empty stack"
```

The commands are chained with `&&` so that if the clone fails, nothing after it runs — in particular `rm -rf .git` never fires in the wrong directory. Committing the empty state first means you can always see what the AI changed.

If `git` is not part of your life, downloading the ZIP and unzipping it to your Desktop is genuinely fine. You lose the ability to undo a bad AI edit cleanly, so back the folder up before Step 2.

One folder in the copy may not belong to you: `umbrella/` is for an organization running many function stacks. If you are a single function or a small org, delete it — [docs/shapes.md](docs/shapes.md) explains the three shapes if you are not sure which you are.

```bash
rm -rf umbrella
```

## Step 2 — Prepare (30–45 min of conversation, zero documents)

Point your AI at this folder — *this folder only*. If the tool offers a permission or allow-list, scope it here and nothing wider. Then paste [`prompts/00-prepare-the-stack.md`](prompts/00-prepare-the-stack.md) as your message.

It will interview the function owner. Expect questions like: what is this function, in your own words? Whom does it serve? Where does it sit in the org — who does it report to, what governs it? What is its operating cycle — weekly ops, an annual audit rhythm, a peak season? What words do you use for your work, and which do you avoid? What is the one number you must never lose sight of?

Answer in your own words. Short answers are fine. "I don't know yet" is fine.

When the interview ends, it writes three things and stops:

1. **`stack/PROFILE.md`** — the function profile: what each spine section means for *this* function, your cadence, your always-on metric, your critical-gap checklists.
2. **The adapted skeleton** — each section file's epigraph and register labels rewritten in your function's language. Every value stays `[TBD]`. Nothing is invented.
3. **`_inbox/GATHER.md`** — the checklist of foundational documents for this function specifically: which files, from which systems, from whom.

If you would rather think before talking, fill [`worksheets/function-intake.md`](worksheets/function-intake.md) first and hand it to the prompt — it reads a filled worksheet instead of interviewing.

Commit:

```bash
git add -A && git commit -m "Stack prepared — profile written, skeleton adapted"
```

**You can stop here today.** The stack knows its shape. The gather list knows what it is waiting for.

## Step 3 — Gather (when you are ready)

Open `_inbox/GATHER.md` and collect what it names into `_inbox/`. Budget documents, the org chart, SOPs, the audit report, service catalogs, meeting minutes, that spreadsheet only one person understands — whatever the list says matters for your function.

Do not sort it. Do not clean it. Do not rename files into a tidy scheme. **Sorting is the AI's job.** An unsorted inbox with the right material in it beats a curated inbox three weeks late.

Two things worth doing while you gather: if a chart inside a PDF or slide deck matters, export it as an image and drop the image in alongside — text extraction reads the words around a graph and misses the numbers in it. And prefer plain text where it is already free: `.md` and `.txt` are lighter for the AI than `.docx` and `.pdf`, but do not spend an hour converting things.

Check items off the gather list as they land. Items you cannot get are information too — leave them unchecked with a note saying why.

## Step 4 — Bootstrap (20 min of AI time, 0 of yours)

Paste [`prompts/01-bootstrap-the-stack.md`](prompts/01-bootstrap-the-stack.md). It requires a prepared stack and a non-empty inbox — it will stop and say so if either is missing.

It will:

1. Read everything in `_inbox/`, guided by the profile
2. Write `stack/CONTEXT.md` — the one page that describes your function
3. Fill the ten `stack/` sections from what it found
4. Tag every claim `needs-verification` or `tbd` — never `source-of-truth`, which only the owner can set
5. Write `stack/INDEX.md` — the router that makes the whole thing cheap to use
6. Hand you a gap report, ranked against the profile's critical-gap checklists

Watch what it does. Read what it proposes before approving it. This is not a moment to click through.

## Step 5 — Correct (15 min today, more later)

Open `stack/CONTEXT.md` first. It is one page. Read every line.

The AI will have got things wrong. Not slightly wrong — confidently, specifically wrong, in your own voice, with a plausible number attached. This is normal and it is why the status tags exist.

Today, fix only `CONTEXT.md`. Promote to `source-of-truth` only the lines you have personally confirmed. Leave everything else tagged.

Then commit:

```bash
git add -A && git commit -m "Stack v0.1 — bootstrapped and context page corrected"
```

**You are done.** You now have a working knowledge base. It is partly right, and it knows which part.

---

## What comes next, and in what order

| When | Do this | Prompt |
| --- | --- | --- |
| This week | Find out what is missing and how bad the gaps are | [`03-gap-scan.md`](prompts/03-gap-scan.md) |
| This week | Correct the two or three sections that matter most for what the function is doing right now | — |
| First cycle | First recap, on the cadence the profile set. Establish the rhythm before you have anything impressive to report. | [`04-cycle-recap.md`](prompts/04-cycle-recap.md) |
| Ongoing | Every meeting transcript goes through this and lands back in the stack | [`05-meeting-to-actions.md`](prompts/05-meeting-to-actions.md) |
| New material | Fold new inbox documents in without overwriting what is confirmed | [`02-refresh-the-stack.md`](prompts/02-refresh-the-stack.md) |
| Before any audit, committee, or leadership review | The adversarial pass — what a reviewer will attack, in order | [`06-adversarial-review.md`](prompts/06-adversarial-review.md) |

If you are setting up an umbrella over several functions, that path starts at [`prompts/10-set-up-the-umbrella.md`](prompts/10-set-up-the-umbrella.md) and is described in [docs/umbrella.md](docs/umbrella.md).

---

## Six ways people get this wrong

**Trying to bootstrap before preparing.** Prompt 01 on an unprepared stack produces a generic knowledge base about a generic office. The profile is what makes the sections mean something for *your* function. Run 00 first. It costs half an hour.

**Skipping the prepare step and drowning the owner.** Dumping five years of files into `_inbox/` and asking the AI to make sense of it overwhelms the person who has to correct the result. The gather list exists so the owner collects the thirty documents that matter, not the three thousand that exist.

**Trying to finish it.** The stack is a living document. `needs-verification` tags are not debt; they are the map of what the function does not yet know about itself. Owners who treat the stack as a document to complete abandon it within a month.

**Letting the AI invent numbers.** If the model produces a budget figure, a headcount, or a utilization rate that did not come from a file in `_inbox/` or from the owner's mouth, it is a guess wearing a number's clothes. Every number must be traceable to a source or marked `tbd`. The prompts enforce this; do not override them.

**Building the report first.** A leadership brief built on an uncorrected stack is a very fast way to produce a very confident wrong document — and this audience checks. Correct the stack. Then carve the output; it takes an hour.

**Skipping the pulse.** The recap feels like overhead in the first cycle, when nothing has happened. It is the only part of this system that compounds. Do it in cycle one precisely *because* nothing has happened — the discipline is what you are building, not the report.

---

Next: [docs/method.md](docs/method.md) — why this works, in enough detail that you could rebuild it from scratch.
