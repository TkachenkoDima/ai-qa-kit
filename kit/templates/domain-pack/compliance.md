# Compliance Checklist

> Delete this file if the project has no regulatory requirements.

Items here override default test priorities. Failing a compliance check = automatic high-severity bug.

## Audit Trail

- [ ] Every state-change action logs to audit-log API
- [ ] Audit log entries include: user, timestamp, before/after values
- [ ] Audit log is immutable from UI
- [ ] Audit log entries are timestamped in UTC

## Data Privacy (GDPR / general)

- [ ] PII fields masked in logs (email, phone)
- [ ] User can request data export
- [ ] User can request account deletion
- [ ] Cookie consent shown on first visit
- [ ] Marketing consent recorded with timestamp

## Authentication & Authorization

- [ ] Password complexity enforced (length, character classes)
- [ ] Failed login attempts rate-limited
- [ ] Sessions expire after inactivity
- [ ] Sensitive actions require re-authentication

## Domain-specific (replace with your sections)

### `<Compliance area, e.g. HIPAA / PCI-DSS / MiFID>`

- [ ] `<requirement>`
- [ ] `<requirement>`

## How to use during testing

Every `/test-feature` run on a feature touching compliance areas should:
1. Read this file
2. Add applicable compliance checks to the matrix
3. Block release if any compliance check fails (regardless of normal pass rate)
