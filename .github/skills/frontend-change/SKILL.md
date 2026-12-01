---
name: frontend-change
description: Implement or review a React/Vite UI change while preserving request ownership, API errors, and catalogue interaction states.
---

# Frontend change

1. Inspect `frontend/src/App.jsx`, `frontend/src/api.js`, `frontend/src/main.jsx`, and relevant package scripts.
2. Keep fetch/URL/error behavior in `api.js`; keep page state and rendering in `App.jsx`.
3. Preserve loading, error, empty, search, and result states; encode URL values and do not invent fallback data.
4. Keep API base and CORS origin coordinated. Avoid new dependencies unless explicitly approved.
5. Run `npm run build` from `frontend` and report any behavior that lacks automated UI coverage.
