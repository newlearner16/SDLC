---
name: backend-api-change
description: Safely implement or review a FastAPI product API change while preserving the project's service, model, and HTTP boundaries.
---

# Backend API change

1. Read `backend/app/main.py`, `backend/app/models.py`, `backend/app/services/product_service.py`, and related endpoint tests.
2. Confirm route, query/path validation, response schema, error behavior, and compatibility requirements.
3. Keep HTTP behavior in `main.py`, product operations in the service, and field invariants in Pydantic models.
4. Add focused `TestClient` coverage for accepted behavior, boundary conditions, and relevant failures.
5. Preserve inactive-product, search, threshold, and lookup semantics unless approved criteria change them.
6. Run `python -m pytest` from `backend`; report the result and any unverified contract.

Do not add persistence or change public API behavior solely for convenience.
