---
name: qa-init
description: 'Interactive setup wizard for adopting the kit on a new project. Asks 10-15 questions, then creates the adoption directory, qa-config.yml, updates .mcp.json with project specifics, adds env placeholders to .env, and copies domain-pack templates. Run ONCE per new project. Usage: /qa-init'
argument-hint: ''
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion
---

# /qa-init — Project Adoption Wizard

This skill is the **first thing a kit lead runs** when adopting the kit on a new project. It walks the user through 10-15 questions and **does all the file plumbing automatically**.

After this skill completes, the user manually:
1. Generates API tokens in browser (Atlassian, Testomat)
2. Pastes them into `.env` (NEVER in chat)
3. Adds `.env` sourcing to `~/.zshrc`
4. Restarts Claude Code

Then they can start testing tickets.

---

## Pre-flight check

Before asking anything:

1. **Are we at the kit's root directory?** Run `pwd`. The directory must contain `.mcp.json`, `kit/`, `docs/`, and `.claude/agents/qa-manual-tester.md`. If not, tell the user to `cd` to the kit root.
2. **Does `.mcp.json` exist?** It ships with the kit; if missing, restore from git.
3. **Does `.env` exist?** If no, run `cp .env.example .env`. `/qa-init` will append the project's placeholder block; the user fills real values after the wizard finishes.

---

## Phase 1 — Project identity (3 questions)

Ask one at a time, validate each.

### Q1: Project name (kebab-case)

> What's the project name? (kebab-case, e.g. "acme-platform")

Validate regex `^[a-z][a-z0-9-]*$`. Re-ask if invalid.

Store as `PROJECT_NAME`.
Derive `PROJECT_SLUG_UPPER` = uppercase + dashes-to-underscores. E.g. "acme-platform" → "ACME_PLATFORM". This is the env var prefix.

### Q2: Product domain (one-line description)

> One-line description (e.g. "B2B logistics platform for shippers and carriers")

Store as `PROJECT_DOMAIN`.

### Q3: Product category

Use `AskUserQuestion`:
- B2B SaaS / Internal tools
- Marketplace
- E-commerce / Retail
- Fintech / Banking
- Healthcare / MedTech
- Crypto / Blockchain
- Logistics / Supply chain
- Other

Map to: `saas | marketplace | ecommerce | fintech | healthcare | crypto | logistics | other`. Store as `PROJECT_CATEGORY`.

---

## Phase 2 — Stack & environments

### Q4: Frontend stack

Use `AskUserQuestion`:
- Single web app
- Multi-portal web (client + admin)
- Hybrid (web + mobile) — only web part in scope
- Native mobile only — STOP, kit doesn't fit

If "Native mobile only" → exit with message: "Kit doesn't support native mobile yet — no further setup needed here."

If "Hybrid" → set `MULTI_PORTAL=true`, warn mobile is excluded.

If "Multi-portal" → set `MULTI_PORTAL=true`.

### Q5: DEV environment URLs

> DEV client portal URL?  (e.g. https://dev.acme.com)

If `MULTI_PORTAL=true`:
> DEV admin portal URL?  (e.g. https://dev-admin.acme.com)

> DEV API base URL? (optional — for backend admin calls, or "skip")

Validate URL format with regex `^https?://[a-zA-Z0-9.-]+(/.*)?$`. Re-ask if invalid.

### Q6: STAGE environment URLs

> STAGE environment URLs? (or "skip")
> Client: 
> Admin (if multi-portal):

Skip if user says "skip".

---

## Phase 3 — Integrations (4 questions)

### Q7: Jira project key

> Jira project key? (e.g. "ACME" — prefix in IDs like ACME-1234)

Validate `^[A-Z][A-Z0-9_]*$`. Re-ask if invalid.

### Q8: Atlassian workspace

> Atlassian workspace subdomain? (in https://acme.atlassian.net → "acme")

Validate lowercase alphanumeric. Store as `ATLASSIAN_WORKSPACE`.

> Confluence space key? (in /spaces/<KEY>/...)

Store as `CONFLUENCE_SPACE_KEY`.

### Q9: Testomat

> Testomat project slug? (in https://app.testomat.io/projects/acme-qa → "acme-qa")

Store as `TESTOMATIO_PROJECT_SLUG`.

> Testomat workspace ID? (short hex like "abcd123" — or "skip", find later)

Store or null.

### Q10: Figma (optional)

Use `AskUserQuestion`:
- Use Figma — specs link to designs, want visual-baseline checks during tests
- No Figma — skip

If "Use Figma": set `USE_FIGMA=true`. The wizard will add `FIGMA_API_KEY=` to the `.env` placeholder block in E4.

Then ask for the design-system file URL (optional):

> If your project has a Figma design system file (components, color tokens, screens), paste the URL — `/domain-pack-bootstrap` will use it to seed the glossary with component names and variants. Or type "skip" to set this later.

Validate URL contains `figma.com/`. Store as `FIGMA_DESIGN_SYSTEM_URL` (or null if skipped). This value goes into `qa-config.yml` under `integrations.figma.design_system_url` in E2.

If "No Figma": set `USE_FIGMA=false`, `FIGMA_DESIGN_SYSTEM_URL=null`. The Figma MCP block in `.mcp.json` stays, but is harmless if `FIGMA_API_KEY` is empty.

### Q11: Compliance

Use `AskUserQuestion`:
- None
- GDPR
- HIPAA
- PCI-DSS
- SOC2
- Other

Store as `COMPLIANCE_REQUIREMENT`.

---

## Phase 4 — Test accounts (per portal, domain-neutral)

Goal: configure test accounts **per portal** that the project has. Do NOT suggest domain-specific role names (buyer / seller / etc.) — those are biased toward marketplaces. Use neutral examples (main / limited / readonly).

### Step A: Determine portals from Phase 2 answers

- If `STACK_TYPE` is "Single web app" → one portal called `app` (or whatever the user calls it)
- If `STACK_TYPE` is "Multi-portal web" → two portals: `admin` + `client`
- If `STACK_TYPE` is "Hybrid" → web part only: `admin` + `client` (mobile excluded)

If the project's portals don't fit this default (e.g. three portals like "admin, client, partner"), ASK first:

> Your project has multiple front-end portals/apps. List the portal names (lowercase, comma-separated). E.g. "admin, client" or "admin, client, partner"

Validate each name with `^[a-z][a-z0-9_-]*$`. Store as `PORTALS=[...]`.

### Step B: Loop over portals

For EACH portal in `PORTALS`, ask:

> Portal "<portal-name>" (<portal-url-from-Phase-2>): how many test accounts to configure? (1-10, or "skip" to set up later)

If 0 or skip → no accounts for this portal, continue to next.

Otherwise, loop N times:

> Portal "<portal-name>" account #<i>:
>   Name (lowercase short identifier, e.g. "main", "limited", "readonly", "premium", "basic"):

Validate `^[a-z][a-z0-9_]*$`. Re-ask if invalid.

> Brief description (one line, e.g. "Full access admin" or "Standard active user"):

Free text, optional.

Compute env var names for this account. The kit's single `.env` holds variables for every adopted project, so each var carries a `<PROJECT_SLUG_UPPER>_*` prefix to avoid collisions:

```
EMAIL_VAR    = <PROJECT_SLUG_UPPER>_<PORTAL_UPPER>_<NAME_UPPER>_EMAIL
PASSWORD_VAR = <PROJECT_SLUG_UPPER>_<PORTAL_UPPER>_<NAME_UPPER>_PASSWORD
```

Examples:
- project=`test-acme`, portal=`admin`, name=`main` → `TEST_ACME_ADMIN_MAIN_EMAIL`, `TEST_ACME_ADMIN_MAIN_PASSWORD`
- project=`acme`, portal=`client`, name=`premium` → `ACME_CLIENT_PREMIUM_EMAIL`, `ACME_CLIENT_PREMIUM_PASSWORD`
- project=`atlas`, portal=`admin-extras`, name=`basic` → `ATLAS_ADMIN_EXTRAS_BASIC_EMAIL`, `ATLAS_ADMIN_EXTRAS_BASIC_PASSWORD` (replace `-` with `_` in portal name when generating var)

Confirm to user:
> ✓ Account "<name>" on portal "<portal>" → env vars: <EMAIL_VAR>, <PASSWORD_VAR>

Store account as:
```
{
  portal: <portal>,
  name: <name>,
  description: <description>,
  email_var: <EMAIL_VAR>,
  password_var: <PASSWORD_VAR>
}
```

### Step C: Summary before Phase 5

After all portals processed, show count summary:

```
Test accounts configured:
  • admin portal: 2 accounts (main, readonly)
  • client portal: 3 accounts (main, premium, limited)
Total: 5 accounts → 10 env vars to populate
```

### Important: NO domain-specific role names

The wizard MUST NOT suggest:
- buyer / seller (marketplace bias)
- merchant / customer (e-commerce bias)
- patient / clinician (healthcare bias)
- trader / operator (any specific industry)

USE INSTEAD (neutral identifiers):
- main / limited / readonly / premium / basic / standard / staff

If the user wants domain-specific names (e.g. "buyer" because they really need that semantic) — let them type it. Don't push back. But don't SUGGEST those names yourself.

---

## Phase 5 — Confirm and execute

Show summary:

```
Summary:

Project:      <PROJECT_NAME>
Domain:       <PROJECT_DOMAIN>
Category:     <PROJECT_CATEGORY>
Stack:        <STACK_TYPE>
Environments:
  DEV client: <DEV_CLIENT_URL>
  DEV admin:  <DEV_ADMIN_URL or "none">
  STAGE:      <... or "none">
Integrations:
  Jira:       <JIRA_PROJECT_KEY> @ <ATLASSIAN_WORKSPACE>.atlassian.net
  Confluence: space <CONFLUENCE_SPACE_KEY>
  Testomat:   project <TESTOMATIO_PROJECT_SLUG>
Compliance:   <COMPLIANCE_REQUIREMENT>

Test accounts (<TOTAL_N> across <PORTAL_COUNT> portals):
  • admin portal: <count> accounts (<name-1>, <name-2>, ...)
  • client portal: <count> accounts (<name-1>, <name-2>, ...)

Will execute:
  • Create adoptions/<PROJECT_NAME>/{domain-pack,ledger}/
  • Generate adoptions/<PROJECT_NAME>/qa-config.yml
  • Verify .mcp.json is project-agnostic (reads from ${TESTOMATIO_PROJECT} / ${CONFLUENCE_BASE_URL})
  • Set MCP pointers + append per-project block to .env (no token values — fill yourself)
  • Copy 5 domain-pack templates

Proceed? (yes / change-X / cancel)
```

If `yes` → execute E-steps. If `change-X` → re-ask that section. If `cancel` → exit.

---

## Execution

Run E1 → E5 in order, reporting progress after each.

### E1: Create adoption directories

```bash
mkdir -p adoptions/<PROJECT_NAME>/{domain-pack,ledger/{tickets,regression}}
cp kit/templates/domain-pack/*.md adoptions/<PROJECT_NAME>/domain-pack/
```

Report: `✓ E1: directories + domain-pack templates ready`

### E2: Generate qa-config.yml

Use Write tool to create `adoptions/<PROJECT_NAME>/qa-config.yml` with this template (substitute all `<...>` values):

```yaml
project:
  name: <PROJECT_NAME>
  type: web
  domain: "<PROJECT_DOMAIN>"
  product_category: <PROJECT_CATEGORY>

environments:
  dev:
    client_url: ${<PROJECT_SLUG_UPPER>_DEV_CLIENT_URL}
    # admin_url: ${<PROJECT_SLUG_UPPER>_DEV_ADMIN_URL}    # if multi-portal
    # api_url: ${<PROJECT_SLUG_UPPER>_DEV_API_URL}        # if provided

  # stage:
  #   client_url: ${<PROJECT_SLUG_UPPER>_STAGE_CLIENT_URL}
  #   admin_url: ${<PROJECT_SLUG_UPPER>_STAGE_ADMIN_URL}

integrations:
  spec_source: confluence
  confluence_space_key: "<CONFLUENCE_SPACE_KEY>"
  bug_tracker: jira
  jira_project: "<JIRA_PROJECT_KEY>"
  test_management: testomat
  testomat:
    workspace: "<TESTOMATIO_PROJECT_SLUG>"
    workspace_id: "<TESTOMATIO_WORKSPACE_ID or null>"
  # figma block included only when USE_FIGMA=true and FIGMA_DESIGN_SYSTEM_URL is set.
  # If "Use Figma" but no URL provided, write a commented placeholder.
  figma:
    design_system_url: "<FIGMA_DESIGN_SYSTEM_URL>"     # or comment out if skipped

auth:
  type: email_password
  fixture_user_pattern: "e2e-fixture-*@<PROJECT_NAME>.test"
  qa_test_accounts:
    # Key format: <portal>_<name> (e.g. admin_main, client_premium)
    <portal-1>_<name-1>:
      portal: <portal-1>
      name: <name-1>
      description: "<description>"
      email_var: <EMAIL_VAR>
      password_var: <PASSWORD_VAR>
    <portal-2>_<name-2>:
      portal: <portal-2>
      name: <name-2>
      description: "<description>"
      email_var: <EMAIL_VAR>
      password_var: <PASSWORD_VAR>
    # ... all accounts from Phase 4

modules:
  # Filled automatically by /domain-pack-bootstrap (Testomat root suites become module candidates)

ledger:
  path: adoptions/<PROJECT_NAME>/ledger
domain_pack:
  path: adoptions/<PROJECT_NAME>/domain-pack

regression_policy:
  expiry_days: 30
  freeze_trigger: manual
  critical_modules: []

reporting:
  http_port: 8787
  embed_screenshots: true
  default_browser: chromium

kit:
  version: "0.1.0"
  random_reverify_sample: 0.10
```

Comment out (with `#`) lines that don't apply (e.g. STAGE if user skipped, admin URLs if single-portal).

Report: `✓ E2: qa-config.yml generated`

### E3: Verify .mcp.json uses env-var references

`.mcp.json` is project-agnostic by design — Testomat slug and Confluence URL are pulled from `.env` at MCP-server-spawn time. The file should already contain:

- `"--project", "${TESTOMATIO_PROJECT}"` in the testomatio args
- `"CONFLUENCE_BASE_URL": "${CONFLUENCE_BASE_URL}"` in the confluence env

Use Read tool to confirm both `${TESTOMATIO_PROJECT}` and `${CONFLUENCE_BASE_URL}` are present. If a hardcoded slug or URL is found instead (legacy state), Edit it back to the `${VAR}` form so the kit stays portable across projects.

Do NOT write project-specific values into `.mcp.json` — they belong in `.env` (E4 below).

Report: `✓ E3: .mcp.json verified (project-agnostic)` OR `⚠ E3: legacy hardcoded values found and reverted to ${VAR} form — fix the next adoption properly`

### E4: Append a placeholder block to `.env`

Use Read tool to check `.env`. If a section for `<PROJECT_NAME>` already exists, ask before re-appending.

This step also sets two MCP-shared variables that `.mcp.json` reads at server-spawn time. Because the kit assumes "one active adopted project at a time", these are overwritten on each `/qa-init` (the last-adopted project wins; switching active projects later means manually editing these two lines in `.env`).

If `.env` already contains `TESTOMATIO_PROJECT=` or `CONFLUENCE_BASE_URL=` with values from a previous adoption, surface that and ask before overwriting:

```
⚠ .env already has active MCP project pointers:
    TESTOMATIO_PROJECT=<old-slug>
    CONFLUENCE_BASE_URL=<old-url>
  Overwrite with new values for <PROJECT_NAME>?
  (yes / no — keep old, just add per-project test accounts)
```

If user says no → skip MCP pointer write, only append the project block.

Use Edit tool to:

1. **Set the MCP-shared pointers** (Section 1 of `.env`) — write or overwrite:

   ```
   TESTOMATIO_PROJECT=<TESTOMATIO_PROJECT_SLUG>
   CONFLUENCE_BASE_URL=https://<ATLASSIAN_WORKSPACE>.atlassian.net/wiki
   ```

2. **Append the per-project block** at the bottom of `.env`:

   ```bash

   # ============================================================================
   # Project: <PROJECT_NAME>  (added by /qa-init on <YYYY-MM-DD>)
   # ============================================================================

   # Environments
   <PROJECT_SLUG_UPPER>_DEV_CLIENT_URL=
   # include _DEV_ADMIN_URL only if multi-portal
   # include _DEV_API_URL only if user provided
   # include STAGE_* only if user provided STAGE

   # Test accounts — FILL VALUES MANUALLY in .env (do NOT paste in chat)
   <email_var_1>=
   <password_var_1>=
   <email_var_2>=
   <password_var_2>=
   # ... all roles

   # Optional: Admin API token (for autonomous data seeding)
   <PROJECT_SLUG_UPPER>_ADMIN_API_TOKEN=

   # Optional: Email inbox for OTP / reset link tests
   # <PROJECT_SLUG_UPPER>_IMAP_EMAIL=
   # <PROJECT_SLUG_UPPER>_IMAP_APP_PASSWORD=
   ```

The kit's `.env` is gitignored; the user fills the real values there directly.

Report: `✓ E4: .env updated — MCP pointers set (TESTOMATIO_PROJECT, CONFLUENCE_BASE_URL) + <PROJECT_NAME> block appended (N placeholders to fill)`

### E5: Final verify

```bash
ls -la adoptions/<PROJECT_NAME>/
ls -la adoptions/<PROJECT_NAME>/domain-pack/
head -25 adoptions/<PROJECT_NAME>/qa-config.yml
grep -c "<PROJECT_SLUG_UPPER>_" .env
```

Report: `✓ E5: verified (N env var placeholders, 5 domain-pack files, qa-config.yml present)`

### E6: Auto-bootstrap the domain pack

The 5 domain-pack files copied in E1 are empty templates. Running them through `/domain-pack-bootstrap` immediately fills them with real project content (glossary, journeys, edge-cases) extracted from Confluence + Jira + Testomat. Without this step, the next `/test-feature` session reads empty templates and is effectively domain-blind.

Pre-condition: the user has NOT yet filled `.env` with API tokens at this point (they do that in Phase 6). So `/domain-pack-bootstrap` can't actually call MCPs yet — defer it.

Instead, **set a one-shot flag** so the next time the user runs `/qa-doctor` (after they've filled `.env`), `/qa-doctor` auto-invokes `/domain-pack-bootstrap --mode=quick` if the domain-pack files are still pure templates.

```bash
touch adoptions/<PROJECT_NAME>/.bootstrap-pending
```

Report: `✓ E6: bootstrap deferred until tokens are in place (auto-runs after first /qa-doctor green)`

---

## Phase 6 — Post-init handoff

Show final instructions:

```
✅ Setup complete for project <PROJECT_NAME>

Created:
  adoptions/<PROJECT_NAME>/qa-config.yml
  adoptions/<PROJECT_NAME>/domain-pack/   (5 templates to fill)
  adoptions/<PROJECT_NAME>/ledger/        (empty, grows with usage)

Updated:
  .env        (MCP pointers set + N per-project placeholder vars added)
  .mcp.json   (verified project-agnostic — no edits needed)

═══════════════════════════════════════════════════════════════════════
🚨 MANUAL STEPS BEFORE TESTING:
═══════════════════════════════════════════════════════════════════════

1️⃣  Generate API tokens (browser, ~5 min):
    • Atlassian: https://id.atlassian.com/manage-profile/security/api-tokens
      Create token labeled "AI-QA Kit". Copy.
    • Testomat: https://app.testomat.io → Profile → API Tokens. Copy.

2️⃣  Open the kit's .env and fill in the placeholders that this wizard
    just appended:
    • CONFLUENCE_API_TOKEN=<paste>           (one-time, shared across projects)
    • TESTOMATIO_API_TOKEN=<paste>           (one-time, shared across projects)
    • <PROJECT>_<PORTAL>_<NAME>_EMAIL=<test email>
    • <PROJECT>_<PORTAL>_<NAME>_PASSWORD=<test password>
    (repeat for each role)
    
    ⚠ Do NOT paste tokens or passwords in this chat.
    ⚠ .env is already gitignored.

3️⃣  Reload your shell so MCP servers see the new values:
    exec $SHELL

4️⃣  Restart Claude Code (so MCP servers pick up new env)

5️⃣  Run /qa-doctor to verify all green
    (this also auto-fills the domain pack from Confluence + Jira + Testomat,
    takes ~10-15 min on first run — leave it running, no input needed)

═══════════════════════════════════════════════════════════════════════
🚀 NEXT — Start your first session:
═══════════════════════════════════════════════════════════════════════

  After /qa-doctor green, jump straight to testing:
  
  test <JIRA_PROJECT_KEY>-XXX as <role>
     e.g.: test <JIRA_PROJECT_KEY>-100 as <first-role-name>
  
  The domain pack will continue to grow on its own as you test —
  qa-manual-tester writes back to edge-cases.md and hallucination-prone.md
  whenever it finds something new.
═══════════════════════════════════════════════════════════════════════

Next: run /qa-doctor (it auto-fills the domain pack), then `test <TICKET-ID>`
```

---

## Re-running on existing project

If `adoptions/<PROJECT_NAME>/` already exists at start:

```
adoptions/<PROJECT_NAME>/ already exists.
What do you want to do?
  (a) Add a new test account role to existing config
  (b) Update environment URLs
  (c) Show current config
  (d) Re-init from scratch (overwrites qa-config.yml; preserves domain-pack and ledger)
  (e) Cancel
```

Never auto-delete domain pack files or ledger entries. Always confirm before destructive actions.

---

## Error handling

- If any step fails: report which step + the error, do NOT proceed to next step
- Never leave `.env` half-written (use Edit's atomic write)
- If user Ctrl-C's mid-flow, leave whatever was created (partial state better than rollback that loses input)
- On any `.mcp.json` write failure, stop the whole flow — that file is critical for MCP to work
