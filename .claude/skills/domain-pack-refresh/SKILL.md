---
name: domain-pack-refresh
description: 'Monthly catch-up for the domain pack. Scans Confluence + Jira for content newer than the last bootstrap and appends new findings. Designed to run unattended on a schedule. Usage: /domain-pack-refresh [project-name]'
argument-hint: '[project-name]'
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, mcp__atlassian__getConfluencePage, mcp__atlassian__searchConfluenceUsingCql, mcp__atlassian__getPagesInConfluenceSpace, mcp__atlassian__getJiraIssue, mcp__atlassian__searchJiraIssuesUsingJql, mcp__testomatio__suites_list, mcp__testomatio__tests_search
---

# /domain-pack-refresh — Catch up on new spec content

**Purpose:** `domain-pack-bootstrap` captures a snapshot at adoption time. Two months later, Confluence has new pages, Jira has new closed bugs, and the pack is stale. This skill incrementally pulls in only what's new since the last refresh, without re-scanning what's already covered.

Designed to run unattended. Safe to schedule via `/schedule` or `/loop` weekly/monthly.

---

## Pre-flight

1. Resolve project: argument, or most recent `adoptions/<X>/` if omitted.
2. Read `adoptions/<project>/qa-config.yml`. Need confluence space, jira project.
3. Determine the **cutoff date**:
   - Read `adoptions/<project>/domain-pack/.last-refresh` (ISO date) if it exists.
   - Otherwise, fall back to `adoptions/<project>/domain-pack/README.md` → `Last updated:` line.
   - Otherwise, default to 30 days ago.

---

## Pass A — Confluence delta

Query pages modified since cutoff:

```
CQL: space = "<KEY>" AND lastmodified >= "<cutoff-date>" ORDER BY lastmodified DESC
```

Cap at 50 results. For each:

1. `getConfluencePage` full body.
2. Apply the same extraction rules as `domain-pack-bootstrap` Pass 2 (terms, journeys, edge-cases, compliance).
3. De-dupe against existing `domain-pack/*.md` content — if a term/scenario already exists, skip.
4. New findings → append under `## Refresh <YYYY-MM-DD>` section in each affected file.

---

## Pass B — Jira delta

JQL:

```
project = <JIRA_PROJECT_KEY> AND issuetype = Bug AND status in (Closed, Done, Resolved) AND resolved >= "<cutoff-date>" AND priority in (High, Highest, Critical) ORDER BY resolved DESC
```

Cap at 30. Convert to edge-case entries the same way as bootstrap Pass 4. De-dupe against existing `edge-cases.md`.

---

## Pass C — Stale-content audit (lightweight)

For each entry in `glossary.md` and `critical-journeys.md` with a `<!-- src: confluence/page/<id> -->` comment:

1. If source page is in the modified-since-cutoff set: re-fetch and compare against current entry. If meaning has changed materially, flag in the report (do NOT auto-edit — let a human review).

Output: list of N stale entries, with source link, current text, and suspected new meaning.

---

## Write phase

1. Append new entries to each file under `## Refresh <YYYY-MM-DD>` section.
2. Update `adoptions/<project>/domain-pack/.last-refresh` with today's ISO date.
3. Update `adoptions/<project>/domain-pack/README.md` `Last updated:` line.

---

## Final report

```
Domain pack refresh for <project> — cutoff <YYYY-MM-DD>

Confluence:  <N> pages modified, <X> new entries extracted
Jira:        <M> bugs resolved, <Y> new edge cases
Stale audit: <S> entries flagged for human review (see below)

Files updated:
  glossary.md           +<N>
  critical-journeys.md  +<N>
  edge-cases.md         +<N>
  compliance.md         +<N>

Stale entries needing review:
  • <term/journey> — source page changed: <quote of new vs old>
  • ...

Next refresh recommended: <YYYY-MM-DD> (30 days out)
```

If nothing changed: `No content newer than <cutoff>. Pack is current.`

---

## Scheduling

Recommended cadence: monthly. To schedule:

```
/schedule create "0 9 1 * *" /domain-pack-refresh <project>
```

(First of each month at 09:00 local.)

---

## What this skill does NOT do

- Does not touch entries written by `qa-manual-tester` Phase 7 (session auto-additions). Those have `<!-- src: session ... -->` comments and are considered ground truth.
- Does not auto-overwrite human-edited content even if the source spec changed. Flags it for human review instead.
- Does not run a full app crawl. For that, run `/domain-pack-bootstrap --mode=deep` manually.
