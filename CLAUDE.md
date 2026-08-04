# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is the **AI-QA Kit** — an autonomous, internal-only toolkit of Claude Code agents/skills/memory rules/templates/docs. The kit lives in its own directory (typically `~/projects/ai-qa-kit/`) and stays there. It is **not copied into other repos**. It is also not an application — no build, no test suite, no lint step. Work here is almost entirely Markdown/YAML/JSON editing.

**One entry point, one config, one credential file:**

- One workspace — Claude Code is always launched from the kit root
- One `.mcp.json` at the kit root — wires all MCP servers (Atlassian, Testomat, Playwright, etc.)
- One `.env` at the kit root — gitignored, holds every credential the kit needs across every project, sectioned by project
- One `adoptions/<project>/` subdir per project being tested — holds that project's `qa-config.yml`, `domain-pack/`, and `ledger/`
- One `tests/qa-sessions/` at the kit root — all session output (reports, screenshots, runlogs) lands here

The projects under test are **external repos**. The kit only reads their URLs, credentials, and specs (via Confluence/Jira MCPs); it never modifies the project repos.

Stack assumption: Jira + Confluence + Testomat + Playwright MCP, web app target. Mobile and other test-management tools are out of scope.

The kit's persistent memory (coverage ledger, regression flows, module map) lives in `adoptions/<project>/ledger/` as plain JSON. Agents read and write those files directly via the `Read` / `Write` / `Edit` tools; there is no Node CLI. Conventions live in `.claude/memory/qa-ledger.md`.

When editing kit content, ask: "is this change generic enough for every adopting project?" If it leaks project-specific details (URLs, account names, domain terms), it belongs in `kit/templates/domain-pack/` as a *template*, not in an agent/skill prompt.

## Repository map (high signal only)

- `.claude/agents/*.md` — agent definitions with YAML frontmatter (`name`, `description`, `tools`, `model`). The `tools:` list controls which MCP/system tools the agent may call; keep it tight.
- `.claude/skills/<name>/SKILL.md` — user-invocable slash commands. Frontmatter requires `user-invocable: true` and an `argument-hint`. The SKILL body tells Claude which agent to launch and with what prompt.
- `.claude/memory/` — two flavors:
  - `qa-*.md` and `manual-qa-conventions.md` — workflow/report-structure rules with `paths:` frontmatter that scopes them.
  - `feedback_*.md` — portable discipline rules captured from real corrections. Naming convention `feedback_<topic>.md` is load-bearing.
- `kit/lib/coverage-ledger/` — README only. The ledger has no shipping code; agents read/write JSON directly per `docs/ledger-format.md`. The directory exists as a stable doc anchor.
- `kit/templates/` — files copied into adopting projects. `qa-config.yml.template` is the contract every adoption fills in; `domain-pack/` is the per-project "brain".
- `docs/` — technical contracts: `ledger-format.md` (ledger JSON schemas), `regression-workflow.md` (regression model + commands), `module-fingerprint-spec.md` (SPEC ONLY future work), plus `mcp-setup.md` (one-time MCP wiring) and `qa-onboarding.md` (day-to-day usage).
- `.mcp.json` — MCP server config at the kit root. References env vars via `${VARNAME}`; never hardcode tokens.
- `.env.example` / `.env` — **single source of truth** for credentials. Lives at the kit root (not per-project). `.env` is gitignored.

## Conventions that bite if missed

- **Community-use kit, not OSS.** Don't add anything that assumes public-registry distribution, external contributors, or open-source licensing flows.
- **Read the user's memory before answering.** User is a manual QA who wants plain-language explanations and no kit internals — keep responses non-technical when talking *to the user*, even though the kit's contents are technical.
- **No production targets.** The kit refuses to run against production by design. Don't add `prod:` environment blocks to templates or examples.
- **Evidence-anchored claims.** Agent prompts must require every PASS/FAIL to point to a snapshot/network log entry. Prose claims like "filter works correctly" are unacceptable. The rule is enforced inside the agent prompt itself (no external validator) — do NOT soften this rule.
- **Coverage-matrix gate.** Every `/test-feature` flow presents the test matrix and waits for explicit user `yes` before executing. Don't remove this gate.
- **One `.env` at the kit root.** All credentials — MCP tokens, per-project URLs, per-project test accounts — live here, sectioned by project, gitignored. There is no `.env.qa`, no per-project env file, no scattered secrets. Variable naming: `<PROJECT_SLUG_UPPER>_*` for project-scoped vars; bare names for MCP-shared vars (`CONFLUENCE_API_TOKEN`, `TESTOMATIO_API_TOKEN`, etc.). The `.env` is sourced once in `~/.zshrc` since the kit is the user's primary workspace.
- **Sanitization.** Before commits, confirm no real project names, URLs, Jira keys, Confluence space keys, or account emails remain. The reference implementation was scrubbed in commit `9da1d2b`; don't reintroduce.

## Common tasks in this repo

- Edit/extend an agent → `.claude/agents/<name>.md`. Keep tool lists minimal; the agent's frontmatter `tools:` is what Claude Code enforces.
- Add a feedback rule → new file `.claude/memory/feedback_<topic>.md`, follow the existing rule body structure (rule + **Why** + **How to apply**).
- Update a skill's behavior → `.claude/skills/<name>/SKILL.md`. The skill prompts an agent — don't duplicate agent logic inside the skill.
- Add a domain-pack section → `kit/templates/domain-pack/<file>.md` (template only; never include real project content).
- Update credential structure → edit `.env.example`; check `.mcp.json` references stay in sync.

## What this repo does NOT have

- No `package.json`, no Node/Python project to install. The MCP servers (`@modelcontextprotocol/server-filesystem`, `@playwright/mcp`, `@testomatio/mcp`, `@aasmal97/confluence-mcp-server`, `figma-developer-mcp`) are pulled by `npx` at runtime via `.mcp.json` — there are no local dependencies to install.
- No test runner, no lint config, no CI. Validation is read-the-diff-and-think-about-it.
- No state checked in under `adoptions/`. The directory is materialized by `/qa-init` when the kit is pointed at a new project; per-project content (`domain-pack/`, `ledger/`, `qa-config.yml`) is gitignored at the kit level — back it up via your team's preferred channel, not git.
