---
name: QA bug guidelines
description: 'QA bug report field guidelines: severity/priority levels, environment format, impact on other areas, re-test prompt format.'
type: convention
paths:
  - 'tests/qa-sessions/**'
---

# QA Bug Report Field Guidelines

Detailed guidelines for mandatory bug report fields. Used by `/report-bug` skill and `qa-manual-tester` agent.

## Severity & Priority Levels

### Severity (Technical Impact)

| Severity     | Meaning                                   |
| ------------ | ----------------------------------------- |
| **Critical** | Feature broken, data loss, security issue |
| **Major**    | Core flow impaired, no workaround         |
| **Minor**    | Works with issues, workaround exists      |
| **Trivial**  | Cosmetic only, no functional impact       |

### Priority (Business Urgency)

| Priority   | Meaning                                  | When to Use                           |
| ---------- | ---------------------------------------- | ------------------------------------- |
| **High**   | Must be fixed before release             | Blocks release, affects critical flow |
| **Medium** | Should be fixed, but release can proceed | Important but not blocking            |
| **Low**    | Can be fixed in future iterations        | Nice to have, low business impact     |

**Note:** Severity and Priority are independent. A bug can be Major Severity but Low Priority (e.g., affects a rarely-used feature), or Minor Severity but High Priority (e.g., typo on landing page).

## Environment Format

The **Environment** field is MANDATORY and must specify:

- **Environment name** — e.g., "DEV", "STAGE" (from `qa-config.yml` environments section)
- **Full URL** — the actual URL the user was on
- **Portal / App** — if the product has multiple front-ends, specify which one
- **Browser and version** — e.g., "Chromium 130", "Firefox 120"
- **Viewport** — e.g., "1920x1080", "1366x768"
- **User role** — from the project's domain pack glossary

### Generic example:

```
Environment: DEV Client App (https://dev.example.com) | Chromium 130 | 1920x1080 | <Role> role
```

**Note:** If the product has multiple portals (e.g. Client + Admin), always specify which one — affects reproducibility.

## Impact on Other Areas — Guidelines

This field describes potential side effects and dependencies. Consider:

- **Shared components** — Does this bug affect a component used elsewhere?
- **Common utilities** — Is there shared logic (API calls, helpers) that could be impacted?
- **Related features** — Could this bug appear in similar flows?
- **Data consistency** — Could this affect data used by other modules?

### Examples:

```
Impact on Other Areas: This bug affects the shared StatusBadge component, which is
used in the List, Details, and My Items pages. The same issue may appear there.

Impact on Other Areas: The bug is in the date formatting utility, which is
used across the entire application. All date displays could be affected.

Impact on Other Areas: This affects only the Details page. No shared logic is
involved. No impact on other areas expected.
```

## Re-test Prompt — Guidelines

The **Re-test Prompt** is a ready-to-use instruction for the developer to verify the fix. It should:

- Specify the branch name to pull from
- Include exact steps to reproduce the original bug scenario
- Describe the expected behavior after the fix
- Be copy-pasteable by the developer

### Generic example:

```
Re-test Prompt:

After pulling the latest changes from fix/<TICKET-ID>, verify the fix:

1. Open <ENV_URL>/<path> (<ENV> environment)
2. <Action 1>
3. <Action 2>
4. <Verify expected behavior>
5. <Verify persistence after refresh>

Expected: <state X> should be shown and remain after refresh.
```

## Artifacts

```
tests/
  reports/YYYY-MM-DD-feature-name.html
  screenshots/feature-name/
    bug-001-description.png
    bug-002-description.png
```
