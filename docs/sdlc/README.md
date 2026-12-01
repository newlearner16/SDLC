# SDLC Level 3 handbook

This handbook defines a practical, risk-based delivery lifecycle for the Reliance Digital Store Operations project. It is the team's working agreement for traceable requirements, controlled implementation, independent review, objective verification, and accountable release/operations.

## Principles

- **Traceable:** work links to an issue or approved change; acceptance criteria map to tests and review evidence.
- **Proportionate:** controls scale with impact, data sensitivity, and change risk; small changes still meet the required gates.
- **Layered:** architecture responsibilities and public contracts remain explicit.
- **Verifiable:** decisions, tests, reviews, and exceptions leave evidence.
- **Secure by default:** minimize data, permissions, dependencies, and exposure.
- **Human accountable:** Copilot agents assist; designated humans own requirements, approvals, merge, release, and incident decisions.

## Roles

| Role | Accountability |
|---|---|
| Requester / product owner | Business outcome, scope, acceptance criteria, priority, and approval of behavior changes |
| Implementer | Minimal change, tests, documentation, risk notes, and truthful verification report |
| Reviewer | Independent review of correctness, compatibility, security, and evidence |
| Maintainer / release owner | Repository controls, merge/release authorization, rollback, and operational follow-up |
| Security contact | Private triage and coordination for suspected vulnerabilities or exposures |

One person may perform multiple roles on a small change, but high-impact changes should receive independent review.

## Lifecycle and gates

| Stage | Required output | Gate to proceed |
|---|---|---|
| Intake | Linked issue/change, owner, user outcome, scope, priority | Request is actionable and approved |
| Requirements | Observable acceptance criteria, exclusions, assumptions, risks | Behavior and compatibility are understood |
| Design | Affected layers/interfaces, data/security considerations, verification plan | Design follows architecture; risky choices are approved |
| Implementation | Focused code/config/docs change and traceable tests | No unapproved scope or secrets; tests cover changed behavior |
| Verification | Test/build results, security and compatibility checks | Required checks pass or an approved exception is documented |
| Review | Human review evidence, findings addressed, complete diff reviewed | Required approvals and CI checks are satisfied |
| Release | Approved commit, release notes, rollout/rollback owner and plan when applicable | Release controls and target are established |
| Operations | Monitoring/feedback, incident handling, lessons and follow-up issues | Outcome is recorded and outstanding risks have owners |

The starter does not configure deployment. Release to production is blocked until an approved environment, access controls, approval process, monitoring, and rollback plan exist.

## Use this framework

1. Start with the issue templates in `.github/ISSUE_TEMPLATE/`.
2. Select the matching guide in [`../workflows/`](../workflows/).
3. Use repository instructions and the smallest applicable Copilot skill/agent.
4. Verify using [testing and quality](testing-and-quality.md) and [CI/CD guidance](ci-cd.md).
5. Link decisions and evidence as described in [traceability](traceability.md).
6. Use [operations and continuous improvement](continuous-improvement.md) to track incidents and improve the process.

## Tailoring and exceptions

Repository-specific rules take precedence over generic guidance. A deviation must identify the requirement, rationale, risk, compensating control, approver, and expiry/revisit date in the linked issue or PR. Do not waive security, privacy, or legal controls without the responsible owner.
