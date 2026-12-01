# Testing and quality guidelines

## Test strategy

Derive tests from acceptance criteria and observable contracts. Use the narrowest reliable test level:

1. **Unit/service checks:** add only when a behavior has meaningful isolated logic.
2. **API contract checks:** use the existing FastAPI `TestClient` in `backend/tests/test_products.py`.
3. **Frontend checks:** the current project has no UI test runner; `npm run build` checks compilation/bundling, not browser behavior.
4. **Cross-stack/manual checks:** use for changed integration behavior when unit/API checks cannot verify the user journey; record environment and results.

Tests should be deterministic, fast, independent, and free of production data, real credentials, and unapproved network calls.

## Coverage expectations

For changed behavior, cover as applicable:

- Normal valid input/output and response shape.
- Boundary values (empty/whitespace, zero, limits, threshold inclusivity).
- Invalid input and expected status/error behavior.
- Missing records and downstream failures.
- Compatibility with existing callers, product semantics, and UI loading/error/empty states.

Avoid private implementation assertions, redundant constant checks, timing sleeps, and tests that merely repeat the implementation. Do not remove or weaken assertions without approved rationale.

## Project commands

From `backend`:

```powershell
python -m pytest
```

From `frontend`:

```powershell
npm install
npm run build
```

The GitHub Actions CI workflow runs the backend suite and frontend build on pushes to `main` and pull requests targeting `main`. Extend the suite only when new behavior or a clear risk requires it; update these instructions and CI together.

## Verification report

For every PR, report checks with exact command, pass/fail, and relevant environment. Distinguish:

- test suite passed;
- build completed;
- manual behavior checked;
- checks not run or not available.

A passing build does not prove runtime correctness. Do not claim UI coverage where no automated UI tests exist.
