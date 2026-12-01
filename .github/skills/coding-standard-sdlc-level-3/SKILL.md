---
name: coding-standard-sdlc-level-3
description: Deliver traceable, minimally scoped, tested, review-ready changes that follow the Reliance Digital Store Operations architecture and SDLC Level 3 controls.
---

# SDLC Level 3 implementation standard

Use for cross-layer changes, behavior changes, and work requiring documented requirements, review, and verification.

## Sources of truth

1. Apply `.github/instructions/coding-standard.instructions.md` and the relevant path-specific instructions.
2. Follow the project architecture in `.github/copilot-instructions.md` and `docs/sdlc/architecture-and-coding.md`.
3. Preserve repository conventions; do not use general guidance to override a stricter project rule.

## Plan and trace

1. Read the relevant source, tests, config, and documentation.
2. Identify the requirement/issue, acceptance criteria, affected layers, interfaces, risk, and rollback implications.
3. Keep the work linked to its issue or change record; split independent work only when it reduces risk.
4. Choose the smallest implementation that meets every acceptance criterion.

## Implement safely

- Preserve routes, response formats, exports, data semantics, and UI states unless explicitly approved otherwise.
- Keep HTTP, service, model, API client, and rendering responsibilities in their existing layers.
- Validate inputs, handle missing values and external failures explicitly, and avoid broad catches or silent fallbacks.
- Do not add persistence, dependencies, secrets, or production configuration without approval.
- Update directly related tests, docs, and operational/configuration files as one coherent change.

## Verify and hand over

1. Run targeted checks: `python -m pytest` from `backend` and/or `npm run build` from `frontend`.
2. Check acceptance criteria, relevant edge cases, compatibility, security, and regression risk.
3. Review the full diff for unrelated files, debug artifacts, secrets, and accidental behavior changes.
4. Report changed areas, commands/results, blocked checks, residual risks, and follow-up work.
