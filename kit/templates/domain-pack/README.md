# Domain Pack for `<project-name>`

Last updated: `<YYYY-MM-DD>`
Maintainer: `<QA Lead name>`

## Files

- [glossary.md](./glossary.md) — terms used across the project
- [critical-journeys.md](./critical-journeys.md) — top user flows
- [edge-cases.md](./edge-cases.md) — non-obvious scenarios
- [hallucination-prone.md](./hallucination-prone.md) — empirical AI confusion areas
- [compliance.md](./compliance.md) — regulatory checklist (delete if not applicable)

## Maintenance schedule

- `glossary.md` — review monthly with PM
- `critical-journeys.md` — review per major release
- `edge-cases.md` — add when discovered
- `hallucination-prone.md` — add when AI makes a mistake worth documenting

## Ownership

QA Lead is primary maintainer. PM and tech lead review quarterly.

## Onboarding

A new QA on the project should:
1. Read all files in this pack in order
2. Run `/qa-doctor` to verify environment
3. Shadow an existing QA for one ticket
4. Try `/test-feature` on a small ticket with supervision

After ~3 days, they should be productive.
