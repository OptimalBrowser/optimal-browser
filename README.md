# optimal-browser

> **Browser-layer harness for AI agents.** Declarative backend metadata + context-aware routing across native Safari, Chromium (Puppeteer), and Playwright. Pick the right browser for the job — instead of forcing one tool to do everything.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: Early](https://img.shields.io/badge/Status-Early%20%2F%20WIP-orange.svg)](#current-status)

---

## The Problem

A general-purpose AI agent that automates browsers needs to handle three very different scenarios:

| Scenario | Best tool | Why |
|---|---|---|
| Logged-in production task (Apple ID, banking, social) | **Native Safari** | Real session, Keychain integration, undetectable to bot defense |
| Local dev iteration / Shiny / dashboard testing | **Chromium (Puppeteer)** | Fast, deterministic, rich DevTools |
| CI / Linux / cross-browser / fixture-based tests | **Playwright** | Headless, codegen, trace viewer, cross-OS |

No single backend wins. Forcing Puppeteer to authenticate against bot-defended sites loses every time. Forcing native Safari into a Linux CI runner is impossible. **The job is selection, not unification.**

Most "browser automation" frameworks pretend the choice doesn't exist. `optimal-browser` makes it explicit.

## What This Is

A Claude Code plugin marketplace that hosts:

1. **Backend plugins** — thin shells over each browser automation tool (`safari-browser`, `chrome-browser`, `playwright-browser`)
2. **A decision advisor** — the `optimal-browser` skill, which encodes the routing logic
3. **A frontmatter convention** — playbook skills declare their required backend via `backend:` metadata, so the harness picks correctly without runtime inference

## The Decision Tree

```text
Task arrives
    │
    ├─ Needs your real logged-in session? ─────────────→ safari (macOS only)
    │   (Apple ID, iCloud, Sign in with Apple, banks)
    │
    ├─ Target site has aggressive bot defense? ────────→ safari
    │   (Cloudflare BM, PerimeterX, DataDome)
    │
    ├─ Needs to run on Linux / CI / cross-OS? ─────────→ playwright
    │
    ├─ Needs deterministic test fixtures? ─────────────→ playwright
    │   (regression tests, snapshot tests)
    │
    ├─ Needs DevTools / trace viewer / codegen? ───────→ playwright
    │
    ├─ Local dev iteration / Shiny / dashboard? ───────→ chrome (agent-browser)
    │
    └─ Default ───────────────────────────────────────→ chrome (agent-browser)
```

This tree lives in code (the `optimal-browser` advisor skill) and accumulates real-world cases over time — which sites trigger anti-bot, which OAuth flows require Safari, which CI patterns need Playwright.

## Conceptual Foundation: Harness Engineering

`optimal-browser` is one slice of a broader practice called **Harness Engineering** — the discipline of building the environment an AI agent operates inside so that a fixed model produces reliable engineering output.

References:

- [OpenAI: Harness engineering — leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)

In that vocabulary, `optimal-browser` is the **scope subsystem** at the browser layer: it constrains which tool a playbook runs through, so the agent doesn't try to brute-force Puppeteer at a Cloudflare-defended site and burn an hour.

## Current Status

**Early / WIP.** This marketplace is being assembled incrementally:

- [ ] Migrate `safari-browser` plugin from upstream marketplace
- [ ] Author `optimal-browser` advisor skill (decision tree)
- [ ] Add `chrome-browser` plugin (thin wrapper over `agent-browser`)
- [ ] Add `playwright-browser` plugin (thin wrapper)
- [ ] Public `backend:` frontmatter convention for playbook skills
- [ ] CONTRIBUTING guide for adding a new backend
- [ ] First public release tag

See the [roadmap discussion](#roadmap) below.

## Install (placeholder)

Not yet published. When ready:

```bash
claude plugin marketplace add optimal-browser/optimal-browser
claude plugin install optimal-browser@optimal-browser
```

## Roadmap

| Phase | What | Status |
|---|---|---|
| 1 | Marketplace skeleton + `optimal-browser` advisor skill | in progress |
| 2 | Migrate `safari-browser` into the marketplace | planned |
| 3 | Wrap `agent-browser` as `chrome-browser` plugin | planned |
| 4 | Add `playwright-browser` plugin | planned |
| 5 | `backend:` frontmatter convention enforced across plugins | planned |
| 6 | First public release + documentation site | planned |

## Why Not One Backend To Rule Them All?

That's the question every general-purpose framework (Playwright, Puppeteer, Selenium) has implicitly answered "yes" to. They've succeeded for QA / CI / deterministic test use cases, but failed for authenticated daily-driver automation against modern bot defense. The trade-off they made (clean profile + WebDriver protocol) is precisely what makes them detectable.

`optimal-browser`'s answer is "no" — different jobs, different tools, intelligent selection. The cost is more plugins. The benefit is each plugin can do its one job extremely well.

## Contributing

Coming soon — once the marketplace is past Phase 2, a `CONTRIBUTING.md` will document how to:

- Add a new backend plugin (e.g., a Firefox adapter)
- Extend the decision tree with new routing rules
- Add a site-specific playbook with explicit `backend:` declaration

In the meantime, open an issue if you've hit a routing case the tree doesn't cover.

## License

[MIT](LICENSE) © 2026 Che Cheng
