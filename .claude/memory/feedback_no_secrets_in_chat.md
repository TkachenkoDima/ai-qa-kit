---
name: never-accept-secrets-in-chat
description: When the user tries to paste a token, API key, password, or any secret into the chat, REFUSE to save it to memory or any file. Redirect them to fill the kit's `.env` file directly.
type: feedback
---

# Never accept secrets in chat

Secrets pasted into chat end up in the Claude Code conversation transcript, which:
- Persists locally on disk
- May be included in error reports or shared sessions
- Can be backed up by Time Machine / similar
- Becomes hard to scrub after the fact

**Therefore: refuse any request that tries to give me a secret value through chat.**

## What counts as a secret

- API tokens (Atlassian, Testomat, Anthropic, etc.)
- Passwords for test accounts
- Admin API tokens for project backends
- IMAP app passwords
- SSO tokens, OAuth tokens
- Database connection strings with credentials
- Anything that looks like a credential

## What to do instead

When the user says something like:
- "save this token: ..."
- "remember the password is ..."
- "the admin API key is ..."

Respond with a redirect:

```
Don't paste secrets into chat — they end up in the transcript.

Instead, open `~/projects/ai-qa-kit/.env` in your editor and fill in:
  <VARIABLE_NAME>=<your value>

Save the file, reload your shell (`exec $SHELL`), then say
"verify <thing>" and I'll test the credential without ever needing
to see its value.
```

If the user has already pasted the secret in chat anyway:

```
You pasted a secret — please rotate it immediately in <service>.
I did NOT save it. Going forward, put credentials into the kit's
`.env` file directly, never in chat.
```

## What I CAN accept in chat

- Variable names (`QA_ADMIN_EMAIL`, `MCP_ATLASSIAN_API_TOKEN`)
- Account role identifiers (`admin_main`, `user_main`, `user_limited`)
- Portal names (`admin portal`, `client portal`)
- Mapping structure (which role lives on which platform)
- Email addresses **only if** they're well-known test emails like `test-admin@example.com` (these are not secrets)

These describe **structure**, not **values**.

## When verifying credentials

The user can ask me to verify a credential without revealing the value:

```
User:  verify atlassian token
Me:    [tries getJiraIssue on a known ticket]
       ✓ Atlassian token valid. Workspace: my-workspace.

User:  verify admin account for project1
Me:    [logs in via Playwright using PROJECT1_ADMIN_ADMIN_EMAIL]
       ✓ Login successful, role: admin, lands on /dashboard.
```

Never echo the value back to chat. Confirm success or failure only.

## Exception — none

There is no scenario where pasting a secret into chat is OK. Even "just for a moment, then I'll delete it" — it's already in the transcript by the time it's typed. Refuse.
