# Launch Rehearsal

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

A skill that dress-rehearses your customer funnel before launch.

It builds 5 buyer personas from your real customer data, sends one sub-agent per persona through your ad, landing page, signup, checkout and welcome email (phone and laptop), logs every point of friction with screenshots, fixes issues on a **preview copy** of your site, and re-runs until every persona reaches its goal cleanly twice in a row (or 5 rounds).

It never deploys to production and never makes real purchases.

## How it works

```mermaid
flowchart LR
  A[Customer data] --> B[5 personas]
  B --> C[Parallel walks<br/>phone + laptop]
  C --> D[Findings table]
  D --> E[Fix on preview]
  E --> C
  C --> F{Clean × 2<br/>or 5 rounds?}
  F -->|yes| G[Final report]
  F -->|no| E
```

## Sample output

After round 1 you get persona cards and a friction log like this (anonymized):

**Persona: Maya — Ops lead at a 40-person SaaS**
| Field | Content |
|---|---|
| Goal | Start a trial without talking to sales |
| Context | Phone first, 8 minutes, medium technical comfort |
| Leave triggers | Pricing behind a form; unclear what “seats” means; checkout asks for card before value |
| Evidence | 12 recent Stripe trials; 3 call notes mentioning “self-serve” |

**Findings (excerpt)**

| # | Step | Issue | Severity | Personas | Device | Proposed fix |
|---|---|---|---|---|---|---|
| 1 | Landing | CTA says “Book a demo”; Maya wants self-serve trial | Blocker | Maya, Jordan | Phone, laptop | Add “Start free trial” primary CTA; demote demo |
| 2 | Checkout | “Seats” unexplained; defaults to 5 | Major | Maya, Priya | Laptop | Inline helper + default to 1 |
| 3 | Welcome email | Subject is generic; no next-step link | Minor | All 5 | — | Personalize subject; deep-link to setup |

Round 2 re-walks the preview. Stop when every persona hits its goal with no Blocker/Major findings twice in a row — or after 5 rounds.

## What it needs

- An agent that can run **sub-agents** and drive a **browser** (for screenshots).
- Read access to your customer data (payments, CRM, call notes). Connectors or MCP servers work best.
- A preview or staging copy of your site to fix.

Tools without sub-agents or a browser can still follow the steps one persona at a time, but you will do more of the clicking yourself.

## Install

The skill is one file: [`SKILL.md`](./SKILL.md). Where it goes depends on the tool.

### Claude (claude.ai and the desktop app)
1. Put `SKILL.md` in a folder named `launch-rehearsal` and zip the folder.
2. Go to Settings, then Capabilities (or Skills), and upload the zip.
3. Ask: "Run a launch rehearsal on my funnel."

### Claude Code
```bash
mkdir -p ~/.claude/skills/launch-rehearsal
cp SKILL.md ~/.claude/skills/launch-rehearsal/SKILL.md
```
Use `.claude/skills/launch-rehearsal/` inside a repo to share it with your team. Then run `/launch-rehearsal` or ask for it by name.

### OpenAI Codex CLI
Codex reads project instructions from `AGENTS.md`. Either append the contents of `SKILL.md` (minus the frontmatter) to `AGENTS.md` in your repo, or, if your Codex version supports skills, copy the folder to `~/.codex/skills/launch-rehearsal/`.

### ChatGPT
Create a **Custom GPT** or a **Project** and paste the body of `SKILL.md` (everything below the frontmatter) into its Instructions. Turn on the browsing and file tools. ChatGPT has no sub-agents, so the walk runs one persona at a time.

### Gemini CLI
Append the body of `SKILL.md` to `GEMINI.md` in your project (or `~/.gemini/GEMINI.md` for all projects).

### Gemini app (Gems)
Create a Gem and paste the body of `SKILL.md` into its instructions.

### Cursor
Save the body as `.cursor/rules/launch-rehearsal.mdc` with this header, then ask for it by name in chat or agent mode:
```
---
description: Dress-rehearse a customer funnel with persona agents before launch
alwaysApply: false
---
```

### GitHub Copilot
Copy the body into `.github/copilot-instructions.md`, or, where your version supports agent skills, into `.github/skills/launch-rehearsal/SKILL.md`.

### Windsurf and other editors
Paste the body into a rule file (Windsurf: `.windsurf/rules/`) or the tool's custom-instructions field.

> Install paths change as these tools evolve. If one of the above does not work, check the tool's current docs for "skills", "rules", or "custom instructions" and paste the body of `SKILL.md` there.

## Use

Ask: **"Run a launch rehearsal on my funnel."** Have ready:
- Your ad, landing page, signup, and checkout URLs, plus the welcome email.
- A preview or staging copy where fixes can be applied.
- Optional: a Figma or doc link to update with screenshots as it goes.

## Safety

- Fixes go to a preview copy only. Nothing is deployed live.
- Test payments and test inboxes only.
- Review the preview yourself before promoting it.

## License

MIT

---

Made with love by the modest geniuses at [MEDL Mobile](https://medlmobile.com).
