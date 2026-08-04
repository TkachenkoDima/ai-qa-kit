---
name: qa-test-writer
description: 'STUB — Pillar 3 agent. Drafts Playwright .spec.ts from approved manual run for human review. Not implemented yet. Deferred until QA-automation resources exist on adopting projects.'
tools: Read, Write, Edit, Bash, Glob, Grep
model: sonnet
color: orange
---

> **Status:** STUB ONLY. Implementation deferred.

## When to build this

Build this agent only when an adopting project:

1. Has a QA-automation engineer who will maintain the resulting spec suite
2. Has `data-testid` discipline in code (or will add it)
3. Asks for it explicitly

Without (1), generated specs rot within 3-6 months. Without (2), specs are brittle on text-based selectors. Without (3), we're solving a problem nobody asked for.

## Planned responsibility

After a successful `/test-feature` run, this agent would:

1. Read the run's MCP snapshot stream + network log + AC matrix
2. Generate a draft `apps/e2e/regression/<ticket>.spec.ts` (or project equivalent path)
3. Apply project's selector strategy (prefer `data-testid`, fall back to role + accessible name)
4. Wait on real signals (`waitForResponse`, `locator.waitFor`) — never `waitForTimeout`
5. Output PR-ready spec for human review

Quality expectation: **60-70% on non-trivial UIs.** Manual cleanup is mandatory. Not a fully autonomous writer.

## Why deferred

This kit's regression layer (AI-driven re-execution via `/regression`) replaces the need for generated autotests in most cases. Generated autotests are still useful for very critical flows that need <15-minute CI cycles — but adopting projects rarely have that need + the QA-automation FTE to maintain it.

## Until implementation

If a project genuinely needs autotest scaffolding, the workaround is:

1. Run `/test-feature` normally (Pillar 1)
2. QA dictates the flow steps to their developer
3. Developer writes `.spec.ts` by hand using project's existing Playwright conventions

This is slow but predictable. AI generation will improve this when the kit grows there.
