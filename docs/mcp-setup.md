# MCP Setup — Get the Kit Talking to Jira / Confluence / Testomat / Playwright

The kit's agents and skills reference MCP (Model Context Protocol) servers. Out of the box **the MCP servers aren't connected** — you have to wire them once per machine. This document is the **first thing to do** after copying the kit.

Total setup time: **~15-25 minutes** if you have credentials ready.

---

## What gets connected

5 MCP servers are pre-configured in `.mcp.json` at the kit root:

| MCP | What it does | Auth method |
|-----|---------------|-------------|
| **atlassian** | Read/write Jira issues; some Confluence access | SSE + OAuth in browser (no env token) |
| **confluence** | Deep Confluence read (better than atlassian's built-in) | Email + API token in env |
| **testomatio** | Manage Testomat test cases / suites / runs | API token in env |
| **playwright** | Browser automation (Chrome) for actual testing | No auth |
| **filesystem** | Read files in the kit / project repo | No auth |

---

## Prerequisites

- Claude Code installed (you're already using it)
- `npx` available (comes with Node.js — `node -v` should print something)
- Accounts on Jira / Confluence / Testomat (workspaces your team uses)
- ~25 minutes

---

## Step 1 — Get your credentials ready (10 min)

### 1.1 Atlassian (Jira) — no token needed

Atlassian's official MCP uses OAuth in browser. You don't need an API token.
Skip to Step 2 for this one.

### 1.2 Confluence — API token

1. Go to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click **Create API token**
3. Label: "AI-QA Kit"
4. Copy the token — you won't see it again
5. Note your Atlassian email (you'll use it as `CONFLUENCE_USER_EMAIL`)

### 1.3 Testomat — API token

1. Log into https://app.testomat.io
2. Profile → **My Profile** → **API Tokens**
3. Click **Create new token** with full access
4. Copy the token
5. Note your **project slug** — visible in the URL: `app.testomat.io/projects/<slug>` → that's the slug

### 1.4 Confluence base URL

Your workspace URL: `https://<YOUR-ORG>.atlassian.net/wiki`

For example, if your workspace is `acme`, the base URL is `https://acme.atlassian.net/wiki`.

---

## Step 2 — Fill in your `.env` (3 min)

If `.env` doesn't exist yet:

```bash
cd ~/projects/ai-qa-kit
cp .env.example .env
```

Edit `.env` and fill the MCP section:

```bash
CONFLUENCE_USER_EMAIL=your.email@company.com
CONFLUENCE_API_TOKEN=ATATT3xFfGF0...   # from step 1.2

TESTOMATIO_API_TOKEN=tstmt_...          # from step 1.3
```

Save the file. **Do NOT commit `.env`** — it's gitignored.

---

## Step 3 — Edit `.mcp.json` with your workspace specifics (2 min)

Open `.mcp.json` at the kit root. Replace two placeholders:

```json
{
  "mcpServers": {
    "testomatio": {
      "args": ["-y", "@testomatio/mcp@latest", "--project", "TESTOMATIO_PROJECT_SLUG"],
                                                                ^^^^^^^^^^^^^^^^^^^^^^^^^^
                                                              ← replace with your Testomat slug
    },
    "confluence": {
      "env": {
        "CONFLUENCE_BASE_URL": "https://YOUR_ORG.atlassian.net/wiki",
                                       ^^^^^^^^^
                                       ← replace with your Atlassian workspace
      }
    }
  }
}
```

Save.

---

## Step 4 — Source `.env` in your shell (one-time) (2 min)

For MCP servers to inherit your env variables when Claude Code starts them, your shell must have them loaded. The kit is the primary workspace, so source `.env` once globally — every Claude Code session you start (from the kit root) will inherit the vars.

Add to your `~/.zshrc` (or `~/.bashrc` if you use bash):

```bash
[ -f ~/projects/ai-qa-kit/.env ] && set -a && source ~/projects/ai-qa-kit/.env && set +a
```

The `set -a` / `set +a` ensures every variable gets exported (so child processes inherit).

Reload your shell:

```bash
exec $SHELL
```

Verify it worked:

```bash
echo $CONFLUENCE_USER_EMAIL    # should print your email
echo $TESTOMATIO_API_TOKEN     # should print the token
```

If empty, troubleshoot before continuing — restart your terminal, check the file path, check for typos.

---

## Step 5 — Restart Claude Code (1 min)

MCP servers are spawned by Claude Code on startup. If you had Claude Code already open, the new env vars won't be picked up.

- Quit Claude Code completely (`Cmd+Q` on macOS)
- Open Claude Code fresh in `~/projects/ai-qa-kit/` directory

---

## Step 6 — Authenticate Atlassian (browser OAuth) (3 min)

First time you query Atlassian MCP, it opens a browser tab for OAuth. Trigger it manually:

In Claude Code chat:

```
You:  list my recent Jira tickets
```

What happens:
1. Atlassian MCP tries to fetch tickets
2. Sees no OAuth token → opens browser tab
3. Sign in with your Atlassian account
4. Grant the MCP server access to your Jira/Confluence
5. Browser confirms, MCP gets a token, saves it locally
6. Claude Code says "here are your recent tickets..."

This OAuth handshake happens **once**. The token persists across Claude Code restarts.

---

## Step 7 — Verify all MCPs work (5 min)

In chat, run each:

```
You:  list 3 recent issues in Jira project <YOUR-PROJECT-KEY>
```
**Expected**: shows 3 issue titles + keys.

```
You:  list root suites in Testomat
```
**Expected**: shows test suite names.

```
You:  search Confluence for pages containing "test plan"
```
**Expected**: shows page titles + URLs.

```
You:  take a snapshot of https://example.com
```
**Expected**: opens browser, navigates, returns DOM structure.

If any of these fail, jump to **Troubleshooting** below.

---

## Step 8 — Run `/qa-doctor` (once it's implemented)

`/qa-doctor` is currently a spec-only skill. Once implemented, the flow is:

```
You:  /qa-doctor
```

Returns a comprehensive green/yellow/red report on all MCP servers + kit configuration.

Until then, the manual verification in Step 7 is the equivalent.

---

## Troubleshooting

### "MCP server not found" or no MCP tools available in Claude Code

**Cause**: `.mcp.json` not picked up.

**Check**:
1. Are you running Claude Code from `~/projects/ai-qa-kit/` (the directory with `.mcp.json`)?
2. Is the JSON valid? `cat .mcp.json | python3 -m json.tool` — if errors out, fix syntax
3. Did you restart Claude Code after creating `.mcp.json`?

### "Testomat returns 401 / forbidden"

**Cause**: token wrong / not in env.

**Check**:
```bash
echo $TESTOMATIO_API_TOKEN     # should print the token
```
If empty, `.env` wasn't sourced. See Step 4.

If non-empty but still 401: the token may have been revoked. Regenerate in Testomat and update `.env`.

### "Confluence returns 401"

Same diagnostic as Testomat but check `CONFLUENCE_API_TOKEN` and `CONFLUENCE_USER_EMAIL`.

Also verify `CONFLUENCE_BASE_URL` in `.mcp.json` matches your actual workspace.

### "Atlassian asks me to OAuth every time"

OAuth token isn't persisting. This is rare. Options:
1. Check macOS Keychain / Linux secret store — Atlassian MCP usually saves there
2. Look for cached creds at `~/.cache/atlassian-mcp/` (or similar) — may be permission issue
3. As a last resort: switch to API-token-based Atlassian MCP (third-party) instead of the official SSE one

### "Playwright opens browser but can't navigate to my staging URL"

**If staging requires VPN**: connect VPN before running tests. Playwright runs locally in your network context.

**If staging has self-signed cert**: add to `.mcp.json`:

```json
"playwright": {
  "type": "stdio",
  "command": "npx",
  "args": ["@playwright/mcp@latest", "--ignore-https-errors"]
}
```

### "It worked yesterday, broke today"

Likely causes (in order):
1. Token expired — regenerate
2. MCP server package was updated (npx pulls latest) — pin version with `@x.y.z` in args
3. Network change (VPN, proxy) — verify connectivity manually
4. Claude Code update changed MCP behavior — check Claude Code release notes

---

## Updating MCP server versions

`.mcp.json` uses `@latest` which means `npx` pulls the newest version each spawn. This can be unstable.

To pin versions (recommended for production stability):

```json
"testomatio": {
  "args": ["-y", "@testomatio/mcp@1.4.2", "--project", "..."]
}
```

Update via PR with explicit version bump. Test before pinning.

---

## Adding new MCP servers

If you need an MCP server not in the default list (e.g. GitHub Issues MCP, Linear MCP, custom internal MCP):

1. Find the package (`npm search <something>-mcp` or community lists)
2. Add a block to `.mcp.json`:
   ```json
   "myserver": {
     "type": "stdio",
     "command": "npx",
     "args": ["-y", "@org/mcp-package@latest"],
     "env": {
       "API_TOKEN": "${MY_API_TOKEN}"
     }
   }
   ```
3. Add the env var to `.env`
4. Restart Claude Code

Document the new MCP in your project's adoption record so other QAs on the team know it exists.

---

## Security checklist

- [ ] `.env` is gitignored (verify: `git status` should not show it)
- [ ] `.mcp.json` does NOT contain raw tokens (only `${VARNAME}` refs)
- [ ] API tokens are personal (one per QA), not shared via Slack
- [ ] Tokens are rotated every 90 days (calendar reminder)
- [ ] If you suspect leak: rotate immediately + update `.env`

---

## See also

- [credentials.md](./credentials.md) — broader credential strategy + per-project accounts
- [troubleshooting.md](./troubleshooting.md) — broader operational issues
- [`.mcp.json`](../.mcp.json) — the actual config file
- [`.env.example`](../.env.example) — the variable template
