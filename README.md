# optimal-browser

> **Which browser should an AI agent use for this task?** One entry point for two tools that are good at different things: [agent-browser](https://github.com/vercel-labs/agent-browser) (headless Chrome) and [safari-browser](https://github.com/PsychQuant/safari-browser) (your own Safari on a Mac).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: Early](https://img.shields.io/badge/Status-Early%20%2F%20WIP-orange.svg)](#status)

## The problem

Each tool tells the agent to pick that tool. The agent-browser skill, for example, asks to be preferred over other browser automation and lists "login to a site" among its triggers. An agent with both installed needs a rule that belongs to neither.

| | agent-browser | safari-browser |
|---|---|---|
| Browser | Its own Chrome, controlled over the Chrome DevTools Protocol | The Safari you already use |
| Window | None by default | Visible; you can watch and take over |
| Login | Starts signed out | Uses your existing sessions |
| What the site sees | A browser that calls itself `HeadlessChrome` and sets `navigator.webdriver` | Your normal Safari |
| Runs on | macOS, Linux, Windows | macOS |

## The rule

**Start in agent-browser. Start in safari-browser when any of these four holds:**

1. The task needs a login or your existing session.
2. The site is risky for automated traffic: journal publishers and the databases that host their articles, banks and payment services, social media, or a site known to refuse headless visits. Reading counts, not only downloading. Do not try headless first; the attempt is the risk.
3. You look at the page with the agent, take over, or ask for changes as you go.
4. The screenshot or PDF goes to someone else or is kept as a record.

```text
Task arrives
    │
    ├─ Does any of the four conditions hold? ── yes ─→ safari-browser
    │                                                  (no Mac? stop and tell the user)
    └─ no ─→ agent-browser
                 │
                 └─ Did the site refuse? ────── yes ─→ safari-browser, no headless retry
                    (401, 403, 429, human check, login page)
```

Check for a refusal yourself: `agent-browser open` reports success even when the site answers 403 or 429 (measured on 0.29.1 and 0.45.1).

This is the short version. The full text, with what does not count under each condition, is the "When to Use" section of the [safari-browser skill](https://github.com/PsychQuant/psychquant-claude-plugins/blob/main/plugins/safari-browser/skills/safari-browser/SKILL.md). If the two differ, that one is right.

**Tests you keep and rerun** are a different job. Write those in [Playwright](https://playwright.dev); this rule is about an agent doing a task now.

## What is in this repository

A Claude Code plugin marketplace that lists the two plugins where their authors publish them. Nothing is copied or wrapped here, so updates come straight from each project.

| Plugin | Comes from |
|---|---|
| `agent-browser` | `vercel-labs/agent-browser` |
| `safari-browser` | `PsychQuant/psychquant-claude-plugins`, folder `plugins/safari-browser` |

## Install

```bash
claude plugin marketplace add OptimalBrowser/optimal-browser
claude plugin install agent-browser@optimal-browser
claude plugin install safari-browser@optimal-browser    # Mac only
```

Each plugin also needs its command-line tool; see the project's own page. If you already installed either plugin from another marketplace, keep that one and skip it here.

## Status

Early. What exists today is the marketplace and the rule above.

- [x] Marketplace that points to both plugins
- [ ] An `optimal-browser` skill that holds the rule, so it no longer lives inside safari-browser
- [ ] Move the `safari-browser` repository into this organization
- [ ] A record of which sites refused headless visits, with dates

## Where the idea comes from

Choosing the agent's tools for it, instead of leaving the choice to each tool, is part of what is called harness engineering:

- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)

## License

[MIT](LICENSE) © 2026 Che Cheng. agent-browser and safari-browser have their own licenses.
