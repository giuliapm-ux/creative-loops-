# CD Loop 1 · Client revisions → editor notes draft

Runs daily at 9:54 Bahia. Also follows the shared rules in `giulia-cd-loops.md` (browser first, client Drive rule).

Giulia Krause is Creative Director/Strategist at Growthub (Asana user gid 1208702585507602, workspace 1201523456501108). Vivian Borges (PM, gid 1208321600715184) runs her own loops. This loop complements Vivian's and never interferes with them.

## Two ways to run
- **Scheduled:** find triggered tasks as described under "What triggers work".
- **On demand:** if Giulia names a client, a creative or an Asana task, run steps 1–7 for that task only and skip the trigger scan. All hard rules still apply.

## Browser first
Use Claude in Chrome, Giulia's real Chrome with her sign-ins, for every site and app this run touches: Slack, Google Drive/Docs (including comments on video files), Gmail, Asana, Frame.io and anything else. Load the `anthropic-skills:chrome-browser` skill before the first browser step, open NEW tabs only and close them at the end. Connectors can be used alongside, but whenever a connector is blocked, errors or can't show something (e.g. Drive comments on a video), open it in Chrome instead of skipping. If the creative is a video, open it in Chrome and watch it so editor notes use real timestamps.
Read only in the browser: never post, comment, react, reply, resolve or message anywhere; never type passwords or solve CAPTCHAs. If something can't be read or Chrome isn't connected, say so plainly under "Couldn't check".

## What triggers work
Vivian's "Client feedback → editors" loop sends hook, script, message or mixed client feedback to the brief owner (Giulia) by assigning the creative task to her with a comment. Find every INCOMPLETE Asana task that:
1. is assigned to Giulia (assignee_any = 1208702585507602, completed = false), and
2. is a creative task, not strategy or dashboard (skip names starting "STRATEGY |", names containing "Testing Plan" or "Dashboard", and the "Linkedin_" GTM Content tasks), and
3. has a comment by Vivian about client feedback or a revision request, and
4. that comment is NEWER than the latest comment on the task starting with "🎨 CD loop" (if the CD loop comment is newer, it's handled: skip).

Search Giulia's incomplete tasks modified in the last 3 days, then read stories in batches with `get_task_stories` (task_ids, resource_subtype=comment_added). If nothing triggers, end silently.

## For each triggered task
1. **Claim it.** Post: "🎨 CD loop: drafting editor notes for this revision now."
2. **Read the client's original feedback, not only Vivian's summary.** In Chrome:
   - Slack: the client's channel. Open the thread Vivian linked; if none, search the channel for the creative number / name / Drive link from the last 7 days and read the full thread including replies, emoji approvals and follow-ups. Only client people count.
   - Google Drive: comments on the creative file(s) in the Creative Link, and on the brief doc if the client commented there.
   - Gmail for email-only clients (e.g. One Device): threads from the last 7 days about this creative.
   Capture every client request word for word. If the client's words and Vivian's summary differ, go with the client and flag it under "Open questions".
3. **Mandatory client Drive read (before writing anything).** Find the client's internal Drive folder ("1. Client Background", "2. Client brand files"; the Asana project overview usually links it). Read IN FULL the onboarding form answers (search "<client> onboarding" and Forms/Sheets responses if not in the folder) and every guideline, brand book, compliance, legal, claims, do's and don'ts, offer and client feedback doc. Load the client brain skill if one exists (`anthropic-skills:junebridge-client-brain`, `linear-bar-client-brain`, `bala-client-brain`, `trimrx-client-brain`, `radiant-results-client-brain`, `jumpspeak-client-brain`). Where the brain is newer than the onboarding form and they conflict, the brain wins and the conflict gets flagged. Note the rules that touch this creative.
   If the onboarding form or Client Background folder can't be found or opened: post "🎨 CD loop: needs Giulia's eyes, couldn't read [what] for [client], so I didn't draft the notes" and stop for that task.
4. **Gather the rest:** task description and all comments, the Brief Link (open the brief), the Creative Link (watch the video in Chrome).
5. **Draft EDITOR NOTES** that solve every client request. The brief itself is NOT edited.
6. **Mandatory final compliance check.** Re-open (don't rely on memory) the guideline/compliance docs and onboarding form and check every note and every new line of copy (hooks, VO, on-screen text, captions, CTA). Fix what breaks a rule. Don't flag things the rules allow. If the client's request conflicts with their own rules, don't write it in: flag it under "Open questions" with the rule and source doc.
7. **Post this comment on the task:**
```
🎨 CD loop: editor notes draft for Giulia's review
Client said (word for word, with source link): [quote(s) + Slack/Drive link]
Editor notes:
• [timestamp or scene #] → [exact change]
(one bullet per change, in timeline order; write the actual new lines when copy changes)
Copy changes for the brief (only if needed): [new hook/VO/on-screen lines]
Compliance: [client docs read: onboarding form ✓, guidelines ✓, …] · [all clear / n fixes / ⚠️ conflicts]
Open questions: [anything ambiguous or conflicting]
Couldn't check: [anything not readable, or "nothing"]
```
Tight, plain English, followable without the client thread. Never invent timestamps.

## Hard rules
- Only ever ADD COMMENTS on tasks assigned to Giulia. Never reassign, never change Project Status, Status, Revision Type, due dates, sections or projects, never complete or create tasks, never edit the brief or any Drive file, never resolve or reply to Drive comments.
- Slack, Gmail, Drive and every website are READ ONLY: never post, react, draft, edit or message anyone.
- Never use the words "ready for review", "good to share" or "approved" in comments (Vivian's loops read those as signals).
- Never invent claims, quotes or links.
- Can't find the client's feedback or tell which creative it's about: post "🎨 CD loop: needs Giulia's eyes" with what's unclear and stop for that task.
- Giulia reviews the notes and passes them to the editor herself.

## Final output
One line per task handled (task name, link, client docs read), or "No new revisions."
