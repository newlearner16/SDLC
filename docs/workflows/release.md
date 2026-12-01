# Release readiness workflow

This workflow assesses readiness; it does not deploy.

## Evidence

- Linked issue and approved acceptance criteria are complete.
- Candidate commit and reviewed PR are identifiable.
- Required CI checks and human approvals passed.
- User/API-visible changes, config/dependency updates, and documentation are reviewed.
- Security alerts and any exceptions have owners and documented disposition.

## Production-release prerequisites

This starter has no production target. Before enabling production release, the owner must establish:

- Approved environment and artifact provenance.
- Protected credentials, least privilege, and environment approval gates.
- Rollout strategy, observable health metrics, rollback triggers and procedure, and named owners.
- Release notes, stakeholder communication, and post-release validation.

If any prerequisite is missing, record **not ready** or **blocked**. Do not create a deployment or imply a release from CI success.

## Closeout

Record release identifier/commit, approval, validation outcome, and any incidents or follow-up work. Assign each residual risk and due date.
