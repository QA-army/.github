<p align="center">
  <a href="https://www.qa.army/">
    <img src="https://raw.githubusercontent.com/QA-army/.github/main/profile/qa-army-cover.png" alt="QA.army — The Agentic QA Platform by Perirun" width="100%">
  </a>
</p>

# QA.army: The Agentic QA Platform

**Built by [Perirun](https://perirun.com). Run plain-language web and mobile verification locally at $0 under MIT, or scale PR gates, run memory, and verified draft fix PRs in QA.army Cloud.**

QA.army gives engineering teams and coding agents one canonical Test, Run, and Receipt contract from local self-hosting to cloud pull-request gates and sealed enterprise perimeters.

## Quick start

Install the agent skills into Claude Code, Codex, Cursor, or GitHub Copilot, then register the CLI:

```sh
# 1. Install Agent Skills (GitHub CLI or Skills CLI)
gh skill install QA-army/skills
# or point any agent at https://qa.army/skill.md

# 2. Install the QA.army CLI (Node.js 22+)
npm install -g https://github.com/QA-army/cli/releases/download/v0.2.12/qa-army-0.2.12.tgz
qa-army auth agent-register --email you@example.com
qa-army capabilities
```

Need a `$0` iOS Simulator, Android emulator, or browser session directly from a coding agent? Use [OpenDeviceRouter](https://github.com/QA-army/open-device-router) (`odr`).

## Public open-source surface

| Repository | Role in the stack | License & state |
| --- | --- | --- |
| [qa.army](https://github.com/QA-army/qa.army) | Self-hosted Agentic QA Platform: web UI, durable `Temporal` workflows, `PGlite`/Postgres run memory, Apache-2.0 `e2e` and `Midscene` runners, first-class `odr` device routing, and offline-verifiable receipts. | MIT, `v0.1` pre-release bootstrap |
| [open-device-router](https://github.com/QA-army/open-device-router) | `$0` device and browser session router (`odr`). Allocates local simulators/emulators, GitHub runners, or free-tier clouds under deterministic spend locks with `odr.receipt/v1` closure proofs. | MIT, `v0.1.0` pre-release (measured on public CI) |
| [cli](https://github.com/QA-army/cli) | `qa-army` (`qa`) command-line control plane for Projects, Test Groups, plain-language Tests, PR checks, and verifiable JSON Run receipts. | MIT, `v0.2.12` |
| [mcp](https://github.com/QA-army/mcp) | MCP stdio server connecting Claude Code, Cursor, Codex, and Windsurf to the canonical QA.army API with shared native keyring auth. | MIT, `v0.1.5` |
| [skills](https://github.com/QA-army/skills) | Installable `SKILL.md` instructions and setup contracts (`qa-army-cli`, `qa-army-test-writing`, `setup-pr-qa.md`) for coding agents. | MIT |
| [.github](https://github.com/QA-army/.github) | Organization profile, contributor operating contracts (`SOUL.md`, `AGENTS.md`), and shared issue label taxonomy. | Public profile |

`cli`, `mcp`, and `skills` stay lightweight standalone repositories so coding agents and CI runners can install them in seconds without pulling browser or worker runtimes. Unsupported operations return `REQUEST_CAPABILITY`, never a fabricated success.

## Deployment ladder (Rung 0 to Rung 4)

| Rung | Offer | What runs where | Price |
| --- | --- | --- | --- |
| **Rung 0 — Open Source** | [QA-army/qa.army](https://github.com/QA-army/qa.army) + [opendevicerouter.com](https://opendevicerouter.com) | Self-hosted web UI, `Temporal`, local memory, `e2e`/`Midscene` adapters, `odr` free-tier device router, unlimited local runs with your own model key | **$0 forever (MIT)** |
| **Rung 1 — Cloud Free** | [qa.army](https://www.qa.army/pricing) Free | **10 saved Tests + 100 one-time Cloud Runs** (no card, lifetime allowance, pauses cleanly at `0`), GitHub PR checks, `@qa.army` signup/OTP test inboxes | **$0** |
| **Rung 2 — Cloud Team** | [qa.army](https://www.qa.army/pricing) Starter & Pro | Unlimited saved Tests and seats (`$0` seat tax), shared monthly Run pool (`100` or `500` Runs/mo), Vercel preview checks, memory triage, human-reviewed draft fix PRs (rollout) | **$39/mo** · **$149/mo** |
| **Rung 3 — Dedicated Agent** | [qa.army](https://www.qa.army/pricing) Dedicated | `2,000` Runs/mo, isolated 24/7 cloud agent host, production-signal scout loop, dedicated SMS/OTP numbers, SSO | **$499/mo** |
| **Rung 4 — Sovereign Edge** | [perirun.com](https://perirun.com) | Air-gapped perimeter verification inside your VPC or on-prem hardware (`0` bytes leave the boundary) | **Talk to us** |

## What works today in QA.army Cloud

| Capability | State |
| --- | --- |
| Plain-language saved Web Test authoring | Available |
| Claimed WorkOS agent identity, REST API, CLI (`qa-army`), MCP (`stdio`), direct Web Runs | Available |
| Pull request verification | Regression and assisted dynamic suites (`DOGFOOD-PENDING` pilot) on qualifying [GitHub pull requests](https://docs.qa.army/github-pull-request-testing) with matching Vercel previews |
| One-prompt setup from a coding agent | In final production verification ([setup contract](https://github.com/QA-army/skills/blob/main/contracts/setup-pr-qa.md)) |
| Scheduled monitoring | [Repeating saved Tests via the API](https://docs.qa.army/production-monitoring) |
| Native Android and iOS build registration & execution | [Registered builds in a Mobile Project](https://docs.qa.army/platforms/mobile) (Pixel 9 Pro on Android 15; iPhone 16 Pro simulator on iOS 18.2) |
| Local Rung 0 CLI/MCP `--api-url` target & Verified Fix Draft PRs | In active rollout across `QA-army/qa.army` and QA.army Cloud |

## Links

- QA.army: [www.qa.army](https://www.qa.army/) · [Docs](https://docs.qa.army) · [Pricing](https://www.qa.army/pricing) · [Blog](https://www.qa.army/blog)
- OpenDeviceRouter: [opendevicerouter.com](https://opendevicerouter.com)
- Perirun (Sovereign Edge): [perirun.com](https://perirun.com)
- X: [@QAarmyAI](https://x.com/QAarmyAI) · Support: [support@qa.army](mailto:support@qa.army)
