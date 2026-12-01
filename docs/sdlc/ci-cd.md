# CI/CD and release practices

## Current automation

`.github/workflows/ci.yml` runs:

- Backend endpoint tests with Python 3.11 and pinned requirements.
- Frontend production build with Node.js 20.

`.github/workflows/codeql.yml` performs static code analysis for Python and JavaScript/TypeScript. Dependabot configuration proposes updates for pip, npm, and GitHub Actions.

All workflow jobs should use minimum permissions, bounded triggers, explicit runtime versions, and no production credentials. Review workflow changes like application code. Keep third-party action versions current and pin to reviewed immutable SHAs when required by organizational policy.

## Pull request gate

Repository owners should protect `main` and require:

- Pull-request review by an authorized human.
- Backend test and frontend build checks (as applicable; the current CI runs both).
- Security checks and resolution/triage of relevant alerts.
- Linked issue, acceptance criteria, and a complete PR review checklist.

Do not merge with failing checks. An exception must be documented with approver, rationale, compensating control, expiry, and follow-up.

## Release controls

This repository contains no deployment workflow because no target environment, credentials, approvals, monitoring, or rollback process is defined. Do not infer a production deployment from a successful CI run.

Before adding deployment automation, approve and document:

1. Target environment and artifact provenance.
2. Identity and least-privilege access model; protected secrets and environment approvals.
3. Human authorization and promotion gates.
4. Health/monitoring signals, rollout strategy, rollback trigger, rollback owner, and recovery procedure.
5. Release notes, incident communication, audit evidence, and post-release verification.

Avoid deployment from `pull_request` workflows and never execute untrusted pull-request code with deployment credentials.
