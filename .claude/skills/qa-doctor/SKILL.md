---
name: qa-doctor
description: 'Health check for the kit on the current project. Verifies MCP connectivity, config validity, .env presence, adoption directory health. Reports green/yellow/red per component. Run after /qa-init to verify, and any time something feels off. Usage: /qa-doctor'
argument-hint: ''
user-invocable: true
allowed-tools: Read, Bash, mcp__atlassian__getJiraIssue, mcp__atlassian__searchJiraIssuesUsingJql, mcp__testomatio__system_ping, mcp__testomatio__suites_list, mcp__playwright__browser_navigate
---

# /qa-doctor — Kit Health Check

Run a full diagnostic of the kit installation. Report green / yellow / red per component. Should complete in under 60 seconds, no side effects (read-only).

When to run:
- After `/qa-init` to verify everything wired
- After any config change (`.env` edited, `.mcp.json` edited)
- When something feels off ("AI says it can't see Jira")
- Periodically (weekly) as kit hygiene

---

## Check sequence

Run all 8 checks. Don't stop at first failure — collect them all.

### Check 1 — Kit location

Run `pwd`. Verify it ends with `ai-qa-kit` or similar (look for `.mcp.json` + `kit/` + `docs/` siblings).

- ✓ green: in kit root
- ✗ red: not in kit root — user needs `cd ~/projects/ai-qa-kit` (or wherever the kit lives)

### Check 2 — Config files exist

Use Bash to verify:

```bash
test -f .mcp.json && echo "mcp:OK" || echo "mcp:MISSING"
test -f .env && echo "env:OK" || echo "env:MISSING"
test -f .env.example && echo "envex:OK" || echo "envex:MISSING"
```

- ✓ green: all 3 present
- ⚠ yellow: `.env` missing but `.env.example` present (run `cp .env.example .env`)
- ✗ red: `.mcp.json` or `.env.example` missing (kit broken, restore from git)

### Check 3 — `.mcp.json` is valid JSON + has expected servers

Use Read tool on `.mcp.json`. Parse mentally as JSON. Verify these MCP entries exist:

- `filesystem`
- `playwright`
- `atlassian`
- `testomatio`
- `confluence`

For each present: check it's not still using literal placeholders (`TESTOMATIO_PROJECT_SLUG`, `YOUR_ORG`).

- ✓ green: all 5 present, no placeholders
- ⚠ yellow: 1-2 missing, OR placeholders still present (run `/qa-init` or edit manually per `docs/mcp-setup.md`)
- ✗ red: JSON parse error (kit broken, restore from git)

### Check 4 — Env variables present in shell

Use Bash to check critical env vars are exported (not just in `.env`, but in the running shell):

```bash
for v in TESTOMATIO_API_TOKEN CONFLUENCE_USER_EMAIL CONFLUENCE_API_TOKEN; do
  val=$(printenv "$v")
  if [ -z "$val" ]; then echo "$v:MISSING"; else echo "$v:OK (len=${#val})"; fi
done
```

(Uses `printenv` instead of bash-only `${!v}` indirect expansion so the check works under zsh too — Claude Code's Bash tool inherits the user's login shell.)

- ✓ green: all 3 set (non-empty)
- ⚠ yellow: 1-2 missing — user needs to source `.env` (`exec $SHELL` after `~/.zshrc` setup) and restart Claude Code
- ✗ red: all 3 missing — user hasn't run `/qa-init` and filled `.env`

### Check 5 — Atlassian MCP responds

Try a lightweight Jira query via `mcp__atlassian__searchJiraIssuesUsingJql` with the most basic JQL (e.g. `project = <user's JIRA project key> ORDER BY created DESC` with `limit=1`). If user hasn't run `/qa-init` yet, ask user "what's your Jira project key?" once.

- ✓ green: returned at least 1 issue
- ⚠ yellow: returned 0 issues but no error (project key wrong, or project really empty)
- ✗ red: error — token missing/wrong, OR OAuth not done yet, OR network issue
  - If OAuth not done: tell user to run any Jira command in chat first to trigger browser auth

### Check 6 — Testomat MCP responds

Try `mcp__testomatio__system_ping` (if available) or `mcp__testomatio__suites_list`.

- ✓ green: response received
- ⚠ yellow: empty workspace (no suites yet, but auth OK)
- ✗ red: 401 / 403 (token wrong), or "workspace not found" (slug wrong in `.mcp.json`)

### Check 7 — Playwright MCP can launch browser

Try a single `mcp__playwright__browser_navigate` to a safe URL like `about:blank` or `https://example.com`.

- ✓ green: snapshot returned
- ⚠ yellow: slow response (>10s) — system load issue
- ✗ red: error — Playwright MCP not installed (`npx @playwright/mcp@latest` fails)

### Check 8 — Adoption directory health

Use Bash:

```bash
find adoptions -mindepth 1 -maxdepth 1 -type d 2>/dev/null | head -10
```

(Uses `find` instead of `ls adoptions/*/` because zsh errors out on `no matches` when the glob is empty; `find` returns silently.)

For each adoption directory found, check:
- `qa-config.yml` exists
- `domain-pack/` directory exists with at least `glossary.md` and `README.md`
- `ledger/` directory exists

- ✓ green: at least 1 adoption with complete structure
- ⚠ yellow: adoption exists but domain-pack files missing (run `/qa-init` again or copy templates manually)
- ⚠ yellow: no adoptions yet (it's a fresh kit — that's fine, run `/qa-init` to start)
- ✗ red: adoption directory present but `qa-config.yml` missing (broken init)

---

## Report format

After all checks, output a compact report:

```
QA Doctor — Kit Health Check
============================

✓ Check 1/8: Kit location — running in /Users/.../ai-qa-kit
✓ Check 2/8: Config files — .mcp.json, .env, .env.example all present
⚠ Check 3/8: .mcp.json placeholders — "YOUR_ORG" not replaced in confluence URL
✓ Check 4/8: Env vars in shell — TESTOMATIO_API_TOKEN, CONFLUENCE_* all set
✓ Check 5/8: Atlassian MCP — responded with 1 recent issue from ACME
✓ Check 6/8: Testomat MCP — 12 root suites found in workspace acme-qa
✓ Check 7/8: Playwright MCP — browser launched, snapshot OK
✓ Check 8/8: Adoption — found 1 project (acme) with complete structure

Summary: 7 PASS, 1 WARN, 0 FAIL

ACTION REQUIRED:
  • Edit .mcp.json — replace "YOUR_ORG" in confluence URL with your
    Atlassian workspace name (e.g. "acme")
    Then restart Claude Code.

Once warning is fixed, run /qa-doctor again to verify.
```

If 0 FAIL: kit is functional. Warnings are nice-to-fix but don't block usage.

If any FAIL: kit cannot reliably test. Each FAIL should have a specific remediation in the report.

If 0 FAIL and 0 WARN: print success banner, then check for deferred bootstrap.

### Deferred bootstrap auto-trigger

After all 8 checks complete with 0 FAIL, look for any pending bootstrap flag:

```bash
find adoptions -mindepth 2 -maxdepth 2 -name '.bootstrap-pending' 2>/dev/null
```

For each `.bootstrap-pending` file found:

1. Read the project name from the parent directory.
2. Tell the user:

   ```
   📦 Domain pack for <project> is still empty (templates only).
   Auto-running /domain-pack-bootstrap --mode=quick now.
   This takes ~10-15 min. No input needed — leave it running.
   ```

3. Invoke `/domain-pack-bootstrap <project> --mode=quick` directly via the Skill tool.
4. After it completes, delete the flag: `rm adoptions/<project>/.bootstrap-pending`.

If user has multiple pending projects, process them sequentially. Skip with a warning if the user passes `--no-bootstrap` as an argument to `/qa-doctor`.

```
✅ All systems green. Kit is fully operational.

Next:
  • test <TICKET> as <role> — run your first ticket
```

---

## Common remediations (include in report when applicable)

For each failure type, include the fix command:

| Failure | Fix |
|---------|-----|
| `.env` missing | `cp .env.example .env` |
| Env vars empty in shell | Source `.env` in `~/.zshrc`, then `exec $SHELL`, then restart Claude Code |
| `.mcp.json` placeholders | Edit `.mcp.json` directly OR re-run `/qa-init` for clean generation |
| Atlassian OAuth not done | Type any Jira query in chat to trigger browser OAuth |
| Testomat 401 | Regenerate token at https://app.testomat.io → Profile → API Tokens; update `.env`; reload shell + Claude Code |
| Playwright launch fail | Run `npx @playwright/mcp@latest --version` in terminal to verify install |
| No adoption directory | Run `/qa-init` to set up |

---

## Run frequency

- After every kit modification: yes
- Before starting a test session if it's been days: optional
- In CI: a non-interactive variant is planned (exit 0 if green, 1 if red) — not yet implemented

---

## See also

- [docs/mcp-setup.md](../../../docs/mcp-setup.md) — first-time MCP setup
