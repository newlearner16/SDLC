# Feature delivery workflow

## 1. Intake and requirements

- Create/link a feature issue and assign an accountable owner.
- Describe the user/business outcome, scope exclusions, acceptance criteria, and priority.
- Identify API/UI/data/configuration interfaces, compatibility expectations, risks, and dependencies.
- Resolve ambiguity that changes behavior, data handling, or security before coding.

## 2. Design

- Read relevant code, tests, scoped instructions, and [architecture standards](../sdlc/architecture-and-coding.md).
- Select the correct layer; keep the design proportional to the existing small application.
- Define verification for each acceptance criterion and any manual check.
- Obtain approval for API contract, persistence, dependency, security, or operational changes.

## 3. Implementation

- Use the Feature Implementer agent or feature-delivery prompt as support.
- Make the smallest complete change; preserve unrelated behavior.
- Add focused tests and update directly related docs/configuration in the same change.
- Do not add secrets, production endpoints, or unapproved infrastructure.

## 4. Verification and review

- Run backend tests and/or frontend build as applicable; record exact commands/results.
- Check boundaries, errors, regressions, API/UI compatibility, and security.
- Open a PR using the template; link the issue and map acceptance criteria to evidence.
- Obtain independent human review and required CI checks; resolve findings.

## 5. Closeout

- Merge only through repository branch controls.
- Record release/deployment separately; CI is not deployment.
- Close the issue when criteria are verified and follow-up risks are owned.
