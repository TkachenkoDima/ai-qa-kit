---
name: Never include local report file paths in Jira comments
description: Drop the trailing "📎 Report: <local path>" line from every Jira QA comment — it has no value for the audience reading the ticket.
type: feedback
---
When posting QA comments on Jira, **never include a line like "📎 Report: tests/qa-sessions/.../report.html"** (or any other reference to a local report path).

**Why:** the path is on my machine — Jira readers can't open it. It only adds noise. The HTML report exists for my own structuring/screenshots; the Jira comment must be self-contained with verdict, table, bugs, and re-test prompt as plain text.

**How to apply:** when drafting any Jira comment after manual QA, strip the report path footer before showing to user for approval. Same rule for round-N retests, bug filings, and smoke summaries.
