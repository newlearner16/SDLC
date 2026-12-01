---
description: Perform a read-only review of the current change against requirements and repository standards.
mode: agent
---

Review the current diff against this work item: ${input:workItem:Issue link or requirement identifier}

Use `.github/agents/code-reviewer.agent.md`, applicable instructions, and `docs/workflows/change-review.md`. Read the full relevant diff and source context. Do not edit files.

Return actionable findings first, with severity and file/line evidence; then list review scope, checks not run, and residual risk. Do not report style preferences as defects or invent evidence.
