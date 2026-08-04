# Critical Journeys

The multi-step user flows that **must** work. Top candidates for regression entries.

## Format

```
## J-NNN: <Journey title>

**User type:** <role>
**Frequency:** <how often this happens — once / daily / per release / etc.>
**Business cost of failure:** <high | medium | low — with one-line justification>

<numbered steps>

**Key verifications:**
- <explicit thing to check>
- <explicit thing to check>
```

## Example

## J-001: New user registers and completes onboarding

**User type:** New external user
**Frequency:** Per new customer
**Business cost of failure:** High — blocks revenue

1. User opens `/register`
2. Fills email + password + accepts ToS
3. Receives verification email; clicks link
4. Completes profile (name, company, role)
5. Lands on dashboard
6. Sees onboarding tour
7. Skips or completes tour

**Key verifications:**
- Email arrives within 30 seconds
- Verification link works on first click (no double-click bug)
- Required fields are validated client- AND server-side
- Cannot proceed past step 3 without verifying email
- Final dashboard state is correctly empty (no leftover data from previous test users)

## Your journeys go below

Add ~5-10 journeys at Phase 1 (Discovery). Add more as features ship.
