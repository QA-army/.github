# Organization Agent Guidance (`QA-army`)

Operating contract for coding agents and maintainers editing `QA-army/.github` and public `QA-army` repositories built by [Perirun](https://perirun.com).

## Scope and source of truth

- `profile/README.md` is the public front door at `https://github.com/QA-army`. Keep `profile/qa-army-cover.png` intact unless explicitly replacing brand artwork.
- Keep descriptions synchronized with the five public product repositories: `qa.army`, `open-device-router`, `cli`, `mcp`, and `skills`.
- Read [SOUL.md](SOUL.md) before changing positioning or capability tables.

## Public surface architecture

1. **Standalone install surfaces stay separate.** Keep `cli`, `mcp`, and `skills` as independent lightweight MIT repositories so `gh skill install QA-army/skills`, `npx skills add QA-army/skills`, MCP stdio clients, and `qa-army` CLI installs remain fast and zero-bloat.
2. **One contract across rungs.** Keep terminology aligned across Rung 0 MIT self-hosting (`QA-army/qa.army` + `QA-army/open-device-router`), Rungs 1–3 `QA.army` Cloud (`www.qa.army`), and Rung 4 `Perirun` air-gapped enterprise deployments (`perirun.com`).
3. **Label what is live vs rolling out.** Distinguish shipped capabilities from `pre-release`, `DOGFOOD-PENDING`, `release validation pending`, or `planned` work. Never present roadmap items as generally available.

## Safety and hygiene boundaries

- Never commit credentials, tokens, internal infrastructure identifiers, local workstation paths, customer names, or private operational notes to any public repository.
- Preserve the shared 20-label taxonomy across public repositories (`bug`, `enhancement`, `documentation`, `good first issue`, `help wanted`, `question`, `accessibility`, `duplicate`, `invalid`, `wontfix`, `security`, `contract-parity`, `rung-0-oss`, `cloud-bridge`, `pr-gate`, `fix-pr`, `device-routing`, `runner`, `memory-temporal`, `agent-dx`).
- Verify every external URL and repository link before committing.
