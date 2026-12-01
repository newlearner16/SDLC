---
applyTo: "backend/**/*.py"
---

# Backend-specific instructions

- Keep route definitions, HTTP validation, CORS, and HTTP errors in `backend/app/main.py`.
- Keep catalogue filtering and product lookup in `backend/app/services/product_service.py`; preserve the in-memory data source.
- Keep response-model fields and invariants in `backend/app/models.py`.
- Maintain the current endpoint contracts and semantics described in `.github/copilot-instructions.md`.
- Validate inputs at API boundaries with FastAPI/Pydantic. Avoid leaking stack traces, internal paths, or sensitive values in responses.
- Use explicit type annotations and small, focused functions.
- Add behavior tests in `backend/tests/test_products.py` and run `python -m pytest` from `backend`.
