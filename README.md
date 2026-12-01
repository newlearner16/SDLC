# EY SDLC Level 3 Standards

A reusable, review-ready software delivery framework for the Reliance Digital Store Operations project. It combines project-specific Copilot guidance with documented engineering practices for requirements, implementation, testing, security, review, release, and operational follow-up.

The repository includes the Reliance Digital sample application so the standards can be exercised against its actual FastAPI and React/Vite architecture. The standards are written to be adaptable; technology-specific rules are identified as project rules.

## Start here

- [SDLC handbook](docs/sdlc/README.md) — lifecycle, responsibilities, evidence, and adoption.
- [Architecture and coding standards](docs/sdlc/architecture-and-coding.md)
- [Testing and quality guidelines](docs/sdlc/testing-and-quality.md)
- [Security guardrails](docs/sdlc/security.md)
- [CI/CD and release practices](docs/sdlc/ci-cd.md)
- [Traceability and change control](docs/sdlc/traceability.md)
- [Operations and continuous improvement](docs/sdlc/continuous-improvement.md)
- [Operational workflows](docs/workflows/)
- [Contributing](CONTRIBUTING.md)
- [Security reporting](SECURITY.md)

## GitHub Copilot resources

| Resource | Location | Purpose |
|---|---|---|
| Repository instructions | `.github/copilot-instructions.md` | Shared context and non-negotiable project conventions |
| Scoped instructions | `.github/instructions/` | Backend, frontend, tests, and workflow-specific rules |
| Specialized agents | `.github/agents/` | Implementation, testing, review, and security roles |
| Reusable skills | `.github/skills/` | Repeatable tasks with bounded procedures and verification |
| Prompt workflows | `.github/prompts/` | Requirement, implementation, review, and release checklists |

Use the built-in skills and agents as aids, not substitutes for human ownership, approvals, or repository controls.

## Project architecture

- **Backend:** Python 3.11+, FastAPI. `backend/app/main.py` owns HTTP routes, query validation, CORS, and HTTP error mapping. `backend/app/services/product_service.py` owns in-memory product filtering and lookups. `backend/app/models.py` defines Pydantic response constraints.
- **Frontend:** React 18, Vite, JavaScript. `frontend/src/App.jsx` owns page state and rendering. `frontend/src/api.js` owns product HTTP calls. `frontend/src/main.jsx` mounts the app.
- **Tests:** pytest and FastAPI `TestClient` in `backend/tests/test_products.py`; Vite production build validates the frontend.
- **Persistence:** none. Product data is intentionally held in memory; do not introduce a database without an approved requirement.

### Preserve current product behavior

- Catalogue and low-stock results exclude inactive products.
- Name search trims input and matches product names case-insensitively.
- Low-stock threshold defaults to `5`, rejects negative values, and is inclusive.
- ID lookup currently includes inactive products.
- Preserve route paths, response shapes, and frontend loading, error, and empty states unless an approved requirement explicitly changes them.

## Run and verify the application

Backend, from the repository root:

```powershell
python -m pip install -r backend/requirements.txt
python -m uvicorn app.main:app --app-dir backend --reload
```

In another terminal:

```powershell
cd frontend
npm install
npm run dev
```

Run the backend tests from `backend` and the frontend production build from `frontend`:

```powershell
cd backend
python -m pytest
cd ..\frontend
npm run build
```

The API is available at `http://127.0.0.1:8000`; interactive API documentation is at `/docs`. Vite normally serves the UI at `http://localhost:5173`.

## Delivery lifecycle

1. Capture the requirement, acceptance criteria, risk, and traceability link.
2. Plan a minimal change against the documented architecture and public interfaces.
3. Implement in the correct layer; keep dependencies, secrets, and operational changes controlled.
4. Add focused tests for changed behavior and relevant boundary/negative paths.
5. Review the diff for scope, behavior, security, tests, documentation, and compatibility.
6. Merge only through reviewed pull requests with required checks passing.
7. Release deliberately; monitor, communicate, and record follow-up or rollback evidence.

The exact checklists and evidence expectations are in the [SDLC handbook](docs/sdlc/README.md) and [workflow guides](docs/workflows/).

## Repository status and limitations

This starter has backend API tests and a frontend build, but no frontend unit-test runner, lint script, deployment target, database, or production secrets configuration. CI verifies the checks that exist and does not invent a deployment. Add new quality gates only with an explicit project decision and maintainable ownership.
