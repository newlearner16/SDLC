---
applyTo: ".github/workflows/**/*.{yml,yaml}"
---

# GitHub Actions instructions

- Grant only the minimum required `permissions`; use read-only repository access by default.
- Pin third-party actions to reviewed immutable commit SHAs where practical and retain a version comment for maintainers.
- Use explicit runtime versions, bounded triggers, and least-privilege job scopes. Avoid secrets in logs and artifacts.
- Do not use `pull_request_target` to run untrusted pull-request code with write credentials.
- Keep CI deterministic and fail on test/build/security errors. Do not add deployment until the project has an approved environment, protected credentials, approval gates, and rollback plan.
- Validate workflow syntax and confirm the documented commands match the project manifests.
