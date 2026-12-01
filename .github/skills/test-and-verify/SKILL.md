---
name: test-and-verify
description: Build a risk-based verification plan and run the project's available backend and frontend checks.
---

# Test and verify

1. Derive tests from acceptance criteria and changed interfaces.
2. Run the narrowest relevant check first: a pytest node for a small backend change, or the frontend build for UI changes.
3. For backend or cross-stack changes, run `python -m pytest` from `backend`.
4. For frontend changes, run `npm run build` from `frontend`.
5. Check relevant boundary, invalid-input, error, and regression behavior; avoid tests that just encode constants.
6. Report exact commands, outcomes, and checks not available. Do not treat a successful build as proof of runtime behavior.
