---
applyTo: "**/*test*.py,**/*spec*.js,**/*spec*.jsx"
---

# Test-specific instructions

- Derive tests from requirement acceptance criteria and observable contracts.
- Prefer focused tests using existing fixtures and runners; avoid a second harness for the same behavior.
- Cover relevant valid, boundary, and invalid cases. Assert meaningful response status and data, not incidental implementation details.
- Keep tests deterministic and independent of network services, real credentials, production data, or wall-clock timing.
- Do not weaken, skip, or delete an assertion without recording the reason and an approved scope change.
- Run the narrowest applicable test first, then the documented full suite for affected components.
