# Decision Record — `[the decision, in one line]`

> One file per decision worth remembering — anything a successor, an auditor, or you in a year might reasonably ask "why is it like this?" about. File it in the section the decision changes (a vendor choice in `stack/04-operations/`, a pricing rule in `stack/06-money/`), and add one line to [`stack/09-portfolio/`](../stack/09-portfolio/portfolio.md) so the track record shows the decision was made, when, and by whom.
>
> **A decision without a revisit trigger becomes policy by accident.** The choice that was right at ten requests a week quietly governs the function at two hundred, because nobody wrote down the conditions it was made under. The trigger is not optional.

---

## Header

| | |
| --- | --- |
| **Decision ID** | `[e.g. DEC-2026-03]` |
| **Title** | `[the decision, in one line]` |
| **Section it changes** | `[e.g. 04-operations — this file lands there]` |
| **Status** | ☐ standing ☐ superseded by `[which decision]` ☐ lapsed |

## Context — what forced the decision

Two or three sentences. What happened, what deadline or constraint made "later" not an option, and what it costs to leave undecided. Cite the evidence: `(src: file, page/date)`. If nothing forced it, say so — an unforced decision is worth recording too, because those are the ones nobody can reconstruct later.

`[ ]`

## Options considered

Every option that was on the table, including the ones rejected quickly. **Do nothing is always an option and always has a cost** — if its row is blank, the table is not filled in yet.

| Option | Cost | Risk |
| --- | --- | --- |
| 1. `[ ]` | | |
| 2. `[ ]` | | |
| **Do nothing** | | |

## The decision

What was chosen, in the decider's words — and what it rules out. "We chose option 1" is half a decision; "we chose option 1, which means we are not doing 2 this year" is the whole one.

`[ ]`

## Who decided, and when

| | |
| --- | --- |
| **Decided by** | `[one named person, or the body that holds the authority]` |
| **When** | `YYYY-MM-DD` |
| **Recorded where** | `[minutes, email, this file — (src: ...)]` |
| **Consulted** | `[who was asked before the call was made — "nobody" is an honest answer]` |

A decision nobody made is not a decision, it is a drift. If you cannot fill the first row, what you are recording is a practice — still worth writing down, but tag it `[NEEDS VERIFICATION]` until someone owns it.

## Revisit when

The conditions under which this decision gets reopened. At least one trigger, each countable or dated.

| Trigger | Then |
| --- | --- |
| `[e.g. request volume passes 200 a week]` | `[e.g. reopen options 2 and 3]` |
| `[e.g. the vendor contract renews]` | |

> ✗ "review periodically"
> ✓ "revisit when request volume passes 200 a week, or at the next budget round, whichever comes first"
>
> "Periodically" is never, with better manners.

---

**Where this lands:** the section the decision changes, plus one line in the initiatives table of [`stack/09-portfolio/`](../stack/09-portfolio/portfolio.md): ID, title, date, decided by, link to this file.
