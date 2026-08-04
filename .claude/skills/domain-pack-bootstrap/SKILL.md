---
name: domain-pack-bootstrap
description: 'Auto-fill the domain-pack from Confluence + Jira + Testomat + app crawl. Runs at the end of /qa-init by default; can also be invoked manually to refresh from scratch. Usage: /domain-pack-bootstrap [project-name] [--mode=deep|quick]'
argument-hint: '[project-name] [--mode=deep|quick] [--skip=confluence,jira,testomat,app]'
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion, mcp__atlassian__getConfluencePage, mcp__atlassian__searchConfluenceUsingCql, mcp__atlassian__getConfluenceSpaces, mcp__atlassian__getPagesInConfluenceSpace, mcp__atlassian__getConfluencePageDescendants, mcp__atlassian__getJiraIssue, mcp__atlassian__searchJiraIssuesUsingJql, mcp__testomatio__suites_list, mcp__testomatio__suites_get, mcp__testomatio__tests_list, mcp__testomatio__tests_get, mcp__testomatio__tests_search, mcp__playwright__browser_navigate, mcp__playwright__browser_snapshot, mcp__playwright__browser_evaluate, mcp__playwright__browser_close, mcp__figma__get_figma_data
---

# /domain-pack-bootstrap — Auto-fill the project's domain pack

**Purpose:** Eliminate the manual step of "QA-lead sits and writes glossary / journeys / edge-cases by hand". After this skill runs, all 5 domain-pack files contain real, project-specific draft content extracted from existing artifacts (Confluence, Jira, Testomat, the running app).

Reality check the AI must communicate: this is a **draft**. Realistic auto-fill quality is 60-90% depending on how well-documented the project is. The remaining gap fills itself organically over the next 2-4 weeks as `qa-manual-tester` writes back to `edge-cases.md` and `hallucination-prone.md` from real sessions.

---

## Invocation modes

- **Auto** — called by `/qa-init` after Phase 5 (E1-E5). Runs in `--mode=quick` unless user opts in to deep.
- **Manual** — user runs `/domain-pack-bootstrap` when they want to refresh from scratch on an existing project (overwrites only AI-generated content; preserves manually-edited sections marked with `<!-- manual: keep -->`).

Arguments:
- `[project-name]` — defaults to the most recent `adoptions/<X>/` directory if omitted
- `--mode=quick` — Confluence + Jira + Testomat + Figma passes only; skips app crawl (~10-15 min, ~50-100k tokens)
- `--mode=deep` — all passes including Playwright crawl (~30-45 min, ~200-400k tokens)
- `--skip=<sources>` — comma-separated list to skip specific passes (e.g. `--skip=figma,jira`)

---

## Pre-flight

1. Resolve project name. If omitted, run `ls -t adoptions/ | head -1`. If `adoptions/` is empty, stop with: `No adoption found. Run /qa-init first.`
2. Read `adoptions/<project>/qa-config.yml`. Extract:
   - `integrations.confluence_space_key`
   - `integrations.jira_project`
   - `integrations.testomat.workspace`
   - `environments.dev.client_url` (and admin_url if multi-portal)
   - `auth.qa_test_accounts.*` (need one for app crawl in deep mode)
3. Confirm `adoptions/<project>/domain-pack/` exists with the 5 template files. If not, copy from `kit/templates/domain-pack/` first.
4. **Idempotency check.** For each of the 5 files, detect whether content is still pure template (look for `<Term>`, `<Role>`, `EC-NNN`, `HP-NNN` placeholder markers) vs already has real content. If real content exists, ask:

   > `<file>` already has content. (a) merge new findings (default), (b) overwrite, (c) skip this file. Choose for each:

   Default to merge for all if user says `merge all`.

---

## Pass 1 — Confluence inventory (5-10 min)

**Goal:** map the space, pick high-signal pages, skip noise.

1. Use `getPagesInConfluenceSpace` for `<CONFLUENCE_SPACE_KEY>`. Pull all page titles + IDs + last-modified dates. Cap at 500 pages; if more, sort by last-modified desc and take top 500.
2. Classify each page by title heuristics:
   - **High signal** (read fully in Pass 2): titles matching `glossary|terms|dictionary|domain|roles|permissions|status|state|architecture|overview|user.flow|journey|happy.path|spec|requirements|ADR|design.doc`
   - **Medium signal**: titles with feature/module names from `qa-config.yml modules` section (if present)
   - **Low signal / skip**: titles matching `meeting|standup|retro|notes|sprint.\d+|daily|sync|1:1`
3. Cap Pass 2 input at **30 pages**. If high-signal count exceeds 30, prefer the most-recently-modified.
4. Emit interim count: `Inventory: <N> total pages, <H> high-signal, <M> medium, <L> noise. Pass 2 will deep-read <min(H+M, 30)>.`

If `searchConfluenceUsingCql` is available, ALSO run two CQL queries to catch implicit glossary content:
- `space = "<KEY>" AND text ~ "definition" ORDER BY lastmodified DESC` (top 10)
- `space = "<KEY>" AND text ~ "user role" ORDER BY lastmodified DESC` (top 10)

Dedupe against the inventory list.

---

## Pass 2 — Confluence deep read → glossary, journeys, edge-cases, compliance (15-25 min)

For each page from Pass 1's selected set, call `getConfluencePage` (full body). Extract:

**Glossary candidates** — for `glossary.md`:
- Definition patterns: `"X is a/the …"`, `"X — …"`, `"X means …"`, headings followed by a one-paragraph definition
- All-caps status codes: `[A-Z][A-Z0-9_]{2,}` appearing >= 2 times across pages
- Role names: terms appearing near `permission|role|access|allowed to|can only`
- Acronyms: 2-4 letter all-caps followed by `(<expansion>)` pattern

Output format strictly matches `kit/templates/domain-pack/glossary.md`. One line per term, source-page link as HTML comment after the entry.

**Journey candidates** — for `critical-journeys.md`:
- Numbered step lists (`1. … 2. … 3. …`) inside pages titled with `flow|journey|happy path|user story|registration|onboarding|checkout`
- Each candidate becomes a `J-NNN` entry. Mark `Frequency: <unknown — needs review>` and `Business cost of failure: <unknown — needs review>` rather than guessing.

**Edge case candidates** — for `edge-cases.md`:
- "Known issues" / "Limitations" / "Edge cases" sections in any page → direct extraction
- Conditional language: "if user", "when X fails", "in case of", "unless" → potential edge cases (lower confidence, mark `EC-?` prefix)

**Compliance items** — for `compliance.md`:
- Sections matching `GDPR|HIPAA|PCI|SOC2|audit|consent|retention|encryption|MFA|2FA`
- If `qa-config.yml` already records a `compliance_requirement` (from `/qa-init` Q10), prioritize that section template; otherwise leave compliance.md as-is (or delete if user answered "None" in /qa-init).

**De-duplication:**
- Glossary: case-insensitive on the term. Pick the longest definition.
- Journeys: title similarity > 0.85 → merge into one entry, concatenate step lists.
- Edge cases: scenario text similarity > 0.7 → keep highest-confidence one.

Emit interim count: `Pass 2 extracted: <N> terms, <J> journeys, <E> edge-case candidates.`

---

## Pass 3 — Testomat suites → critical journeys + module map (3-5 min)

If `testomat.workspace` is set in `qa-config.yml`:

1. `mcp__testomatio__suites_list` for the workspace. Pull root suites.
2. For each root suite, `mcp__testomatio__suites_get` to get title + description + child count.
3. Treat root suites as **module candidates**. Cross-reference with `qa-config.yml modules` and propose additions.
4. For each root suite with a description that reads like a flow, promote it to a `J-NNN` entry in `critical-journeys.md` (or merge if a Pass-2 journey already covers it).
5. `mcp__testomatio__tests_search` for tests labeled `critical` or `smoke` (if labels exist). Each becomes a journey draft.

**Pass 3.5 — Write `modules.json` to the ledger.**

Build the modules map per `docs/ledger-format.md` schema and write it to:

```
adoptions/<project>/ledger/modules.json
```

Format:

```jsonc
{
  "<module-name>": {
    "routes": [],                          // empty; fills as /test-feature observes nav
    "endpoints": [],                       // empty; fills as /test-feature observes network
    "owner_team": null,                    // null unless qa-config has it
    "testomat_suite": "<root suite ID>",
    "status": "active"
  }
}
```

Module name comes from the root suite's title, normalized to kebab-case. If a `modules` block exists in `qa-config.yml`, merge — don't overwrite.

Create `adoptions/<project>/ledger/tickets/` and `adoptions/<project>/ledger/regression/` as empty directories (so the structure exists for `qa-manual-tester` and `/regression` to write into later).

Write an initial `_index.json` with zero totals:

```jsonc
{
  "generated_at": "<ISO 8601>",
  "totals": {
    "tickets_tested": 0,
    "regression_entries": 0,
    "regression_active": 0,
    "regression_blocked": 0,
    "modules_active": <count>,
    "modules_deprecated": 0
  },
  "by_module": {},
  "stale_tickets": [],
  "blocked_regression": []
}
```

Emit: `Pass 3: <M> modules identified, <J> Testomat-anchored journeys added. Ledger initialized at adoptions/<project>/ledger/.`

If Testomat is empty or returns no suites: skip the Testomat-specific extraction but still create the empty ledger structure (with `modules.json` containing whatever modules came from Pass 2).

---

## Pass 4 — Jira closed bugs → edge cases (5-10 min)

JQL:

```
project = <JIRA_PROJECT_KEY> AND issuetype = Bug AND status in (Closed, Done, Resolved) AND priority in (High, Highest, Critical) AND created >= -180d ORDER BY created DESC
```

Cap at 50 results via `searchJiraIssuesUsingJql`. For each:

1. Read title + description + resolution.
2. Extract the trigger pattern. Examples:
   - "Filter returned 0 rows for date range > 30 days" → EC: empty result with extreme date range
   - "Token expired after 24h, no clear error" → EC: expired-session UX
3. Convert each to an `EC-NNN` entry in `edge-cases.md`. Include `**Historical bug:** <JIRA-KEY>` line.

De-dupe against Pass-2 edge cases by scenario similarity.

Emit: `Pass 4: <E> edge cases from <N> reviewed Jira bugs.`

---

## Pass 5 — App crawl (deep mode only, 10-15 min)

Only runs if `--mode=deep` and a test account is available in `qa-config.yml`.

1. Resolve a usable `qa_test_account` with the lowest-privilege role (to avoid touching admin-only pages). Source email/password from env vars referenced in qa-config.
2. `browser_navigate` to `environments.dev.client_url`.
3. Log in (sign-in form interaction — standard email/password).
4. `browser_snapshot` of the post-login dashboard.
5. Extract visible navigation: top nav, sidebar, primary menu items. Use `browser_evaluate` with a small DOM-scraping snippet to enumerate `<a>`, `<nav>`, `[role="navigation"]` links and labels.
6. For each top-level nav item, navigate, snapshot, capture URL + title.
7. Build a **site map** with `<URL> → <label> → <observed elements>`.
8. Cross-reference with Pass 2 journey candidates. Mark journeys where the entry URL was confirmed in the live app vs journeys that reference paths the AI never reached.
9. Write the site map to `adoptions/<project>/domain-pack/site-map.md` (new file, not in the original 5).
10. Close the browser when done.

Stop conditions: if login fails twice, skip the rest of Pass 5 and note `App crawl skipped: login failed`. Do NOT try password resets, do NOT create accounts, do NOT click destructive actions (`delete`, `remove`, `archive`, `pay`, `submit`).

Emit: `Pass 5: <P> pages crawled, <C> Pass-2 journeys verified against live app.`

---

## Pass 6 — Figma design system (1-3 min)

**Goal:** if the project uses Figma, seed the glossary with the design-system vocabulary (component names, variants, color/typography tokens) so the kit speaks the same UI language as designers.

Trigger:
1. Read `qa-config.yml`. If `integrations.figma.design_system_url` is set, use it.
2. Otherwise, prompt the user once:

   > Does the project have a Figma design system file? Paste the URL or "skip":

   Validate URL format (`figma.com/...`). If "skip" — record `figma_pass: skipped (no URL provided)` and continue. If URL provided — offer to persist it into `qa-config.yml` under `integrations.figma.design_system_url` for future bootstraps.

3. Check `FIGMA_API_KEY` is set in env. If missing — emit `Pass 6 skipped: FIGMA_API_KEY not in .env. Add it and re-run /domain-pack-refresh.` and continue without aborting.

If trigger fires:

1. Extract `fileKey` from the URL. If a specific `?node-id=` is present, pass it to scope the fetch; otherwise fetch the whole file.
2. Call `mcp__figma__get_figma_data` with `fileKey` (and optional `nodeId`).
3. Walk the returned document tree. Extract:
   - **Components** — nodes of type `COMPONENT` or `COMPONENT_SET`. For each: name, variant property names + values (e.g. `Button` with variants `state=default|hover|disabled`, `size=sm|md|lg`).
   - **Color styles** — entries in `styles` block of type `FILL`. Capture name + hex value.
   - **Text styles** — entries in `styles` block of type `TEXT`. Capture name + fontSize + fontWeight.
   - **Page titles** — top-level `CANVAS` node names (Figma's "pages"). These often map to feature areas.
4. De-duplicate: case-insensitive on component name. Keep the most variants per component.

**Write to `glossary.md`:**

Append a section (or update if it already exists, by matching the heading):

```markdown
## Design System (Figma)

**Source:** <figma-url> <!-- src: figma/<fileKey> -->
**Last synced:** <YYYY-MM-DD>

### Components
- **<ComponentName>** — variants: <prop1>=<v1|v2|v3>; <prop2>=<vA|vB>. <!-- src: figma/<fileKey>/node/<nodeId> -->

### Color tokens
- **<TokenName>** — <hex>. <!-- src: figma/<fileKey> -->

### Text styles
- **<StyleName>** — <fontFamily> / <fontSize>px / weight <fontWeight>. <!-- src: figma/<fileKey> -->

### Pages
- **<PageName>** — <component count> components inside. <!-- src: figma/<fileKey>/page/<pageId> -->
```

**Write to `critical-journeys.md` (only if Figma file is organized by screens, not by atomic components):**

If a top-level CANVAS page contains 5+ FRAME nodes that look like full screens (large dimensions, typically 1440×900 or 375×812), promote each as a candidate journey:

```markdown
## J-NNN: <FrameName> (design-anchored)
**Source:** <figma-url>?node-id=<nodeId> <!-- src: figma/<fileKey>/node/<nodeId> -->
**Frequency:** <unknown — needs review>
**Business cost of failure:** <unknown — needs review>
**Steps:** TBD — derive from the live app via /test-feature or /explore
```

De-dupe against Pass-2 journeys by title similarity > 0.7.

**Persist Figma URL to qa-config.yml** (if user provided it at prompt and accepted the persist offer):

```yaml
integrations:
  figma:
    design_system_url: "https://figma.com/design/abc..."
```

Emit: `Pass 6: <C> components, <CT> color tokens, <TS> text styles, <P> pages indexed. <J> design-anchored journeys added.`

If `--skip=figma` was passed, or trigger fired with "skip" / missing token: emit one of:
- `Pass 6 skipped: --skip=figma`
- `Pass 6 skipped: no design system URL provided`
- `Pass 6 skipped: FIGMA_API_KEY not set`

---

## Write phase — generate the 5 (or 6) files

For each target file:

1. Read the current file (it's a template + possibly user content).
2. If file is pure template (idempotency check from pre-flight): replace fully with generated content + a preserved `## How to update` / `## Format` section from the template.
3. If file has real content: append a `## Auto-generated additions (<YYYY-MM-DD>)` section at the bottom with new findings only; do not touch existing content.
4. Use the exact heading / numbering format from the templates (`G-`/`J-NNN`/`EC-NNN`/`HP-NNN` etc.).
5. For every extracted item, include a source comment:

   ```markdown
   - **Withdrawn** — application cancelled by user before submission. <!-- src: confluence/page/123456 -->
   ```

   This lets future passes detect "AI wrote this" vs "human wrote this".

Update `adoptions/<project>/domain-pack/README.md`:
- Set `Last updated: <YYYY-MM-DD>`
- Set `Maintainer:` to `auto-generated; review and edit as needed`

---

## Final report

Print a summary to the user:

```
Domain pack bootstrap complete for <project> (mode: <quick|deep>)

Sources scanned:
  Confluence:  <N> pages inventoried, <H> deep-read
  Jira:        <N> closed bugs reviewed
  Testomat:    <M> root suites, <T> tests scanned
  Figma:       <C> components, <CT> color tokens, <TS> text styles (or "skipped: <reason>")
  App crawl:   <P> pages (or "skipped" / "deep mode only")

Files written:
  glossary.md            <G> terms, <S> statuses, <R> roles, <A> acronyms
  critical-journeys.md   <J> journeys (<V> verified in app, <U> unverified)
  edge-cases.md          <E> edge cases (<P2> from spec, <P4> from bug history)
  hallucination-prone.md  seeded with generic web patterns (will grow with sessions)
  compliance.md          <C> sections (or "removed — no compliance requirement")
  site-map.md            <P> pages (deep mode only)

Time taken: <T> min
Tokens used (approx): <N>k

⚠ Review before relying on:
  - Glossary entries marked <!-- src: ... --> are AI-extracted; verify on a critical-journey before treating as authoritative
  - Journeys marked "unverified" reference paths the app crawl never reached
  - Edge cases from Jira inherit the original bug's accuracy

Next:
  • Spot-check critical-journeys.md (5 min)
  • Run /test-feature on any ticket — the pack is live from now on
  • Pack auto-grows: qa-manual-tester appends to edge-cases.md and hallucination-prone.md after every session
```

---

## Error handling

- If `qa-config.yml` is missing or unreadable: stop with `Run /qa-init first.`
- If Confluence MCP returns 401/403: stop Pass 1, report `Confluence access denied — check CONFLUENCE_API_TOKEN in .env`. Continue with remaining passes.
- If Jira MCP fails similarly: skip Pass 4 with same message format.
- If Testomat is empty / unconfigured: skip Pass 3 silently.
- If app crawl login fails: skip Pass 5 (don't abort the whole run).
- Always finish with the final report, even if some passes were skipped — list what worked and what didn't.

---

## What this skill does NOT do

- Does not invent content. Every line written has a source (Confluence page / Jira ticket / Testomat suite / live URL). If a source is missing, the line isn't written.
- Does not overwrite manually-edited content unless user picks `overwrite` per-file.
- Does not seed `hallucination-prone.md` with project-specific entries. That file starts with generic web-app patterns (from the template) and grows only from real `qa-manual-tester` sessions where AI made a mistake.
- Does not modify Confluence, Jira, or Testomat (all reads are read-only).
- Does not run against production. If `qa-config.yml` only has `prod` environment, refuse the app-crawl pass.
