---
description: Assess release readiness without merging, publishing, or deploying.
mode: agent
---

Assess this candidate change: ${input:workItem:Pull request or commit link}

Use `.github/agents/release-coordinator.agent.md` and `docs/workflows/release.md`. Verify available CI and review evidence, relevant docs, configuration/security changes, and production rollout/rollback controls if applicable.

Do not deploy or claim unverified checks passed. Return ready, not ready, or blocked, with evidence, missing controls, and follow-up owners.
