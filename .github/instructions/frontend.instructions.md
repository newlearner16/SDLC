---
applyTo: "frontend/src/**/*.{js,jsx}"
---

# Frontend-specific instructions

- Put HTTP communication and URL encoding in `frontend/src/api.js`; keep page state and rendering in `frontend/src/App.jsx`.
- Preserve React 18 function-component conventions and the loading, error, empty, and search states.
- Keep API failure visible to the user through the existing error path; do not silently substitute sample data.
- Keep the API base and backend CORS origin aligned when changing local development addresses.
- Do not add dependencies without an approved need and an update to the lockfile.
- Run `npm run build` from `frontend` after UI changes.
