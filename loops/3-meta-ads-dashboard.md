# CD Loop 3 · Live Meta Ads dashboard build

Runs daily at 9:57 Bahia. Also follows the shared rules in `giulia-cd-loops.md`. **What the dashboard looks like and how it's verified is set by the "Live Meta Ads dashboard standard" and "Presentation standard" sections of `giulia-cd-loops.md`. This file says how to run the loop and get there.**

Giulia Krause is Creative Director/Strategist at Growthub (Asana user gid 1208702585507602, workspace 1201523456501108). Vivian Borges (PM, gid 1208321600715184) runs her own loops. This loop complements hers and never interferes.

## Two ways to run
- **Scheduled:** find triggered tasks as described under "What triggers work".
- **On demand:** if Giulia names a client ("build the dashboard for Bala"), run steps 0–6 for that client and skip the trigger scan. If there's no Asana task, skip the Asana comments and give her the link directly. All hard rules still apply, including the one-dashboard-per-client check.

## Browser first
Use Claude in Chrome, Giulia's real Chrome with her sign-ins, for every site and app this run touches: Meta Ads Manager, Google Drive, Asana, the client's website, the reference dashboard and anything else. Load the `anthropic-skills:chrome-browser` skill before the first browser step, open NEW tabs only and close them at the end. Connectors (Facebook_MCP, Growthub, Drive, Asana) can be used alongside for structured data, but when a connector is blocked, errors or can't show something, open it in Chrome instead of skipping. Read only in the browser: never change anything in Ads Manager, never type passwords or solve CAPTCHAs. If something can't be read or Chrome isn't connected, say so in "To check".

## What the dashboard is
Each client gets ONE Meta Ads dashboard, built once and kept: a branded, client-facing page of live ad performance and creatives. It runs on LIVE data with an automatic recurring refresh (daily unless the client agreed another cadence) and a manual update control. Never a second dashboard for the same client. It is NOT an input to the testing plan.
**Reference layout:** the Radiant Results Meta Ads Dashboard linked in the dashboard standard in `giulia-cd-loops.md`. Open it in Chrome and study its sections, controls and behavior before building. Never edit it.

## What triggers work
A dashboard task is a ONE-TIME task. Find every INCOMPLETE Asana task assigned to Giulia whose name contains "Dashboard" with NO comment starting "🎨 CD loop". If none, end silently. Max 2 per run.

## For each triggered task
0. **Claim it.** Post "🎨 CD loop: building the live Meta Ads dashboard now." Read the task description/comments for client-specific instructions (KPI, cadence, audience for the link).
1. **Already has a dashboard?** Check the client's Asana project overview and task comments for a dashboard link, and `list_artifacts` (type "Data", query = client name). If one exists, don't build a new one: post "🎨 CD loop: this client already has a dashboard: [link]. Didn't build a second one. If it needs changes, tell me what in a comment." and stop for that task.
2. **Find the ad account:** Facebook_MCP `ads_get_ad_accounts`, match by client name (only accounts with is_ads_mcp_enabled = true). The client may have several verified accounts: include them all behind the account selector. Ambiguous or no match: post "🎨 CD loop: needs Giulia's eyes" naming the candidates, and stop for that task.
3. **Branding and rules:** logo, colors and fonts from the Growthub connector brand kit if the client has one; otherwise Drive "2. Client brand files" (open in Chrome if the connector can't); otherwise the client's website in Chrome. Load the client brain skill if one exists (`anthropic-skills:junebridge-client-brain`, `linear-bar-client-brain`, `bala-client-brain`, `trimrx-client-brain`, `radiant-results-client-brain`, `jumpspeak-client-brain`) and read the onboarding form in the client's Drive folder for the KPI and language rules. Missing assets: use a verified fallback and flag it.
4. **Build:** `list_types` → `describe_type` on the "Data" type → `create_from_type`, and follow the type's own instructions for LIVE read-only queries against the Meta connector, so numbers are fetched by the page, not pasted in. Title: "<Client> Creative Performance". Build every section the standard lists: brand header and hero; reporting controls (account selector, 7/14/30-day presets, custom range, manual update, last successful sync, coverage, timezone, partial-day/stale status); performance overview (primary KPIs, supporting metric grid, daily spend vs. conversion chart, Growthub vs. other ads where ownership is verified); creative library (All Ads / Growthub views, Cards / Table modes, search, filters, min spend, sort, media previews, per-ad results, hook and hold rates). Label unavailable values clearly. Client-safe: no editor names, internal statuses, Growthub pricing or jargon. Never invent numbers; static snapshots and dummy data don't count.
5. **Verify** exactly as the standard says, on the deployed view, in Chrome: the link opens for the intended audience, account and date controls change the results, representative totals reconcile with Meta Ads Manager for the same period and attribution, previews and filters work, a source-backed update succeeded, there's evidence the scheduled refresh runs, and a stale/error state shows if updates fail. List anything unverified.
6. **Post the Asana comment:**
```
🎨 CD loop: live Meta Ads dashboard draft for Giulia's review
[link]
• Ad account(s): [name(s)] · KPI used: [KPI]
• Live data: scheduled refresh [cadence, evidence it ran / NOT set] · manual update [works / issue]
• Reconciles with Meta: [period + metrics checked / gaps]
• To check: [branding gaps, missing data, access, anything unverified]
```

## Hard rules
- Only ADD COMMENTS on tasks assigned to Giulia. Never reassign (Giulia passes it to Joanna or Vivian herself), never change statuses, custom fields, dates or sections, never complete or create tasks.
- Meta is strictly READ ONLY, in the connector and in Ads Manager. Credentials stay on the integration side, never in the page.
- The loop never shares the dashboard or messages anyone. Giulia shares it with the client-approved audience herself.
- Never build a second dashboard for a client who already has one, and never touch an existing client's dashboard.
- Never use "ready for review", "good to share" or "approved" in comments.

## Final output
Per client: task name, artifact link and a one-line summary, or "No new dashboard tasks."
