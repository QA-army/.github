<p align="center">
  <a href="https://www.qa.army/">
    <img src="https://raw.githubusercontent.com/QA-army/.github/main/profile/qa-army-cover.png" alt="QA.army: Self-hosted agentic QA platform and offline SHA-256 Run receipts" width="100%">
  </a>
</p>

# QA.army

**Verify web, mobile, and desktop releases before they merge, locally for $0 or in QA.army Cloud.**

[QA-army/qa.army](https://github.com/QA-army/qa.army) is a self-hosted QA platform with a local web UI, durable Temporal workflows, Playwright/`e2e` and Midscene runners, built-in `odr` device routing, and offline-verifiable SHA-256 Run receipts. Run it on your machine with your own model key, or connect coding agents and GitHub PRs to QA.army Cloud with zero test scripts to babysit.

## Try it locally (no account, no API key)

### 1. Verify a committed Run receipt in seconds (Node.js 24.8+ and Git)

```sh
git clone https://github.com/QA-army/qa.army.git
cd qa.army
npm ci
npm run verify:receipt
```

This Docker-free fixture confirms the offline CLI accepts a bound candidate and rejects missing, extra, tampered, symlinked, or wrong-candidate evidence.

### 2. Boot the full self-hosted stack (Docker Compose)

```sh
docker compose up -d --build --wait
QA_ARMY_OUT=first-run npm run quickstart
```

Open `http://127.0.0.1:4300` for the local Workspace UI, `http://127.0.0.1:4400` for the OpenAPI server, or `http://127.0.0.1:8233` for the Temporal UI. Every Run exports a `receipt.json` and evidence bundle you can verify offline with `./node_modules/.bin/qa-army-verify-receipt`.

## Measured benchmarks

Reproducible benchmarks live in [`QA-army/qa.army/bench`](https://github.com/QA-army/qa.army/tree/main/bench) and at [www.qa.army/benchmarks](https://www.qa.army/benchmarks).

- **Self-run `e2e-bench` dashboard track (`local-loopback`, not an official leaderboard entry):** `75.0%` balanced accuracy (`95%` CI `32.0%` to `100.0%`), `70.0%` bugs caught, `80.0%` clean passed, `80.0%` decoys passed, `0` false fails, `4` false passes, `11` no verdict, `90` attempts, `36 s` mean per attempt. Source: [`bench/E2E_BENCH.md`](https://github.com/QA-army/qa.army/blob/main/bench/E2E_BENCH.md).
- **Reproducible `$0`-infra suites:** `qa-bench`, Chromium `e2e` Run, CDP multi-bug capture, 0-LLM cache replay, offline SHA-256 receipt tamper rejection, Temporal + PGlite durable Run, and Apple Silicon stack boot. Source: [`bench/OPEN_BENCHMARKS.md`](https://github.com/QA-army/qa.army/blob/main/bench/OPEN_BENCHMARKS.md).

## Public open-source repositories

| Repository | Role in QA.army | License & latest release |
| --- | --- | --- |
| [QA-army/qa.army](https://github.com/QA-army/qa.army) | Self-hosted QA platform: local web UI, durable Temporal workflows, PGlite/Postgres run memory, `e2e` and Midscene runners, built-in `odr` routing, and offline SHA-256 Run receipts. | `AGPL-3.0-only` (workspace packages `MIT`) |
| [QA-army/cli](https://github.com/QA-army/cli) | Agent-first CLI (`qa-army` / `qa`) for authoring plain-language Tests, triggering PR checks, and inspecting verifiable Run receipts. | `MIT` · [`v0.2.16`](https://github.com/QA-army/cli/releases/latest) |
| [QA-army/mcp](https://github.com/QA-army/mcp) | MCP server (`stdio` plus hosted OAuth at `https://mcp.qa.army/mcp`) connecting Claude Code, Cursor, Codex, and Windsurf to QA.army. | `MIT` · [`v0.1.8`](https://github.com/QA-army/mcp/releases/latest) |
| [QA-army/skills](https://github.com/QA-army/skills) | Installable Agent Skills (`SKILL.md`) and setup contracts (`gh skill install QA-army/skills` or `https://qa.army/skill.md`). | `MIT` |
| [QA-army/open-device-router](https://github.com/QA-army/open-device-router) | Built-in device and browser session router (`odr`) for local simulators, GitHub runners, and free-tier clouds with spend locks. | `MIT` · [`v0.1.2`](https://github.com/QA-army/open-device-router/releases/latest) |
| [QA-army/.github](https://github.com/QA-army/.github) | Organization profile and contributor standards. | Public profile |

Install the companion CLI or skills in seconds without pulling browser runtimes:

```sh
gh skill install QA-army/skills
npm install -g https://github.com/QA-army/cli/releases/download/v0.2.16/qa-army-cli-0.2.16.tgz
npm install -g @qa-army/mcp@0.1.8
```

## Plans and deployment ladder

Every Cloud plan includes unlimited team members and Workspaces, GitHub PR checks, managed `@qa.army` signup email inboxes, and Verified Fix Draft PRs. Monthly Run allowances renew monthly (even on annual billing).

| Rung | Plan | Cloud Runs / mo | Saved Tests | Managed / BYOK concurrency | Retention | Price |
| --- | --- | --- | --- | --- | --- | --- |
| **0** | [Self-Hosted](https://github.com/QA-army/qa.army) | Unlimited (local) | Unlimited | Your machine | Yours | **$0 forever** (`AGPL-3.0-only`) |
| **1** | [Free](https://www.qa.army/pricing) | `100` / mo (renews monthly) | `10` | `2` / Uncapped | `30 days` | **$0** (no card) |
| **2** | [Hobby](https://www.qa.army/pricing) | `150` / mo | Unlimited | `2` / Uncapped | `90 days` | **$39/mo** (`$390/yr`) |
| **2** | [Startup](https://www.qa.army/pricing) | `750` / mo | Unlimited | `5` / Uncapped | `180 days` | **$249/mo** (`$2,490/yr`); launch offer `$149/mo` for the first 20 teams |
| **3** | [Boost](https://www.qa.army/pricing) | `3,000` / mo | Unlimited | `15` / Uncapped | `365 days` | **$499/mo** (`$4,990/yr`) |
| **4** | [Perirun](https://perirun.com) | Dedicated perimeter | Unlimited | VPC / on-prem | Yours | **Talk to us** |

1 Web Run equals 1 Run, 1 Mobile Run equals 2 Runs, and 1 opt-in Verified Fix Draft PR equals 5 Runs. Infrastructure errors without a trustworthy product verdict deduct 0 Runs.

## Links

- Platform: [www.qa.army](https://www.qa.army/) · [Pricing](https://www.qa.army/pricing) · [Benchmarks](https://www.qa.army/benchmarks) · [Docs](https://docs.qa.army) · [Blog](https://www.qa.army/blog)
- Sovereign Edge: [perirun.com](https://perirun.com)
- Community: [X (@QAarmyAI)](https://x.com/QAarmyAI) · [Discord](https://discord.gg/8RVerm2eF) · [support@qa.army](mailto:support@qa.army)
