---
name: update-test-artifacts
description: 'Update all QA artifacts (test cases, test plan, test strategy) when user stories change. Reads specs, diffs against existing tests, generates document updates for copy-paste, and applies Testomat changes. Usage: /update-test-artifacts <confluence-links-or-jira-tickets> [description of what changed]'
argument-hint: '<confluence-links> [change description]'
user-invocable: true
allowed-tools: Agent
---

# Update Test Artifacts from Spec Changes

When user stories change, this skill updates **all three QA artifacts** by launching two specialized agents **in parallel**.

## Input

The user provides:

- Confluence page links (user stories that changed) and/or Jira ticket IDs
- Optional: short description of what changed

Example:

```
/update-test-artifacts https://<your-org>.atlassian.net/wiki/spaces/<SPACE>/pages/123 "registration now has 6 statuses instead of 4"
```

## Execution

Launch **two agents in parallel** in a single message:

### Agent 1: `qa-test-creator` — Testomat Test Cases

Subagent type: `qa-test-creator`

Prompt:

```
User story changes: <links and description from user input>

Follow these phases:

Phase 1: Read & Analyze (DO NOT modify anything yet)
1. Read each provided Confluence page using the Atlassian MCP
2. Identify affected module(s) by mapping to suite structure in adoptions/<project>/qa-config.yml (testomat.suite_to_module)
3. Fetch existing tests from affected Testomat suites using get_tests(suite_id)
4. Diff spec against existing tests — identify: outdated, missing, obsolete, unchanged

Phase 2: Present Change Plan (STOP and report back)
Report the diff as:
- Tests to UPDATE: test ID, current title, issue, proposed change
- Tests to CREATE: suite, title, priority, labels, reason
- Tests to DELETE: test ID, title, reason
- Tests verified as current (no changes needed)

Do NOT apply changes yet — just report the plan.
```

### Agent 2: `qa-doc-updater` — Test Plan & Test Strategy

Subagent type: `qa-doc-updater`

Prompt:

```
User story changes: <links and description from user input>

Read the changed specs from Confluence, then read the current Test Plan and Test Strategy
(page IDs from adoptions/<project>/qa-config.yml -> integrations.confluence_qa_pages).

Apply the spec changes and write complete updated .txt files:
- /tmp/test_plan_updated.txt
- /tmp/test_strategy_updated.txt

Report back which sections were changed in each document.
```

## After Both Agents Complete

Present a unified summary:

```
## Update Summary

### Test Cases (Testomat)
- X tests to update, Y to create, Z flagged for deletion
- [Waiting for your "go" to apply]

### Test Plan
- Sections changed: X, Y
- File: /tmp/test_plan_updated.txt
- Paste into: https://<your-org>.atlassian.net/wiki/spaces/<SPACE>/pages/<TEST_PLAN_ID>

### Test Strategy
- Sections changed: X, Y
- File: /tmp/test_strategy_updated.txt
- Paste into: https://<your-org>.atlassian.net/wiki/spaces/<SPACE>/pages/<TEST_STRATEGY_ID>
```

When the user says "go" / "yes" / "proceed", launch the `qa-test-creator` agent again (resume if possible) to apply the Testomat changes.

## Rules

- NEVER modify Confluence — it is READ ONLY
- Test cases: apply all 3 labels (feature, type, coverage), present for approval before applying
- Documents: write COMPLETE .txt files (not partial sections), user copy-pastes entire file
