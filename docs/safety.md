# Safety — giving an AI access to your function's files

Handing an AI the keys to a function's records is powerful, and it is exactly where things go wrong. A function's stack routinely holds what a startup's never does: personnel detail, student or customer records, audit correspondence, material under statutory retention duties. Used with a few guardrails it is safe. Used carelessly, a file can be deleted for good — or leave the function and not come back.

Read this before you run the bootstrap prompt, and again before anything crosses a boundary.

---

## The four rules

### 1. Scope its access to this folder and nothing wider

Point the AI at the stack folder — not your Desktop, not the shared drive, not the department's document library. It can only see and touch what you let it into. If your tool offers a permission or allow-list, scope it here.

Start narrow and widen only as you build confidence. There is no upside to giving a tool access to the personnel drive so that it can write your operations section.

### 2. Commit before you let it write, and read the diffs

```bash
git init
git add -A && git commit -m "Before the AI touched anything"
```

Commit before every significant AI session. Afterwards:

```bash
git diff                 # exactly what changed
git checkout -- .        # throw it all away, if the run went badly
```

This is the single highest-value five minutes on this page. Everything else here reduces the chance of a bad outcome; this one makes a bad outcome recoverable. If `git` is genuinely not part of your office's life, copy the folder before each session, or keep it somewhere with real version history.

Read what the AI proposes before approving it. The dangerous moment is not week one, when you are attentive — it is week six, when approval has become muscle memory and you wave through a batch change because it was the ninth dialog in five minutes.

### 3. Set the guardrails before you widen the access

Most tools can be told what they may never do. Put the limits in place *before* granting more freedom:

- Never delete a file without explicit confirmation
- Never touch `_inbox/` — source material is read-only
- Never modify past recaps in `stack/10-pulse/recaps/`
- Never write outside the stack folder

[AGENTS.md](../AGENTS.md) states these as rules for the model. That is necessary but not sufficient — a rule in a prompt is a strong suggestion, not a permission boundary. Where your tool offers real file permissions or an allow/deny list, use them.

### 4. Treat `_inbox/` as read-only evidence

Raw material lands in `_inbox/`, gets extracted into `stack/`, and the originals stay put, untouched. They are the evidence behind every `(src: ...)` citation — when a number is challenged in eight months, in a meeting you are not in, the inbox is what settles it. The AI never edits an inbox file; neither do you. A source that has been tidied is no longer a source.

---

## `restricted` never leaves — and what the .gitignore actually does

`sensitivity: restricted` means the material never leaves the function's own machine or repo: personal data about named people, salaries, audit findings under privilege, anything held under a confidentiality obligation. It never enters a rollup, a brief, a theme, a signal, or any carved output — no exceptions, no summaries of it, no anonymized versions of it, in any shape and under either umbrella mode.

The repo's [.gitignore](../.gitignore) backs this with defaults:

| Pattern | What it keeps out of git |
| --- | --- |
| `_inbox/*` (except `README.md`, `GATHER.md`) | Raw material — budgets, personnel files, audit letters — never enters the repository history |
| `functions/*/_inbox/*` | The same rule for every function kit in a shared-repo umbrella |
| `exchange/` | Rollups and briefs are carved deliverables in transit, not repository content |
| `**/restricted/`, `*.restricted.md` | Anything you have deliberately marked restricted by path or name |

Understand precisely what this protects and what it does not:

- **Gitignore prevents publication, not reading.** An ignored file still sits on disk, and an AI scoped to the folder can still read it. The reading rules come from `sensitivity:` front matter and AGENTS.md, not from git.
- **Gitignore is not deletion.** Adding a pattern does nothing to files already tracked. Check what git actually holds: `git ls-files | grep -i restricted` should return nothing.
- **A deletion commit does not scrub history.** If a restricted file was ever committed, removing it in a later commit leaves every byte of it retrievable from history — and if the repo has ever been pushed, retrievable from every clone. Treat that file as having left the building: rewrite history if you must keep the repo, rotate or renegotiate what the file exposed, and fix the process that let it in. This is why the ignore patterns ship in the template rather than being added later.

## What to keep out of the folder entirely

Some material should not be in an AI-readable folder at all, regardless of tags and tools:

| Keep out | Why |
| --- | --- |
| Government ID numbers, passport scans, bank credentials | No upside; large downside |
| Personnel files, medical information, grievances, disciplinary records | Personal data with specific legal duties attached in most jurisdictions |
| Student, customer or service-user records at scale | If you must work with them, anonymize first — names become `Student A` |
| Material under privilege or a confidentiality obligation | Read the obligation. Some prohibit processing by third-party services outright |
| Anything a person or partner gave the function in confidence | Their decision, not yours |

If the AI needs to reason about sensitive material, give it the shape without the substance: *"a complaints register of 214 entries across four buildings, median resolution 9 days"* is enough to plan with and contains nobody's name.

## Writing about a named person

A function's stack, and especially an umbrella's records, will sometimes be about people: who owns what, how a handover went, an assessment of where a function's leadership stands. The rules:

**Write it as though they will read it.** In most jurisdictions they can ask to, and increasingly they do. This is not only compliance — a judgement you would not put in front of the person is usually a judgement you have not finished thinking about.

**Separate what happened from what you concluded.** Facts are cited and tagged as normal. A judgement is tagged `[ASSESSMENT — name, date]` — attributed to one person, dated, never merged with anyone else's, never promoted to fact, never aggregated into "reviewers felt." Two assessments that disagree both stand, side by side.

**Keep judgements only as long as they are useful.** Records of what a function did are ordinary organizational business, usually kept for years and rightly so. Somebody's read of a person is not — it goes stale fast and hardens as it travels. Set a retention period for `[ASSESSMENT]`s and a deletion trigger (the person leaves; the engagement ends), and honor it.

**Name who answers an access request** — one person, decided before the first note about anyone exists, written into `umbrella/CONTEXT.md` or the function's `stack/PROFILE.md`. "Who answers if someone asks what is held about them" is a question that will eventually be asked, and "we never decided" is the worst possible answer.

## The mechanical leak checks

Before anything crosses a boundary — a rollup into the exchange, a brief to leadership, a carved output to anyone — run the checks rather than trusting the process. They take seconds.

Nothing restricted in what is about to travel:

```bash
grep -rl "sensitivity: restricted" exchange/
```

That must return nothing — in either direction, `from-function/` or `from-umbrella/`. For a single artifact about to be sent by any other route, check the file itself and every file it was carved from:

```bash
grep -l "sensitivity: restricted" path/to/the-artifact.md
```

No audience mismatches — nothing addressed to the umbrella team sitting where a function will read it:

```bash
grep -rl "audience: umbrella-team" exchange/*/from-umbrella/
```

And nothing restricted ever committed, including in history:

```bash
git ls-files | grep -i restricted
git log --all --name-only --pretty=format: | sort -u | grep -i restricted
```

All four should return nothing. If any of them ever returns a file, the fix is not just to move the file — it is to find out how it got there, because a process that leaked once will leak again.

## The org's own obligations apply here

Personal data of staff, students, customers or service users follows the organization's own data-protection obligations, and the stack is not exempt from them. A knowledge base built by AI-processing HR exports or a student-records extract is a processing activity: it needs the same lawful basis, purpose limitation and retention discipline as any other system the org runs, and it falls under the same access-request procedures. The function's records-retention duties — the ones registered in its own `07-compliance` — apply to the stack itself.

Two practical implications. First, your organization almost certainly has a data-protection officer, records manager, or equivalent: a thirty-minute conversation with them *before* ingesting anything about people is far cheaper than the alternative. Second, check the terms of the AI account you use — organizational and enterprise tiers carry materially stronger data-handling commitments than consumer plans, and the difference matters more here than it does for a startup, because the data is about people who never chose this tool. This page is not legal advice and cannot be; it exists so that you ask the question inside your own org, where the answer actually lives.

---

## The default answer, plainly

When in doubt, the answer to "should this file leave the function" is **no** — until a named human, with the authority to say so, says yes. Not the AI, not a deadline, not the fact that the brief would read better with the number in it. Every rule on this page is a special case of that one, and it costs nothing to apply: the file stays put, someone is asked, and the answer is written down where the next person can find it.
