# AI-QA Kit

Autonomous AI-driven QA toolkit. Runs from its own directory; points at external projects via `adoptions/<project>/qa-config.yml`. Stack assumption: **Jira + Confluence + Testomat + Playwright MCP**, web apps only.

## Repository layout

```
ai-qa-kit/
├── README.md
├── CLAUDE.md                             ← top-level kit instructions
├── .mcp.json                             ← MCP server config
├── .env.example                          ← credentials template (copy to .env, gitignored)
│
├── .claude/                              ← Claude Code discovers automatically
│   ├── agents/                           ← qa-* agents
│   ├── skills/                           ← /test-feature, /regression, /qa-init, etc.
│   └── memory/                           ← workflow rules + feedback rules
│
├── kit/
│   ├── lib/
│   │   └── coverage-ledger/              ← convention reference (agents read/write JSON directly)
│   └── templates/
│       ├── qa-config.yml.template
│       ├── domain-pack/                  ← glossary, journeys, edge-cases, hallucination-prone
│       └── ledger-entry.template.json
│
└── docs/
    ├── mcp-setup.md                      ← one-time MCP wiring
    ├── qa-onboarding.md                  ← day-to-day usage
    ├── ledger-format.md                  ← ledger JSON schemas
    ├── regression-workflow.md            ← regression model + commands
    └── module-fingerprint-spec.md        ← SPEC ONLY (future)
```

Two directories materialize per project (both gitignored):

```
adoptions/<project>/                      ← per-project state
├── qa-config.yml
├── domain-pack/
└── ledger/

tests/qa-sessions/                        ← per-run output
├── <TICKET-ID>/<timestamp>/
├── regression/<date>-rN/
└── exploratory/<timestamp>/
```

## Quick start

```bash
git clone <repo-url> ~/projects/ai-qa-kit
cd ~/projects/ai-qa-kit
cp .env.example .env
```

Follow [docs/mcp-setup.md](./docs/mcp-setup.md) (~15-25 min, one-time). Then open Claude Code from the kit root and follow [docs/qa-onboarding.md](./docs/qa-onboarding.md) for the day-to-day workflow.

Quick version:

```
/qa-init          # adopt the kit on a new project (~30 min, once)
/qa-doctor        # verify everything's wired + auto-fills domain pack
test <TICKET-ID>  # daily: test any ticket
```
