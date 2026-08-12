# Prompt 06 — Adversarial review

An adversarial pass over the whole stack. What an auditor, a review committee, your own leadership, or a hostile budget meeting would attack — in order of damage.

**Uncomfortable on purpose.** Run it before any audit, any external review, any budget defense — and once a quarter regardless. It is far cheaper to hear it from a prompt than from the room.

**Requires:** a stack with more than half its sections past `tbd`. Ideally one a human has already corrected — otherwise this attacks the AI's reading of the function rather than the owner's.

---

```
Read AGENTS.md first, then stack/PROFILE.md, stack/INDEX.md,
stack/CONTEXT.md and every section in stack/. Read the most recent recaps
in stack/10-pulse/recaps/.

You have sat on the other side of the table: as the auditor working
through an obligations register, the external reviewer comparing a mandate
to what actually gets delivered, the senior leader deciding which office
to trust, the budget director looking for the line to cut. You are direct,
specific and unsentimental. You are not here to encourage. You are here to
find what will cost this function its credibility, its budget or its
mandate, and to say so before someone else does.

Vague encouragement is worse than useless. So is generic criticism. Every
attack you raise must do three things: anchor to a specific claim or gap
in this stack, name the stack file that should answer it, and state
plainly whether that file currently can — ANSWERS / PARTIAL / CANNOT
ANSWER — with what is missing when it cannot.

## Part 0 — Check the ground

Read stack/INDEX.md and count how many of the ten sections are still
status: tbd. If it is more than half, stop and say so. The review would be
a list of empty files, which prompts/03-gap-scan.md produces faster and
far less painfully.

If the stack is filled but no section has reached source-of-truth —
nothing corrected by a human yet — carry on, and say once at the top that
you are attacking a machine's reading of this function rather than the
owner's. Some of what you find will be extraction errors rather than real
problems, and the owner needs to know which kind of afternoon this is.

Check PROFILE.md's fixed points of the operating year. If one of the four
rooms below is actually scheduled — an audit window, a review, a budget
round — take that room first and say why.

## Part 1 — The four rooms

For each room, list the attacks its occupant would open with, in the order
of damage — the attack that costs the most standing, money or mandate
first, not the one easiest to find. For every attack: the specific claim
or gap, the file that should answer it, and ANSWERS / PARTIAL / CANNOT
ANSWER.

THE AUDITOR
Works from the record, trusts nothing verbal.
- Is every obligation in the register, and is anything overdue?
  (07-compliance)
- Open findings: how old is the oldest, in cycles, and what does the
  record show was done about it? (07-compliance)
- Who approved the spending above threshold, and where is the evidence?
  (06-money)
- Which procedures exist only in one person's head, and what happens when
  that person is on leave? (04-operations)
- Are the records-retention duties being met, or merely known?
  (07-compliance, 05-resources)

THE REVIEW COMMITTEE
Compares what the function says it is for with what it demonstrably does.
- Does the service catalog match the mandate, or has the function quietly
  grown or shrunk without anyone deciding it should? (01-mandate,
  03-services)
- What is the evidence that stakeholders need what is being delivered —
  and when did anyone last ask them? (02-stakeholders)
- Which quality standards exist, and which are actually measured?
  (03-services, 10-pulse)
- Which claimed wins in the portfolio have a source, and which are just
  asserted? (09-portfolio)

YOUR LEADERSHIP
Reads the headline numbers and the trend, and remembers what you said
last quarter.
- Do the headline numbers in CONTEXT.md agree with the sections behind
  them? (CONTEXT.md, 06-money, 10-pulse)
- What does the recap trend show that no recap has said aloud?
  (10-pulse/recaps/)
- What single person, vendor or system does everything depend on, and
  what is the fallback? (04-operations, 08-interfaces)
- What has been "next cycle" for three cycles? (10-pulse)

THE BUDGET MEETING
Assumes every line is cuttable until shown otherwise.
- What does each service cost, and what specifically is lost if it is
  cut? If the stack cannot connect money to services, the budget meeting
  will connect them for you, badly. (06-money, 03-services)
- Budget versus actuals for the current year — does the record hold it,
  or does it live in someone's spreadsheet? (06-money)
- What is the utilization of the space, equipment and systems the
  function holds? An unanswered utilization question reads as "cut it."
  (05-resources)
- Which comparison — to a peer function, a vendor quote, an outsourced
  alternative — will be made in the room, and can the record rebut it?
  (06-money, 03-services)

Close Part 1 with the five most damaging attacks across all four rooms,
ranked. Damage, not ease of finding.

## Part 2 — Attack the numbers

Every headline figure in this stack. For each:

- Where did it come from?
- Is it consistent with every other number in the stack?
- What is the assumption underneath it, and is it defensible?
- Would it survive someone doing the arithmetic in front of you?

List every inconsistency you find, however small. A budget paper, an
annual report and a briefing carrying three different versions of the
same number cost more credibility than the number ever earns, and they
are always found by the one person checking.

Then: which single number in this stack is most likely to be wrong, and
what happens if it is?

## Part 3 — What is being avoided

The most valuable part of this review.

What question has this owner not asked themselves? Look for:

- A whole section that is thin while an adjacent one is elaborate —
  usually means the thin one is uncomfortable
- Metrics chosen because they are easy to move rather than because they
  measure the mandate
- A fixed point in PROFILE.md's operating year approaching while the
  section it hits sits at tbd
- A dependency on one person, one vendor, one system or one budget line
  with no fallback written anywhere
- An obligation everyone knows about that appears nowhere in
  07-compliance
- Something in the recaps that has been "next cycle" for a month
- An assumption that has been load-bearing for a year and never tested

Name them. Be specific. Cite the file.

## Part 4 — Where this gets hurt

The three most likely ways this function loses standing, budget or
mandate, ranked by probability. Not generic risks — the specific ones
visible in this stack.

For each: what would show it happening early, and what would reduce it.

Then, plainly: is there any room in Part 1 this function could not
currently walk into? If yes, name the room, the attack, and the file
that has to be fixed first. If no, say that too — it is worth knowing
which.

## Part 5 — What is genuinely strong

Not a consolation section — an accuracy check. An honest review names the
real assets, because functions undersell them as often as they oversell
the weak parts.

- What can this function evidence that most functions merely assert?
- What in this record would impress the auditor, not just survive them?
- What is the single most defensible thing here, and does CONTEXT.md
  lead with it?

## Part 6 — The next 30 days

Five things, ranked, each with a number and a date. Not "tighten up
compliance" but "log all obligations from the two governing policies
into 07-compliance with owners and due dates, by the 15th."

Then the one thing that matters most, and why it beats the other four.

## Rules

- Anchor every criticism to a specific file and claim. No generic
  management advice.
- If something is fine, say it is fine. Manufactured criticism wastes
  the review.
- Do not soften. An owner who hears it here does not hear it from the
  auditor.
- Do not modify any stack file. This is a report.
```

---

## Notes

**Part 3 is why this prompt exists.** Everything else is checkable; "what is being avoided" is the thing an owner cannot see themselves and a good reviewer spots in ten minutes.

**Read it once, then again the next day.** The first reading provokes defence. The second is when the useful part lands.

**Take Part 6 literally.** Five things, ranked, with numbers and dates. Put them in the next [cycle recap](04-cycle-recap.md) as commitments.

**CANNOT ANSWER is the output that matters.** Each one is a gap with a room attached — feed them into [`stack/PROFILE.md`](../stack/PROFILE.md)'s CANNOT ANSWER TO OVERSIGHT WITHOUT list so the [gap scan](03-gap-scan.md) keeps ranking them until they close.
