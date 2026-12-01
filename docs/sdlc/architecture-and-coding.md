# Architecture and coding standards

## Current system boundaries

```text
Browser (React 18 / Vite)
  App.jsx: page state, interaction, rendering
  api.js: HTTP request, query encoding, API error
        |
        | HTTP, API base http://127.0.0.1:8000
        v
FastAPI (backend/app/main.py)
  routing, query validation, CORS, HTTP status/error mapping
        |
        v
Product service (backend/app/services/product_service.py)
  in-memory _PRODUCTS, filtering and lookup
        |
        v
Pydantic model (backend/app/models.py)
  response fields and invariants
```

Tests for HTTP contracts live in `backend/tests/test_products.py` and use FastAPI `TestClient`. There is no database, frontend unit-test runner, production API host, or deployment target.

## Project-specific contracts

- `GET /health` returns the health status object.
- `GET /api/products` returns active products; optional name search trims and compares case-insensitively.
- `GET /api/products/low-stock` returns active products at or below the non-negative threshold; default threshold is `5`.
- `GET /api/products/{product_id}` returns the matching product including inactive entries, or 404 when absent.
- Product prices are positive; stock quantities are non-negative.
- The frontend exposes loading, error, empty-results, and catalogue states.

Treat these as existing compatibility requirements unless the approved work item explicitly changes them. Update the implementation, tests, API documentation, and consumer behavior together when a contract change is approved.

## Coding rules

### Backend

- Keep request/response concerns in `main.py`, product operations in the service, and product schema constraints in `models.py`.
- Annotate routes and service functions. Use FastAPI and Pydantic for boundary validation; do not duplicate validation inconsistently.
- Return explicit HTTP errors for expected client-visible failures. Avoid leaking tracebacks, filesystem paths, or internal exception details.
- Keep data access deterministic and in-memory unless a separately approved persistence requirement exists.

### Frontend

- Keep network I/O and URL construction in `api.js`; keep React page state/rendering in `App.jsx`.
- Encode user-entered query values, surface request failures, and preserve loading/error/empty states.
- Keep API base and backend CORS origin aligned when changing local development addresses.
- Do not add a UI framework or state library for local state without an approved need.

### General and reviewability

- Prefer explicit names, narrow functions, existing dependencies, and small diffs.
- Validate all untrusted input at the boundary. Avoid silent fallback behavior and broad exception swallowing.
- Preserve public contracts and behavior unless the issue accepts the change.
- Record compatibility, migration, configuration, and rollback effects where relevant.
- Adapt the concepts for other stacks only in clearly identified generic guidance; do not obscure current project-specific facts.
