---
description: Trace an approved feature from requirements through implementation and verification.
mode: agent
---

Deliver the change for this approved work item: ${input:workItem:Issue link or requirement identifier}

Acceptance criteria:
${input:acceptanceCriteria:Observable behavior and required edge cases}

Follow `.github/copilot-instructions.md`, applicable scoped instructions, and `docs/workflows/feature-delivery.md`.
Inspect the relevant code and tests before editing. Preserve existing behavior outside these criteria. Implement the smallest complete change, add focused tests, update directly related docs, run relevant checks, and review the final diff.

If requirements are ambiguous in a way that changes public behavior, data handling, or security, stop and request clarification. Report the work item, changed areas, verification commands/results, and residual risks.
