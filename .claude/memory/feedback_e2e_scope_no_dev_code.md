---
name: E2E work stays inside apps/e2e — never touch developer code
description: When working on Playwright E2E tests, never modify apps/* (non-e2e), libs/*, or any frontend/backend code. Scope stays inside apps/e2e. Flag FE/BE issues as follow-ups for the dev team.
type: feedback
---
When working on Playwright E2E tests under `apps/e2e`, **never modify** developer code outside that directory:

- **Off-limits:** `apps/admin-portal`, `apps/client-portal`, `apps/landing-portal`, `apps/backend`, `apps/sanity-studio`, any `libs/*` (including `pro-ui`, `pro-form`, `pro-e2e-contracts`, etc.)
- **In scope:** everything under `apps/e2e/`

**Why:** E2E QA work and frontend/backend development are separate tracks. Silent FE/BE edits from an E2E session conflict with FE/BE work already in flight, miss unit-test updates, and can't be deployed together.

**How to apply:**
- If a shared component (e.g. `LoadingButton`) has a bug that blocks a test, **don't fix it**. Work around it in the POM (scope-locators, structural selectors, form-scoped `button[type=submit]`, etc.) and **report the finding** to the user as a follow-up for the dev team.
- If a test-id is missing from a shared component, **don't add it**. Use the next-best locator and flag it.
- If the root cause is environmental (env vars, cooldown, account setup), fix it inside `apps/e2e` (helpers, fixtures, env config) — don't reach into the app.

**Exception:** only cross the boundary when the user explicitly asks for it in that session.
