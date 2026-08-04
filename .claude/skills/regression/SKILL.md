---
name: regression
description: 'AI-driven regression testing without autotests. Run, freeze, list, edit regression flows from the coverage ledger. Usage: /regression run <module|all|critical|flow-id> | /regression freeze <ticket> | /regression list [module] | /regression edit <flow-id>'
argument-hint: 'run <target> | freeze <ticket> | list [module] | edit <flow-id>'
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Agent, AskUserQuestion
---

# /regression — AI-Driven Regression

Regression test = **structured ledger entry** (JSON in `adoptions/<project>/ledger/regression/`), not code. The agent re-executes it via Playwright MCP on demand. QA can edit it in plain English.

No `.spec.ts` files. No CI suite to maintain.

## Pre-flight (every subcommand)

1. Resolve project. If multiple `adoptions/*/`, pick the most recently modified or ask the user.
2. Read `adoptions/<project>/qa-config.yml`. Need `regression_policy.expiry_days`, `regression_policy.critical_modules`, environment URLs, test-account env vars.
3. Verify `adoptions/<project>/ledger/` exists with `modules.json` and at least the `regression/` subdir. If missing, instruct the user to run `/domain-pack-bootstrap` first.

---

## `/regression run <target>`

Re-executes regression flows.

**Targets:**
- `<flow-id>` — single flow (e.g. `REG-AUTH-001`)
- `<module>` — all flows for one module (e.g. `auth`)
- `all` — every entry in `ledger/regression/`
- `critical` — entries with `criticality: critical` (plus modules from `critical_modules` config)

**Step 1: Load entries.**

Read all matching JSONs from `adoptions/<project>/ledger/regression/`. Filter by target. Exclude entries with `blocked_by_bug != null` AND that bug is still open in Jira (check via `mcp__atlassian__getJiraIssue`).

Show user a preview:

```
Running <N> regression flows for target "<target>":
  REG-AUTH-001  Login success                 critical   last pass: 3 days ago
  REG-AUTH-002  Login with MFA                critical   last pass: 3 days ago
  REG-CHK-005   Checkout 3-step               high       last pass: 14 days ago (STALE)
  ...

Estimated runtime: <sum of expected_runtime_minutes> min
Proceed? (yes/no)
```

Wait for `yes`.

**Step 2: Execute via qa-manual-tester (kind=regression).**

Launch `qa-manual-tester` subagent with:

```
Regression run session.

Target: <target>
Flow IDs: [<list of IDs>]

Resolve session folder: tests/qa-sessions/regression/<YYYY-MM-DD>-rN/
(rN auto-increments: r1, r2, ... if multiple regression sessions on the same day)
Write meta.json early.

For EACH flow ID:
1. Read adoptions/<project>/ledger/regression/<flow-id>.json
2. Login as preconditions.fixture_user using credentials from qa-config.yml auth.qa_test_accounts
3. Walk through steps[] in order:
   a. Execute action (navigate / click / fill / select / etc.) via Playwright MCP
   b. After each verify, collect required evidence (snapshot, network log, element-visible, value-match, row-assertion)
   c. Check negative_signals (console errors >= warn, 4xx/5xx, domain-specific signals)
4. Decide flow outcome:
   - All verifies pass + no negative signals → pass
   - Any verify fails → retry once (flake guard)
   - Still failing → fail; produce a bug candidate with snapshot + steps to reproduce
   - Cannot login or preconditions not met → blocked

After each flow:
- Update adoptions/<project>/ledger/regression/<flow-id>.json:
  - last_run = now
  - last_result = pass|fail|blocked
  - consecutive_passes: increment on pass, reset to 0 on fail
- Self-check evidence: every verify must have its declared evidence attached. If a verify lacks evidence, re-run the step. After 2 attempts mark blocked.

Generate aggregate report at <SESSION>/report.html with one block per flow:
- Status badge, runtime, evidence summary
- For failed flows: bug candidate card (filable via /report-bug)

Regenerate adoptions/<project>/ledger/_index.json after all writes.

Do NOT run Phase 7 (domain-pack auto-learning) for regression sessions — auto-learning is for ticket sessions only.
```

**Step 3: Summarize.**

After agent completes:

```
## Regression Run Complete

Target: <target>
Total flows: X
PASS: X | FAIL: X | BLOCKED: X
Total runtime: <min>

Failed flows:
| Flow ID | Title | Module | Bug candidate? |
|---------|-------|--------|----------------|

Report: tests/qa-sessions/regression/<YYYY-MM-DD>-rN/report.html
Open: http://localhost:8787/report.html

Next:
- [ ] Review failed flows
- [ ] /report-bug all to file failures as Jira tickets
- [ ] /regression edit <flow-id> if UI changed and the flow needs updating
```

---

## `/regression freeze <ticket>`

Converts successful manual run cases from a ticket into regression entries.

**Step 1: Load ticket entry.**

Read `adoptions/<project>/ledger/tickets/<ticket>.json`. If missing, instruct: "no ticket entry found — run `/test-feature <ticket>` first."

**Step 2: List PASS cases.**

Group by module. Present:

```
Ticket <TICKET> tested on <date>. Passing cases eligible to freeze as regression:

Module: auth (2 PASS cases)
  [a] AC1: Login with valid credentials
  [b] AC3: Logout clears session

Module: checkout (1 PASS case)
  [c] AC2: Add item to cart, see updated total

Which cases freeze as regression? (list letters, e.g. "a,c", or "all")
```

For each selected case, ask criticality:

```
Case "a" (AC1: Login with valid credentials) — criticality? (low/medium/high/critical)
```

**Step 3: Distill into regression entry.**

For each selected case, build a regression entry by reading the session's `runlog.json` and translating the executed steps into the `steps[]` schema. Each step must have:
- `action` in plain English
- `verify` in plain English
- `evidence` requirements derived from what was captured in the session

Generate entry ID:
- Read existing `adoptions/<project>/ledger/regression/REG-<MODULE>-*.json` files
- Find the highest NNN for this module
- New ID = `REG-<MODULE>-<NNN+1>` zero-padded to 3 digits

Write entry to `adoptions/<project>/ledger/regression/<ID>.json`. Use the template at `kit/templates/ledger-entry.template.json` as a starting structure; fill all fields. Set `last_run: null`, `last_result: null`, `consecutive_passes: 0`.

**Step 4: Update source ticket entry.**

Read `adoptions/<project>/ledger/tickets/<ticket>.json`, append the new regression IDs to its `frozen_specs` array, write back.

**Step 5: Show diff + baseline.**

Present each new entry to the user as readable text (not raw JSON). Ask:

```
Created <N> regression entries:
  REG-AUTH-007  Login with valid credentials  (criticality: critical)
  REG-CHK-012   Add item to cart              (criticality: high)

Run a baseline now to confirm they pass and set consecutive_passes=1? (yes/no)
```

If yes, invoke `/regression run` with the new IDs as target.

**Step 6: Regenerate index.**

Update `adoptions/<project>/ledger/_index.json`.

---

## `/regression list [module]`

Read every JSON under `adoptions/<project>/ledger/regression/`. Filter by `module` if provided.

Render as table:

```
## Regression Ledger — <project>

### Module: auth (5 entries)
| ID            | Title                | Criticality | Last result | Consecutive passes | Days since last run | Status   |
|---------------|----------------------|-------------|-------------|--------------------|---------------------|----------|
| REG-AUTH-001  | Login success        | critical    | pass        | 23                 | 1                   | active   |
| REG-AUTH-002  | Login MFA            | critical    | pass        | 12                 | 1                   | active   |
| REG-AUTH-003  | Logout clears session| high        | pass        | 8                  | 3                   | active   |
| REG-AUTH-007  | Password reset       | medium      | -           | 0                  | -                   | new      |
| REG-AUTH-012  | OAuth Google         | high        | fail        | 0                  | 2                   | blocked  |

### Module: checkout (...)
```

Sort within module: by `last_run` desc, with `null` last_run (new entries) at top.

Status column derived:
- `last_result == null` → `new`
- `blocked_by_bug != null` AND bug open → `blocked`
- `(now - last_run) > stale_warning_days` → `stale`
- otherwise → `active`

---

## `/regression edit <flow-id>`

Open a regression entry for plain-English editing.

**Step 1: Read entry.**

Read `adoptions/<project>/ledger/regression/<flow-id>.json`. If not found: error.

**Step 2: Present readable.**

```
REG-AUTH-007: Password reset
Module: auth | Criticality: medium | Last run: 2 days ago (pass)

Preconditions:
  User role: main
  State: logged out
  Fixture user: test-main@<project>.test
  Starting URL: https://dev.<project>.example/login

Steps:
  1. Action: click link "Forgot password?"
     Verify: forgot-password page loads
     Evidence: snapshot, url-match
  2. Action: fill "Email" with fixture user email
     Verify: email field shows value
     Evidence: snapshot, value-match
  3. Action: click button "Send reset link"
     Verify: success message "Check your inbox" visible
     Evidence: snapshot, element-visible:.success-message, network:POST /auth/reset:200

Negative signals:
  - console errors of severity >= warn
  - network 4xx or 5xx responses

What do you want to change? (plain English, or "cancel")
```

**Step 3: Apply edit via natural language.**

Examples user might say:
- "step 2 — verify should be: input shows masked email, not plain"
- "add a step after step 3: navigate to inbox and confirm email arrived"
- "remove step 1"
- "criticality is now high"
- "evidence on step 3 should also include element-visible:.confirmation-message"

Apply the edit. Show a JSON diff. Ask for confirmation.

**Step 4: Save + reset counter.**

On confirmation:
- Write modified JSON back
- Set `consecutive_passes: 0` (any edit invalidates the streak)
- Update `_index.json`

Offer to run baseline:

```
Saved REG-AUTH-007 with your edits. consecutive_passes reset to 0.

Run baseline now to verify the new flow passes? (yes/no)
```

---

## Cost expectations

| Item | Time | Tokens (approx) |
|------|------|-----------------|
| Single flow run (5-8 steps) | 5-8 min | ~50-100k |
| Critical suite (~20 flows) | 2-3 hours | ~1-2M |
| Full suite (~80 flows) | 10-12 hours | ~5-8M |
| Monthly regression budget (4 releases × full) | varies | ~$100-260 per project |

For large suites, run overnight or in chunks. Each flow is independent — interrupted runs resume from the next flow.

---

## What `/regression` does NOT do

- Does not generate `.spec.ts` files. There is no autotest output.
- Does not promote ticket cases automatically. Freeze is always explicit.
- Does not run on a schedule by itself. Use `/schedule` to wire a cron, or trigger from CI hooks.
- Does not modify ticket entries except to append to `frozen_specs` (freeze command only).
