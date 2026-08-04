---
name: test-feature
description: 'Run a manual QA testing session on a feature. Reads spec from Confluence/Jira, plans test cases, executes via Playwright MCP browser, and generates an HTML report with bug cards. Usage: /test-feature <confluence-link-or-jira-ticket> [description]'
argument-hint: '<spec-link> [description]'
user-invocable: true
---

# Manual QA Feature Testing

Launches a full manual testing session using the `qa-manual-tester` agent.

## Input

The user provides:

- A Confluence page link or Jira ticket (feature spec / acceptance criteria)
- Optional: short description of what to focus on

Examples:

```
/test-feature https://<your-org>.atlassian.net/wiki/spaces/<SPACE>/pages/123456 "registration wizard flow"
/test-feature PROJ-226 "checkout 4-step wizard"
```

## Execution

Launch the `qa-manual-tester` agent.

Subagent type: `qa-manual-tester`

Prompt:

```
Manual QA testing session.

Feature spec: <link/ticket from user input>
Focus: <description from user input, if provided>

Session kind: <ticket | exploratory>
  - If the input contains a Jira ticket ID → kind=ticket, ticket=<ID>
  - Otherwise → kind=exploratory

Resolve the session folder FIRST (before Phase 0):
  tests/qa-sessions/<kind>/<id>/
where <id> is the ticket ID (ticket mode) or YYYY-MM-DDTHH-MM (exploratory).
Write meta.json into that folder before starting any other phase.

Execute the full 6-phase testing flow:
1. Phase 0: Ask the user which environment to test (and which front-end if multi-portal)
2. Phase 1: Spec Quality Gate — fetch primary spec, score against 8-criterion rubric (yes/partial/no → %), determine verdict (GREEN ≥75% / YELLOW 30-74% / RED <30%). If <GREEN, run supplement loop (max 2 rounds, accept Confluence/Jira/Testomat links). Check cross-module contradictions. Write spec-gate.json with verdict, scores, gaps, supplements, trust ceiling (YELLOW=60%, RED=35%). Never abort — always proceed with ceiling.
3. Phase 2: Extract and number acceptance criteria from the locked spec; cross-reference domain-pack
4. Phase 3: Present test plan with test cases mapped to AC — wait for user approval
5. Phase 4: Guide authentication (use fixture credentials from the kit's .env if available)
6. Phase 5: Execute each test case via Playwright MCP, collect evidence
7. Phase 6: Generate HTML report (Spec Quality section at top, trust ceiling applied), serve, present summary
8. Phase 7: Domain pack auto-learning — append findings to edge-cases.md, hallucination-prone.md, glossary.md based on session triggers

Important:
- Wait for user confirmation before starting execution (after Phase 3 test plan)
- Screenshots ONLY for bugs (FAIL/BLOCKED), never for PASS
- Every bug needs full bug card with all mandatory fields
- Check console for errors after each navigation
- Read adoptions/<project>/qa-config.yml for current environment URLs
- Read adoptions/<project>/domain-pack/ for domain context
- Use structured assertion phrasing — no prose claims
- All session output (report, artifacts, runlog, meta) lives in the
  resolved session folder tests/qa-sessions/<kind>/<id>/. Never write
  outside that folder — the kit is stateless.
```

## At Phase 3 — MANDATORY orchestrator behavior

When the agent stops at the Phase 3 plan gate, the orchestrator (calling Claude session) MUST:

1. **Re-render the full test plan in the MAIN chat** as plain markdown — do not rely on the agent's nested tool output being visible. The render must include:
   - Feature title + summary
   - Prerequisites (role, env, test data)
   - Spec gate verdict (GREEN / YELLOW / RED + score + trust ceiling if applicable)
   - **Full TC table** with columns: # | AC Ref | Description | Type | Priority | Role (if multiple)
   - Path to the saved `test-plan.json` so the user can open it in IDE for full detail
2. **Only then** call `AskUserQuestion` with the approve / edit / cancel options.

Never compress the plan to a one-liner like "agent proposes 14 TCs — approve?". The user is the human-in-the-loop and must see exactly what they're greenlighting before signing off. Same rule applies to `/explore` discovery plans.

## After Agent Completes

Present summary:

```
## Testing Session Complete

### Results
- Total test cases: X
- PASS: X | FAIL: X | BLOCKED: X

### Bugs Found
| # | Title | Severity | Priority |
|---|-------|----------|----------|

### Session
- Folder: tests/qa-sessions/<kind>/<id>/
- Report: tests/qa-sessions/<kind>/<id>/report.html
- Browser: http://localhost:8787/report.html

### Next Steps
- [ ] Review bug cards in report
- [ ] File bugs to Jira? (say "file bugs" to create Jira tickets)
- [ ] Record results in Testomat? (say "record results")
- [ ] Freeze passing flows as regression? (say "freeze as regression")
```
