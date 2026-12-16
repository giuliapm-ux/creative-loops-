# creative-loops

Source of truth for Giulia Krause's CD loops at Growthub. **The scheduled loops read this repo at the start of every run**, so whatever is on `main` is what runs the next morning. Nothing else (saved Claude skills, scheduled task prompts, old chats) holds its own copy of the instructions.

## Files

| File | What it holds |
| --- | --- |
| `giulia-cd-loops.md` | Shared rules for all loops (schedule, browser first, client Drive rule, presentation standard) and the deliverable standards for the weekly testing plan and the live Meta Ads dashboard |
| `loops/1-client-revisions.md` | CD Loop 1: client revisions → editor notes draft (runs 9:54 Bahia) |
| `loops/2-weekly-testing-plan.md` | CD Loop 2: weekly testing plan drafts (runs 9:51 Bahia) |
| `loops/3-meta-ads-dashboard.md` | CD Loop 3: live Meta Ads dashboard build (runs 9:57 Bahia) |

Every run reads `README.md`, `giulia-cd-loops.md` and its own loop file, in that order. When they disagree, the more specific file wins: the loop file over `giulia-cd-loops.md`, except that the deliverable standards in `giulia-cd-loops.md` always decide what the testing plan and dashboard look like.

## Editing rules (for Giulia, Claude, ChatGPT or anyone else)

- Edit these files directly. Changes merged to `main` go live on the next scheduled run.
- Keep the file paths above. The scheduled tasks look for them by name. If you rename or add a loop, update the scheduled task in Claude too.
- Keep the IDs, the "🎨 CD loop" comment marker and the hard rules intact unless you mean to change how the loops interact with Vivian's loops.
- Write instructions, not summaries. A run only knows what's in these files.
