# Hallucination-Prone Areas

**This file grows over time.** It starts with generic web-app patterns where AI commonly slips, and accumulates project-specific entries automatically. `qa-manual-tester` appends here whenever a user correction signals an AI mistake (see agent Phase 7).

Project-specific entries are tagged with `<!-- src: session ... -->`. Seed entries below are generic and apply to most web apps.

## Format

```
## HP-NNN: <Title>

**Where:** <screen / module / specific UI element>
**Confusion:** <what AI did wrong, specifically>
**Mitigation:** <how AI should approach this in future>
```

## Seed: generic web-app patterns

## HP-001: Status badges with similar colors

**Where:** Lists, tables, detail views with status indicators
**Confusion:** AI conflates colors that look similar (e.g. "ACTIVE" green vs "PENDING" yellow-green, or "DRAFT" gray vs "ARCHIVED" gray).
**Mitigation:** When verifying status, read the **text label** of the badge or the `data-status` attribute. Color is a secondary signal, not the source of truth.

## HP-002: UI label vs backend status string

**Where:** Anywhere a workflow has user-friendly labels different from API enum values
**Confusion:** UI shows "Withdrawn" but the API/DOM returns `WITHDRAWN_BY_USER`. AI asserts on one and the test passes locally but fails in CI.
**Mitigation:** Capture both. When asserting, prefer the visible text for user-facing checks, the data attribute for state-machine checks. Note both in the AC.

## HP-003: Multi-currency / formatted numbers

**Where:** Pricing, transaction history, financial summaries
**Confusion:** AI drops the currency symbol or thousand separator when extracting amount, then compares raw numbers and reports a false PASS.
**Mitigation:** Always extract `amount + currency` together. Compare as a tuple. For locale-formatted numbers (1,234.56 vs 1.234,56), normalize before comparing.

## HP-004: Optimistic UI updates

**Where:** Any feature where the UI updates before the server confirms (likes, votes, drag-and-drop, inline edits).
**Confusion:** AI sees the optimistic visual state and reports "PASS" before the server actually acknowledges. The action silently fails on the backend.
**Mitigation:** Always wait for the network response after a mutation. Use `browser_network_requests` to confirm a 2xx came back. The visual state alone is not evidence.

## HP-005: Empty state vs filter result

**Where:** Lists with filters
**Confusion:** AI applies a filter, sees zero rows, reports "filter works correctly". But the empty state message ("No items match your filters") never appeared — it's a UI regression, not a filter regression.
**Mitigation:** When the result set is 0, also verify the empty-state element is visible AND its copy matches the spec.

## HP-006: Same-page navigation (SPA)

**Where:** Single-page apps where URL changes via History API without a full reload
**Confusion:** AI clicks a link, sees the URL update, reports "navigated to X". But the page content didn't actually re-render — the route registered but the data fetch failed.
**Mitigation:** After every navigation, snapshot. Verify both the URL AND a content element specific to the new view. Don't trust the URL alone.

## HP-007: Modal vs page conflation

**Where:** Forms and confirmations that can appear as either inline modals or dedicated pages depending on viewport / role
**Confusion:** Spec says "the form appears". AI sees the form as a modal in one role and as a full page in another, and reports inconsistent results between sessions.
**Mitigation:** Treat modal-vs-page as a separate UI rule. If the spec doesn't pin it down, log it as an assumption in the spec gate.

## HP-008: Date/timezone display

**Where:** Anywhere a date is shown (created_at, scheduled_for, expired_at)
**Confusion:** AI compares displayed date against expected date without accounting for the user's timezone vs server UTC. False FAIL on timezone-shifted boundaries.
**Mitigation:** When verifying dates, always check the user's session timezone (from profile or browser locale). Compare normalized to UTC before asserting.

## HP-009: Inactive vs disabled vs hidden

**Where:** Buttons and form fields
**Confusion:** AI reports "button is disabled" when it's actually hidden, or "button is hidden" when it's just visually de-emphasized but still clickable. Three distinct states get collapsed.
**Mitigation:** Check explicitly: `disabled` attribute → disabled; `display: none` / not in DOM → hidden; opacity / styling only → visually disabled but clickable (probably a bug).

## HP-010: Pagination off-by-one

**Where:** Lists with pagination, "Load more", or infinite scroll
**Confusion:** AI counts visible rows after pagination and reports "page 2 has 10 items" without checking whether the count includes page 1 or just page 2. Pagination logic bugs slip through.
**Mitigation:** When verifying pagination, snapshot before AND after the action. Compare the explicit "Showing X-Y of Z" indicator (if present) against the visible row count.

---

## Project-specific entries below this line

(Auto-appended by `qa-manual-tester` Phase 7 and by `/domain-pack-refresh`.)
