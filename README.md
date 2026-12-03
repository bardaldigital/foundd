# Foundd for AI agents

Without real data, your AI guesses at search volumes and rankings. Foundd connects Claude Code, Codex, Cursor and other agents to live Google search data, and adds ten SEO skills that teach the agent to do whole jobs the same way every time.

You need a Foundd account. See plans at [get-foundd.com/pricing](https://get-foundd.com/pricing).

## What's included

- **The Foundd MCP server** (`https://app.get-foundd.com/mcp`): keyword research, live Google results, rankings, backlinks, site audits, Search Console and Google Analytics, Google Business Profile and Maps visibility.
- **Ten SEO skills:** competitive landscape, competitor analysis, keyword clustering, keyword research, link prospecting, local SEO, SEO audit, SEO coach, SEO project setup and SEO report.

## Install

**Claude Code**

```
/plugin marketplace add bardaldigital/foundd
/plugin install foundd@foundd
```

**Codex**

```
codex plugin marketplace add bardaldigital/foundd
codex plugin add foundd@foundd
codex mcp login foundd
```

**Other agents:** in the Foundd app, open **Agent setup** and paste the setup prompt into your agent. It installs what your agent supports, or tells you the steps to do yourself. The skills are plain folders in [`plugins/foundd/skills`](./plugins/foundd/skills), if your agent takes skills but not plugins.

The first time your agent uses a Foundd tool, it asks you to sign in to Foundd in your browser.

## Try it

- "Audit my website and tell me what to fix first."
- "Research keywords for my website and shortlist the best opportunities."
- "What does competitor.com rank for that I don't?"
- "Which pages are close to ranking in Google Search Console?"

## About this repository

This repository is published from Foundd's main repository, so changes made here are overwritten. For questions or problems, write to the support address on [get-foundd.com](https://get-foundd.com).

- [Privacy policy](https://get-foundd.com/privacy)
- [Terms](https://get-foundd.com/terms)
