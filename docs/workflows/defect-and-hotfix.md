# Defect and hotfix workflow

## Normal defect

1. File a bug issue with sanitized reproduction steps, expected/actual behavior, impact, and affected component.
2. Confirm severity, scope, and acceptance criteria with the owner.
3. Add a focused regression test that fails for the defect before or with the fix, where feasible.
4. Fix the root cause in the owning architecture layer; avoid unrelated cleanup.
5. Run the focused regression test and affected component suite/build; record the results.
6. Submit a reviewed PR and follow standard branch/CI controls.

## Urgent hotfix

- Use only for an owner-approved urgent issue with documented impact and urgency.
- Keep the patch minimal, linked to a work item, independently reviewed where feasible, and covered by the most relevant regression test.
- Never bypass a security/privacy control. If a normal gate must be deferred, record approver, reason, compensating control, expiry, and required post-release validation.
- Use the existing approved release/rollback process. This repository currently has no production deployment configured.
- After mitigation, complete missing tests/review, assess related exposure, and record a blameless follow-up.
