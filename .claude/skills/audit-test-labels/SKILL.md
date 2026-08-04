---
name: audit-test-labels
description: 'Audit Testomat test case labels — find tests with missing or incorrect labels and fix them. Usage: /audit-test-labels [module-name or suite-id] (defaults to all modules)'
argument-hint: '[module-name or suite-id]'
user-invocable: true
allowed-tools: Agent
---

# Audit Test Labels

Quick audit to find and fix tests with missing or incorrect labels in Testomat.

Labels are error-prone (silently dropped by the API), so this skill exists as a standalone check.

## Input

- Optional: module name (e.g., `auth`, `checkout`) or suite ID
- If omitted, audits ALL modules

## Execution

Launch a `qa-test-creator` agent with:

```
Audit labels for: <module or "all modules">

1. Read adoptions/<project>/qa-config.yml to get workspace ID and feature label format
2. Read adoptions/<project>/qa-config.yml -> testomat.suite_to_module for suite list
3. Fetch all tests from the specified suites (use tests_list for each suite)
4. For each test, check it has exactly 3 labels:
   - feature-<workspaceId>:<value>   (where <value> is from domain pack modules)
   - type-<workspaceId>:<value>      (positive/negative/validation/security/edge-case)
   - coverage:<value>                (smoke/regression/extended)
5. Report findings:

## Label Audit Results

### Module: <name>
- Total tests: X
- Correct (3 labels): X
- Missing labels: X
- Wrong values: X

#### Tests Needing Fixes:
| Test ID | Title | Missing/Wrong Labels | Fix |
|---------|-------|---------------------|-----|

6. Ask user if they want to fix the issues
7. If "go" — apply fixes via tests_update with correct labels_ids
8. Spot-check 2-3 tests after fixing to verify
```

## Module-to-Suite Mapping

This is **project-specific** and lives in `adoptions/<project>/qa-config.yml`:

```yaml
testomat:
  workspace_id: "<your-workspace-id>"
  suite_to_module:
    auth: ["S-101", "S-102"]
    checkout: ["S-201", "S-202", "S-203"]
    # ... etc
```

If the project hasn't filled this out yet, fall back to discovering suites by name pattern (e.g. "AUTH-*", "CHK-*").
