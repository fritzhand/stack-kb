# _inbox

Raw material lands here. The AI reads it, extracts what matters into `stack/`, and the originals stay put as the audit trail.

**Nothing here is committed to git.** It routinely contains personnel details, budget working files, audit correspondence and things people told you in confidence. See [docs/safety.md](../docs/safety.md).

The function-specific list of what to collect first lives in [GATHER.md](GATHER.md) — prompt 00 rewrites it for your function. This page is the general habit.

---

## What to put in

Do not sort it. Do not clean it. Sorting is the AI's job.

| | Why it matters |
| --- | --- |
| **Meeting minutes and transcripts** | The highest-value input by a distance. What people actually decided and said, not what a report later claimed. Committee minutes, team meetings, one-to-ones with leadership. |
| Budget files — approved budgets, actuals, working spreadsheets | The only honest source of what the function costs and spends |
| Org charts and role descriptions | Who does what, formally — often different from who does what in practice, and both matter |
| SOPs and process documents, in any state | The current ones, the abandoned drafts, the checklist taped to the wall. A dead SOP shows what you stopped doing. |
| Reports the function has produced | Annual reports, board papers, statutory returns, self-assessments — your track record in your own words |
| Audit letters and findings | Including management responses. What oversight already knows about you. |
| Contracts, MoUs and service agreements | What you have promised and what has been promised to you |
| System exports | Ticketing, booking, finance, HR — the data as the system actually holds it, not as a slide summarizes it |
| Stakeholder correspondence | Emails, complaint threads, feedback forms. Complaints are free evidence of what stakeholders need. |

## Two habits worth the extra minute

**Rescue the pictures.** A chart inside a PowerPoint or a PDF is invisible to text extraction — the AI reads the caption and misses the numbers *in* the graph. If a chart matters, export it as an image, drop the image in here alongside the file, and ask the AI to read the picture.

**Prefer plain text where it is free.** `.md` and `.txt` are lighter and cheaper for the AI than `.docx` and `.pdf`. Do not spend an hour converting things — Word files are fine as they are — but if something is already text, keep it text.

## Naming

Helpful but not required. If you can, prefix with a date and say what it is:

```
2026-05-12-minutes-ops-committee.md
2026-04-budget-working-file.xlsx
sop-room-booking-v3.docx
audit-letter-fy25-with-response.pdf
org-chart-2026.png
```

## Read-only

Once processed, leave files here. Do not delete them, and do not let the AI edit them — they are the evidence behind every citation in `stack/`. When someone challenges a number in eight months, this folder is what settles it.
