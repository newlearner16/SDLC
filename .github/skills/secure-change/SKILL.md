---
name: secure-change
description: Apply defensive security checks to a code change without performing exploit attempts or accessing unauthorized systems.
---

# Secure change

1. Identify trust boundaries, user-controlled input, sensitive data, privileges, and external dependencies touched.
2. Check validation, authorization where present, error disclosure, logging, secret handling, dependency impact, and least privilege.
3. Confirm no secrets, real personal data, production endpoints, or unsafe debug traces enter the diff.
4. Review the change and its tests statically; do not run exploit payloads against live or third-party systems.
5. Record findings with affected files, impact, evidence, and a safe remediation recommendation; do not silently alter unrelated code.
6. Re-run relevant tests and report unresolved risk. Escalate suspected exposure through `SECURITY.md`.
