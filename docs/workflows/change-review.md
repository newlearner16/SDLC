# Change review workflow

Review the pull request and full relevant diff; use the Code Reviewer agent only as an aid.

## Review checks

- Is the change linked to an approved requirement with testable acceptance criteria?
- Does it implement only the requested scope and follow the current layer boundaries?
- Are route/schema/function contracts, data semantics, and UI loading/error/empty states preserved or intentionally changed?
- Are input validation, missing values, errors, security/privacy, and dependency/config changes handled?
- Do tests verify behavior and relevant boundary/failure cases without becoming nondeterministic?
- Are README/setup/API/security/operations docs and CI changes aligned with the implementation?
- Did the exact documented tests/builds run and pass? Are manual checks and limitations explicit?
- Is the complete diff free of secrets, generated artifacts, debug output, and unrelated changes?

## Findings

Raise actionable findings with severity, file/line evidence, impact, and fix direction. Distinguish blocking correctness/security risks from non-blocking suggestions. Do not request speculative refactors or treat unverified assumptions as facts.

## Approval

Human approval and required CI checks are mandatory. Copilot review is supplementary and does not satisfy a protected-branch review requirement.
