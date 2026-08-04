---
name: E2E prefer locators/selectors over text-based finds
description: In Playwright E2E tests (apps/e2e), always prefer test-id, role, and structural locators over getByText-based element discovery.
type: feedback
---
In Playwright E2E tests under `apps/e2e`, always prefer **locators and selectors** over finding elements by text.

**Preference order:**
1. **`getByTestId(TestIds.*)`** — first choice; test IDs live in `libs/pro-e2e-contracts` enums
2. **`getByRole('heading'|'button'|'link', { name })`** — semantic role + accessible name
3. **Structural selectors** — scoped `locator('p')`, `input[name="..."]`, etc.
4. **`getByText(...)` scoped to a container** — only when no test-id / role / structure fits
5. **Page-wide `getByText(...)`** — forbidden (too loose, brittle)

**How to apply:**
- POMs must expose named locators for each meaningful page area (field wrapper, description paragraph, section container, etc.) — don't leave callers to call `page.getByText(...)`.
- When an element has no test-id and no clean locator: flag it and propose adding a test-id to the shared component (e.g. `UiFieldLayout` error span, page subtitle) rather than silently falling back to text matching.
- `.toContainText(...)` / `.toHaveText(...)` assertions ON an already-located element are fine — that's content verification on a scoped locator, not a text-based find.

**Why:** text-based finds silently match content that drifted to a toast, tooltip, or different section — producing green tests that don't actually verify the intended UI slot. Locator-based tests fail loudly when the DOM structure changes, which is the correct behavior.
