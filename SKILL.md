---
name: launch-rehearsal
description: Dress-rehearse a funnel before launch. Builds 5 buyer personas from real customer data, sends one sub-agent per persona through the ad, landing page, signup, checkout and welcome email (phone and laptop), logs every point of confusion with screenshots, fixes issues on a preview copy (never live), and re-runs until every persona reaches its goal cleanly twice in a row or 5 rounds pass. Use before a launch, after a redesign, or when conversion drops.
---

# Launch Rehearsal

Walk the funnel the way a stream team walks the route before going live: every step, every device, as the people who actually buy. Find the friction first, fix it on a copy, and prove the fix by walking it again.

## Hard rules

- **Never deploy to production.** All fixes go to a preview copy (preview deployment, staging branch, duplicated page/theme, or a cloned landing page). If no preview target exists, stop and ask the user how to create one. Do not push to the live site, publish a live page, or change live ads.
- **Never complete a real purchase or send real email to real people.** Use test mode (e.g. Stripe test cards), test inboxes, and clearly labeled test signups. If the funnel has no test mode, walk up to the payment step and judge the rest from the page and a rendered email preview.
- **Stay in scope.** Don't edit live ads, live pages, or parallel experiments. Only touch the preview copy.
- **Commits and PRs:** no AI or tool attribution lines unless the user says otherwise. Use the user's own identity.
- Prefer incremental fixes to what already works over restructures. Each fix should say what it solves.

## Step 0: Set up (ask only what's missing)

Gather, in one short message if anything is missing:

1. **Funnel entry points:** the ad (or ad creative and its destination URL), landing page URL, signup URL, checkout URL, and which welcome email is sent.
2. **Preview target:** where fixes will be applied (repo + preview deploy, CMS duplicate, etc.).
3. **Where to show results:** ask for a **Figma file link** (or a Google Doc / Notion / Confluence page link) to update as the rehearsal runs. If they have none, build a single artifact that collects all screenshots and updates each round. Ask once; don't block on it.
4. **Data sources:** check which connectors are available (Stripe, CRM, call notes, meetings, signup database, support inbox, analytics) and use them rather than asking the user to paste data.

Write a short task list and keep it updated.

## Step 1: Build 5 personas from real data

Read actual customer evidence, not assumptions: paying customers and plans, lifecycle stage and company/role fields, recent call and meeting notes, signup records, churn and refund reasons, support threads. Cluster real buyers into the **5 most common buyer types** (by who they are and why they bought, not by plan tier alone).

For each persona, write:

| Field | Content |
|---|---|
| Name and role | A label plus job title and company type |
| Goal | The specific outcome they want from the funnel |
| Context | Main device, how they arrive, technical comfort, time they will give |
| Leave triggers | 3 to 5 concrete things that would make them quit |
| Evidence | Which records or quotes it came from |

If the data is thin, say so, build as many personas as the data supports, and mark any assumed persona as assumed. Show the personas briefly, then continue unless the user redirects.

## Step 2: Spawn one sub-agent per persona

Run the five walks in parallel. Each sub-agent gets the persona card, the funnel URLs, and these instructions:

- Stay in character. Only know what this persona would know.
- Walk the whole funnel in order: **ad, landing page, signup, checkout, welcome email**.
- Do it **twice: phone viewport (about 390px wide) and laptop viewport (about 1440px wide)**.
- Use a real browser and take a screenshot at every step and every problem.
- Use test credentials and test payment mode only.
- At each step ask: Is it clear what to do next? Do I believe this? Is anything missing? Did anything break, jump, overlap, load slowly, or fail?
- Log **every** point of confusion or doubt, not just blockers.

Each sub-agent returns:

```
Persona:
Device:
Reached goal: yes / partially / no (and where it stopped)
Findings:
- Step | What happened | Why it confused or didn't convince | Severity | Screenshot path
```

Severity: **Blocker** (couldn't continue or would leave), **Major** (hesitated, nearly left, lost trust), **Minor** (small friction), **Polish**.

## Step 3: Consolidate findings

Merge all logs into one de-duplicated table:

| # | Step | Issue | Severity | Personas affected | Device | Screenshot | Proposed fix |
|---|---|---|---|---|---|---|---|

Sort by severity, then by how many personas hit it. Keep the best screenshot per issue. Show the table to the user.

## Step 4: Fix on the preview copy

- Spawn coding agents (one per independent issue or file area, never two on the same file at once) to implement fixes on the preview copy only.
- Start with Blockers and Majors. Do Minor and Polish only if cheap and low risk.
- Each agent reports what it changed and which issue it addresses.
- Verify the preview builds and loads before the next walk.
- Do not merge to main or promote the preview to production.

## Step 5: Re-walk and repeat

Re-run Step 2 against the **preview** URLs with fresh sub-agents, re-consolidate, and fix again.

**Stop when either:**
- Every persona reaches its goal with no Blocker or Major findings **in two consecutive rounds**, or
- **5 rounds** have been completed.

If a round makes things worse, say so and revert the offending change on the preview. If the same issue survives two rounds, flag it as needing a human decision.

## Showing the work as you go

Update results after **each round**.

- **Figma link given:** add a page or section per round with each persona's screenshots (phone and laptop) labeled by step, the findings table, and before/after side by side for each fixed issue.
- **Google Doc, Notion, or Confluence link given:** append a section per round with embedded screenshots and the table.
- **Otherwise:** publish one artifact with personas, a round-by-round timeline, the findings table, and a before/after screenshot pair for each fixed issue. Republish the same artifact each round.

## Final report

1. **Verdict:** did all five personas reach their goal cleanly twice in a row? If not, which didn't and why.
2. **Before and after:** first-round vs last-round tables, counts of Blockers/Majors/Minors per round, and before/after screenshots.
3. **Changes made:** what changed on the preview, linked to the issues it fixed.
4. **Open items:** anything needing a human decision, plus anything untestable (real payments, email deliverability, ad platform review).
5. **Next step:** how to review the preview and, if approved, promote it themselves.

## Quality checks before reporting

- Every finding has a screenshot and a persona who hit it.
- Every claimed fix was confirmed in a re-walk.
- No change touched production, live ads, or real customers.
- Persona claims trace back to real records, and assumed ones are marked.
