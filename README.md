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

**Judge the risk before opening anything.** Trying a site headless to see whether it allows it is already the mistake: by the time a site refuses, the visit has been recorded against your address, account or institution. So the agent writes one line first:

```text
Site check: <host> | <what it will do, how many pages> | <row that decides> | <browser or "ask">
```

It goes through these rows in order:

| Row | Question | If yes |
|---|---|---|
| 1 | Could the **site** harm you? An unconfirmed link from a message, a host that does not match who it claims to be, a browser warning, a page that wants you to install or allow something | Ask you. Never open it in Safari, where you are signed in |
| 2 | Could the **visit** harm you? Login or personal data, journal publishers, banks, social media, sites known to refuse automated visits | safari-browser |
| 3 | More than 10 pages or files from one site? | Read the site's policy, then ask you |
| 4 | Do you need to see it? Working on the page together, or a capture that goes to someone else | safari-browser |
| 5 | Known owner, and a reason why it is low risk | agent-browser |
| – | None of these | agent-browser in isolation: one domain, no login, no downloads, reading only |

The full text is the [`optimal-browser` skill](plugins/optimal-browser/skills/optimal-browser/SKILL.md) in this repository. It triggers before a page is opened, whichever tool the agent was about to use.

**Safari comes with [Orca](https://github.com/stablyai/orca)**, if you have it. safari-browser does the work; Orca reads and presses the message boxes of a page (`confirm`, `alert`) when safari-browser cannot see them. It does not widen what the agent may press.

**Tests you keep and rerun** are a different job. Write those in [Playwright](https://playwright.dev); this rule is about an agent doing a task now.

## What is in this repository

A Claude Code plugin marketplace with one plugin of its own, the rule above, and entries for the two browser plugins where their authors publish them. Those two are not copied or wrapped, so updates come straight from each project.

| Plugin | Comes from |
|---|---|
| `optimal-browser` | this repository |
| `agent-browser` | `vercel-labs/agent-browser` |
| `safari-browser` | `PsychQuant/psychquant-claude-plugins`, folder `plugins/safari-browser` |

## Install

```bash
claude plugin marketplace add OptimalBrowser/optimal-browser
claude plugin install optimal-browser@optimal-browser
claude plugin install agent-browser@optimal-browser
claude plugin install safari-browser@optimal-browser    # Mac only
```

The two browser plugins also need their command-line tools; see each project's page. If you already installed either of them from another marketplace, keep that one and skip it here.

## Status

Early. The rule was tested by giving it to fresh AI readers with 19 made-up situations; it has not been measured in daily use.

- [x] Marketplace that points to both plugins
- [x] An `optimal-browser` skill that holds the rule
- [x] Orca as the companion of safari-browser for message boxes (tried on two boxes, 2026-12-21)
- [ ] Move the `safari-browser` repository into this organization
- [ ] A record of which sites refused headless visits, with dates

## Where the idea comes from

Choosing the agent's tools for it, instead of leaving the choice to each tool, is part of what is called harness engineering:

- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)

## License

[MIT](LICENSE) © 2026 Che Cheng. agent-browser and safari-browser have their own licenses.
