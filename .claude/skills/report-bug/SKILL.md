---
name: report-bug
description: "File a bug to Jira from a QA testing session. Creates a Jira issue with severity, priority, steps to reproduce, AC reference, and screenshots. Usage: /report-bug [bug description or 'all' to file all bugs from latest report]"
argument-hint: "[bug description or 'all']"
user-invocable: true
allowed-tools: mcp__atlassian__createJiraIssue, mcp__atlassian__getJiraIssue, Read
---

# Report Bug to Jira

Creates Jira issues for bugs found during QA testing.

## Input

- **Single bug**: `/report-bug Login button unresponsive on Safari`
- **All bugs from report**: `/report-bug all` (reads latest HTML report)
- **From context**: `/report-bug` (uses bugs from current conversation)

## Execution

### Mode 1: File All Bugs from Report

If the user says "all" or there are bugs in the current testing session:

1. Read the latest report by walking `tests/qa-sessions/` and
   picking the session folder with the most recent `report.html` (by
   mtime). Sessions are nested under `<kind>/<id>/`.
2. Extract all bug cards
3. For each bug, present a preview:

```
## Jira Tickets to Create

| # | Title | Severity | Priority | AC Ref |
|---|-------|----------|----------|--------|
| BUG-001 | [title] | Major | High | AC-003 |
| BUG-002 | [title] | Minor | Medium | AC-007 |

Create these tickets? (yes/no)
```

4. On confirmation, create Jira issues using `mcp__atlassian__createJiraIssue`:
   - **Project**: from `adoptions/<project>/qa-config.yml` → `integrations.jira_project`
   - **Issue type**: `Bug`
   - **Summary**: Bug title
   - **Description**: Full bug card content (Jira wiki markup)
   - **Priority**: Map to Jira priority (High/Medium/Low)
   - **Labels**: `qa-testing`, feature label (from domain pack), `ai-qa` (for traceability)

### Mode 2: Single Bug

1. Ask for missing fields if not provided:
   - Steps to reproduce
   - Expected vs actual result
   - Severity and priority
   - Screenshot (if available)
2. Create single Jira issue

## Bug Description Format for Jira (wiki markup)

```
h2. Bug Details

_AC Reference:_ AC-XXX
_Severity:_ Major
_Priority:_ High
_Environment:_ <app/portal> (URL) | Chromium | 1920x1080 | <role>

h2. Steps to Reproduce

# Step 1
# Step 2
# Step 3

h2. Expected Result
Per AC X.Y: "exact quoted text"

h2. Actual Result
[specific observed behavior]

h2. Impact
[who affected, what broken]

h2. Console/Network Errors
[error text or "None observed"]

h2. API Details (for Backend bugs)
{code:none}
Request: METHOD URL
Body: ...
Response: STATUS
Response Body: ...
{code}

h2. Suggested Fix Area
[component or file path]

h2. Re-test Steps

# Pull latest from branch fix/<TICKET>
# Navigate to [URL]
# Verify [expected behavior]
```

## After Filing

Report back with links:

```
## Bugs Filed

| # | Jira Key | Title | Link |
|---|----------|-------|------|
| 1 | PROJ-XXX | [title] | https://<your-org>.atlassian.net/browse/PROJ-XXX |
```
