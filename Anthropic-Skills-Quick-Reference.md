# Anthropic Skills Quick Reference

> My cheat sheet for [anthropics/skills](https://github.com/anthropics/skills): what each skill does, when to reach for it, and where it fits in my toolkit.

---

## What Is a Skill?

A **skill** is a folder with a `SKILL.md` file inside. It holds instructions (and sometimes scripts) that Claude loads **only when the task calls for it**.

- **Without a skill:** Claude is a smart generalist guessing at your process.
- **With a skill:** Claude follows a proven, repeatable playbook every time.

### How it works
1. Every skill has a short **description** that says when to use it.
2. Claude reads all the descriptions, but not the full instructions.
3. When your request matches a description, Claude loads that skill's full playbook and follows it.

So you rarely have to name a skill. Asking for "a Word doc" triggers `docx`, for example.

### Where I can use them
- **Claude.ai / Cowork:** already built in on paid plans.
- **Claude Code:** `/plugin marketplace add anthropics/skills`, then install `document-skills` or `example-skills`.
- **Claude API:** upload via the Skills API.

---

## How Big Is the Library?

Smaller than it looks: **19 skills** in four groups.

| Group | Skills |
|---|---|
| Documents | docx, pdf, pptx, xlsx |
| Creative & Design | canvas-design, algorithmic-art, frontend-design, theme-factory, brand-guidelines, slack-gif-creator, web-artifacts-builder |
| Development & Technical | mcp-builder, claude-api, webapp-testing, skill-creator |
| Enterprise & Communication | doc-coauthoring, internal-comms, discernment-nudge, academy-guide |

The repo's 183k stars come from it being the **official reference** for how to write skills, not from its size.

---

## Skills by My Toolkit Categories

Same framework as my [[Home]] page:

- **Structure:** *how* the AI works (process, judgment, workflow)
- **Access:** *where* the AI can reach (APIs, tools, browsers)
- **Output:** *what* it produces for people (files, visuals, apps)

---

## Output: Makes Something People Use

### docx
**What it is:** Create, read, and edit Word documents and templates.  
**Use it when:** Client proposals, SOWs, reports, anything going out as a .docx.

### pdf
**What it is:** Read, extract, merge, split, fill forms, and create PDFs.  
**Use it when:** Pulling tables from a contract, combining files, filling a form.

### pptx
**What it is:** Build and edit PowerPoint decks and templates.  
**Use it when:** Client readouts, workshop decks, class presentations.

### xlsx
**What it is:** Create and analyze spreadsheets with formulas and formatting.  
**Use it when:** Pipeline models, budgets, data cleanup, financial trackers.

### canvas-design
**What it is:** Posters and visual art as .png or .pdf, guided by a design philosophy.  
**Use it when:** A flyer, printable, or one-page visual.

### algorithmic-art
**What it is:** Generative art in code (p5.js) with adjustable parameters.  
**Use it when:** Unique patterns, backgrounds, or brand textures.

### slack-gif-creator
**What it is:** Animated GIFs sized and optimized for Slack.  
**Use it when:** A fun reaction GIF or team announcement.

### web-artifacts-builder
**What it is:** Multi-part HTML apps using React, Tailwind, and shadcn/ui.  
**Use it when:** An interactive tool, calculator, or dashboard prototype.

---

## Structure: Shapes *How* Claude Works

### frontend-design
**What it is:** Design judgment for UI: typography, layout, aesthetic direction.  
**Use it when:** Building a site or app screen that shouldn't look generic. Pairs with my ui-ux-pro-max-skill fork.

### theme-factory
**What it is:** 10 preset color and font themes, or a custom one, applied to any artifact.  
**Use it when:** Making slides, docs, and pages look consistent.

### brand-guidelines
**What it is:** Applies Anthropic's own brand colors and fonts.  
**Use it when:** As a **template** to copy for my own brand skill (14 Management, Clubface, etc.).

### doc-coauthoring
**What it is:** A step-by-step workflow for writing docs with Claude.  
**Use it when:** Proposals, specs, decision docs, process documentation.

### internal-comms
**What it is:** Formats for status reports, updates, newsletters, FAQs.  
**Use it when:** Stakeholder updates and change-management comms.

### discernment-nudge
**What it is:** After a big answer, Claude prompts you to sanity-check before acting.  
**Use it when:** Plans, estimates, recommendations, or anything I'll rely on.

### academy-guide
**What it is:** Points to matching Claude Academy courses when you ask "how do I..." about Claude.  
**Use it when:** Learning a new Claude feature.

### skill-creator
**What it is:** Builds, edits, and tests new skills.  
**Use it when:** Turning one of my own repeatable processes into a skill. **The most valuable one to learn.**

---

## Access: Connects Claude to Systems

### mcp-builder
**What it is:** A guide for building high-quality MCP servers.  
**Use it when:** Connecting Claude to a tool that has no connector yet (e.g., a Salesforce org or a custom app).

### claude-api
**What it is:** Reference for the Claude API and SDK: models, pricing, tool use, caching.  
**Use it when:** Building an app on Claude, like my personal CRM app idea.

### webapp-testing
**What it is:** Uses Playwright to drive a browser, test a local web app, and take screenshots.  
**Use it when:** Checking that something I built actually works.

---

## Quick Pick

| I want to... | Skill |
|---|---|
| Send a client a Word doc | docx |
| Build a deck | pptx |
| Model numbers | xlsx |
| Work with a PDF | pdf |
| Make a poster or printable | canvas-design |
| Build an interactive tool | web-artifacts-builder |
| Make it look designed | frontend-design + theme-factory |
| Write a proposal or spec | doc-coauthoring |
| Write a status update | internal-comms |
| Connect Claude to a new system | mcp-builder |
| Build on the Claude API | claude-api |
| Turn my process into a skill | skill-creator |

---

## Learning Path

1. **Use** the Output skills. They trigger on their own; just ask for the file.
2. **Read** one `SKILL.md` (start with `brand-guidelines`, it's short) to see how skills are written.
3. **Copy** the `/template` folder and write a skill for my own brand or process.
4. **Improve** it with `skill-creator`.

---

## Notes

- The document skills (docx, pdf, pptx, xlsx) are **source-available, not open source**. Fine to read and learn from, not to redistribute.
- The rest are Apache 2.0 open source.
- Anthropic labels these as examples for learning. Test before relying on them for client work.
