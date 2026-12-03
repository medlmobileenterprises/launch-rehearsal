# Launch Rehearsal

A skill that dress-rehearses your customer funnel before launch.

It builds 5 buyer personas from your real customer data, sends one sub-agent per persona through your ad, landing page, signup, checkout and welcome email (phone and laptop), logs every point of friction with screenshots, fixes issues on a **preview copy** of your site, and re-runs until every persona reaches its goal cleanly twice in a row (or 5 rounds).

It never deploys to production and never makes real purchases.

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
