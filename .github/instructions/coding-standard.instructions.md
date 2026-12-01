---
applyTo: "**/*.{py,js,jsx,md,json,yml,yaml}"
---

# Coding standard

## General

- Inspect source, callers, tests, configuration, and relevant documentation before changing behavior.
- Make the smallest complete change; preserve public routes, response shapes, function names, exports, and user-visible behavior unless requirements explicitly approve a change.
- Keep each change traceable to an issue or approved requirement. State acceptance criteria and affected interfaces before implementation.
- Prefer existing patterns. Avoid speculative abstractions, unrelated refactors, and dependency updates.
- Surface failures explicitly; do not hide errors behind broad catches, silent defaults, or success-shaped fallbacks.
- Update directly related tests, API documentation, setup guidance, and operational notes.

## Python and API

- Use type annotations for FastAPI routes and product service functions.
- Keep HTTP concerns in `backend/app/main.py`, product operations in `backend/app/services/product_service.py`, and response models in `backend/app/models.py`.
- Declare endpoint response models. Use FastAPI `Query` for request bounds and `HTTPException(status_code=404, detail="Product not found")` for missing product lookups.
- Use Pydantic `Field` constraints for model invariants. Follow PEP 8 and use descriptive `test_<behavior>` names.
- Reuse the module-level `TestClient` and assert status and response data in `backend/tests/test_products.py`.
- Preserve current semantics: catalogue and low-stock queries exclude inactive products; search trims and case-folds names; low-stock matching is inclusive with default `5`; ID lookup includes inactive products.
- Keep the in-memory store unless persistence is explicitly approved. Do not alter APIs to make tests easier.

## React and JavaScript

- Use ES modules and current React 18 function-component patterns.
- Put fetch calls, URL construction, and API error handling in `frontend/src/api.js`; keep page state and rendering in `frontend/src/App.jsx`.
- Encode search values with `encodeURIComponent`; surface request failures in the existing UI error state.
- Preserve loading, error, and empty-results states and the current search semantics.
- Keep JSX readable. Do not add a component library or state-management dependency for local UI changes.

## Tests and verification

- Backend: `python -m pytest` from `backend`.
- Frontend: `npm run build` from `frontend`.
- Test acceptance criteria and changed behavior, including boundary values and relevant invalid-input paths. Avoid tests that only restate constants or framework behavior.
- Do not claim a check passed unless it completed successfully. Report blockers and remaining risks.

## Security and operations

- Do not commit credentials, secrets, real customer or employee data, or environment-specific production settings.
- Validate untrusted input at the boundary, use least privilege, and avoid logging sensitive values.
- Never weaken tests, CI checks, or security controls merely to obtain a green result.
- Do not add a deployment workflow without an approved target, access model, rollback strategy, and required human approvals.
