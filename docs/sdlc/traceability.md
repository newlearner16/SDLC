# Traceability and change control

## Work item record

Use the feature or bug issue template. Each non-trivial change should identify:

- Work item identifier and accountable owner.
- User/business outcome and scope exclusions.
- Observable acceptance criteria and relevant negative/boundary behavior.
- Affected layers, public interfaces, dependencies, and compatibility expectations.
- Security/privacy/operational risks and approval needs.
- Verification method for each criterion.

Do not place credentials, personal/customer records, or confidential incident details in public issues.

## Evidence chain

Keep the relationship visible:

```text
Issue + acceptance criteria
  -> implementation and tests
  -> pull request + review
  -> CI checks and security triage
  -> approved release or explicit no-deploy status
  -> operational outcome and follow-up
```

Link the issue from the pull request. Reference test names or commands for criteria; capture manual checks and exceptions in the PR. Link the release/commit and follow-up issues when relevant.

## Scope and approvals

Changes to API paths, response shapes, data semantics, persistence, security controls, dependencies, CI permissions, or deployment behavior require explicit acceptance from the responsible owner. Update acceptance criteria before implementation when scope changes.

An exception to a required gate must be time-bounded and include the risk, rationale, compensating control, approver, and revisit date. Do not use an exception to waive legal, privacy, or security obligations.

## Review evidence

Reviewers should be able to inspect the complete diff, understand why it exists, reproduce verification, and identify remaining risk. AI-generated summaries or checks are not approval evidence on their own.
