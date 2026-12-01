# Contributing

Contributions should follow the [SDLC handbook](docs/sdlc/README.md), repository Copilot instructions, and scoped standards in `.github/instructions/`.

## Before implementation

1. Link the change to an issue or approved requirement.
2. Define observable acceptance criteria and relevant boundary/error behavior.
3. Identify affected components, public interfaces, compatibility requirements, risks, and verification.
4. For unclear or behavior-changing requirements, ask for clarification before coding.

## Implementation and tests

- Keep changes focused and preserve the architecture described in the root README.
- Add or update tests for introduced behavior. Do not weaken existing checks to make a change pass.
- Backend or cross-stack changes: run `python -m pytest` from `backend`.
- Frontend changes: run `npm run build` from `frontend`.
- Update directly related documentation and configuration.

## Pull requests

- Use the pull request template and link the work item.
- Describe the behavior change, tests run and results, risks, and rollback/follow-up notes.
- Request review from an appropriate human owner. AI review does not replace required human approval.
- Do not merge with required checks failing or unresolved blocking findings.

## Security

Never commit credentials, secrets, personal data, or production configuration. Review [SECURITY.md](SECURITY.md) before reporting a suspected exposure.
