# Prompt 05 — Meeting to actions

Transcript in → summary, minutes, owned action items with dates, and stack updates out.

**Run after every meeting that matters.** Ten minutes. It is the habit that turns a knowledge base from a snapshot into a living thing, and it is the single highest-return process in this repo.

**Requires:** a transcript or notes, and nothing else. This is one of the few prompts that works on an empty stack — it is how a stack starts to fill.

---

```
Read AGENTS.md first, then stack/PROFILE.md and stack/CONTEXT.md.

I am giving you a transcript or notes from a meeting. Produce a structured
record and update the stack.

## Step 0 — Check the ground

If I have not given you a transcript or notes, ask for them and stop. If
PROFILE.md or CONTEXT.md is still empty, carry on anyway — say so, and
write the record without assuming anything about the function. The section
map in PROFILE.md, when it exists, decides where facts land; without it,
use the default routing below.

## Step 1 — Establish the basics

From the transcript, or by asking me:

- Date, time, duration
- Who was there, and their role relative to this function
- What kind of meeting: stakeholder or service user / vendor or supplier /
  leadership or oversight / partner function / auditor or regulator / team
- What it was for

## Step 2 — Summary

Six to ten bullets. What was actually discussed, in plain language. Written
so that someone who was not there understands the substance, not just the
topics.

Not "we discussed the maintenance backlog." Rather: "The dean's office said
the lab bookings backlog is now raising complaints from two departments and
asked for a clearance date by Friday."

## Step 3 — Minutes

Structured, in this order:

  DECISIONS AND AGREEMENTS
  What was actually agreed. Distinguish firmly between a decision and a
  discussion — most meetings produce far fewer decisions than they feel
  like they did.

  NEW INFORMATION
  Facts learned that were not previously in the stack. Prices, names,
  deadlines, capacities, obligations, complaints, headcounts.

  RISKS AND CONCERNS RAISED
  By anyone in the room.

  OPEN QUESTIONS
  What was raised and not resolved.

## Step 4 — Action items

A table. Every item needs an owner and a date. Not "soon," not "next
cycle" — a date.

| # | Action | Owner | Due | Depends on |

Rules:
- If a date was not agreed in the meeting, propose one and mark it as
  proposed
- If an owner was not named, mark it [OWNER TBD] and flag it — an action
  without an owner does not happen
- Split anything vague into concrete steps. "Sort out the compliance
  filing" becomes three actions with three owners.
- Include actions for the other party too, not just for us

## Step 5 — Extract by meeting type

Only the branch that matches applies. The verbatim instructions are not
stylistic — a paraphrased complaint is a lost complaint. Route each fact
to the section PROFILE.md's section map names for it; the arrows below
are the defaults when the map is silent.

STAKEHOLDER OR SERVICE-USER MEETING
- What they need, in their exact words
- What they do today when the function cannot serve them, and what that
  costs them
- Complaints or expectations raised — verbatim
- Any service-level promise made or implied
- Did they commit to anything? A pilot, a date, a next meeting?
→ stack/02-stakeholders/stakeholders.md, including the feedback and
  complaints log

VENDOR OR SUPPLIER MEETING
- Prices quoted, at what volumes
- Lead times, minimum orders, payment terms, renewal dates
- What is committed versus discussed
- Anything promised verbally that needs to be in writing
→ stack/04-operations/operations.md, stack/06-money/money.md

LEADERSHIP OR OVERSIGHT MEETING
- What they asked for, and by when
- Questions the function could not answer from the record — each one is
  a gap to log where the answer should live
- Anything said about budget, mandate or headcount
- What was committed to before the next meeting
→ relevant sections, plus commitments into stack/10-pulse/pulse.md

PARTNER FUNCTION MEETING
- What we need from them, what they need from us — with dates
- Any agreement on handoffs, data, or service levels
- Anything requiring a written agreement between functions
→ stack/08-interfaces/interfaces.md, the depends-on and provides-to
  registers

AUDITOR OR REGULATOR MEETING
- What they asked to see, and whether the record could produce it
- Findings or concerns stated — verbatim
- Deadlines set, and the evidence each one requires
→ stack/07-compliance/compliance.md; note that audit findings may be
  restricted — check PROFILE.md's sensitivity defaults before writing

TEAM MEETING
- Decisions about how the work gets done — process, tools, cover
- Capacity problems or single-person dependencies mentioned in passing;
  these are the most valuable thing in a team transcript
- Commitments made between team members
→ stack/04-operations/operations.md, plus commitments into
  stack/10-pulse/pulse.md

## Step 6 — Update the stack

Write the new information into the right sections, citing each as
(src: meeting with X, YYYY-MM-DD). Where it contradicts what is already
there, mark [CONFLICT] and show both — never silently overwrite.

Tell me exactly which files you changed and what you added.

## Step 7 — Anything that needs paper

Flag explicitly if the meeting produced anything that should be in writing
and is not:

- A vendor commitment on price, volume, term or exclusivity
- A service-level promise made to a stakeholder
- A handoff or data-sharing arrangement with another function
- Anything an auditor would later ask to see documented
- A promise from leadership — budget, headcount, cover — worth holding
  someone to

A verbal agreement is a future dispute with a good mood attached. Say so.

## Step 8 — The follow-up

Draft the follow-up message to send to the other party: thanks, the agreed
actions with owners and dates, the next step. Short. Send it within 24
hours — it confirms the record while everyone still remembers, and it
makes the commitments real.

## Output

Save the record to stack/10-pulse/meetings/ as YYYY-MM-DD-meeting-<who>.md
(create the folder if it does not exist). Leave the original transcript in
_inbox/ untouched — _inbox/ is read-only evidence and nothing writes to
it. Then apply the stack updates.
```

---

## Notes

**Record your meetings.** With consent, obviously. A transcript in `_inbox/` is worth ten remembered summaries, and it is what lets an AI find the pattern across twenty conversations that you could not hold in your head.

**Ten minutes after the meeting, every time.** This is the habit. It does three things at once: makes what was agreed durable rather than half-remembered, creates a shared record both sides can point at, and means the next meeting opens on "you committed to a clearance date by Friday — what is it?" rather than "remind me where we got to."

**Step 7 catches the expensive ones.** Most vendor disputes, inter-office standoffs and audit surprises start as a warm conversation nobody wrote down.

**The oversight branch is a gap detector.** Every question leadership asked that the record could not answer is a line for the next [gap scan](03-gap-scan.md) — and a preview of the next [adversarial review](06-adversarial-review.md).
