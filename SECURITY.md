# Security policy

## Supported scope

This repository is a small reference application and SDLC framework. Security reports are welcome for the current default branch and supported dependency/workflow configuration.

## Reporting a vulnerability

Do not open a public issue or include exploit details, credentials, or personal data in a public pull request. Use GitHub's private vulnerability reporting feature for this repository when available, or contact the repository owner privately through GitHub. Include affected component, impact, and safe reproduction context.

If a credential or secret is exposed, notify the owner immediately, revoke/rotate it, and remove it from active history and artifacts through the approved process. Deleting a visible line alone does not invalidate a credential.

## Response expectations

The maintainer should acknowledge reports, assess impact and affected versions, coordinate a fix, and communicate resolution. Do not test against systems or data you do not own or have explicit authorization to assess.

## Security controls

- Keep GitHub Actions permissions least-privilege; do not expose secrets to untrusted pull-request code.
- Do not store secrets or real customer/employee data in source, issues, logs, or test fixtures.
- Review dependency and workflow changes; use automated checks as supporting evidence, not proof of security.
- Production deployment is intentionally not configured in this repository.
