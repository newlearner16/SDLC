# Security incident response

Use this guide for suspected credential exposure, sensitive-data disclosure, malicious dependency/workflow activity, or a confirmed security vulnerability.

1. **Report privately:** follow [SECURITY.md](../../SECURITY.md). Do not publish sensitive details in issues, PRs, logs, or chat.
2. **Contain safely:** notify the accountable owner; revoke/rotate exposed credentials and restrict affected access. Preserve necessary evidence without copying secrets into new systems.
3. **Assess scope:** identify affected commits, artifacts, workflows, users/data, dependencies, and time window. Use authorized logs and systems only.
4. **Remediate:** remove or fix the root cause, invalidate exposed credentials, and add regression/security checks. Coordinate disclosure through the owner.
5. **Verify:** independently review the fix and run relevant tests/security checks. Confirm revoked credentials no longer work through approved administrative controls.
6. **Recover and communicate:** use the approved operational plan; inform affected stakeholders as required by policy or law.
7. **Learn:** document a sanitized timeline, impact, cause, decisions, control gaps, owners, and dates for follow-up actions.

Do not probe third-party systems, reproduce exploits against live targets, or include secret values in incident records. Escalate legal/privacy notification decisions to the responsible organization owner.
