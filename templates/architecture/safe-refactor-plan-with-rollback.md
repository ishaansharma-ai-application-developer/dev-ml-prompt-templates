# Safe refactor plan with rollback

Break a risky refactor into reviewable stages with compatibility checks and rollback triggers.

## Prompt

```text
Create a risk-controlled refactoring plan for the codebase below. State the current behavior and invariants that must not change. Identify coupling, seams, dependencies, and migration risks. Break work into small independently verifiable stages; for each stage list files/components, exact change intent, tests, observability, compatibility requirements, and a rollback method. Include feature-flag or dual-path strategy only if justified. Define measurable exit criteria and stop/rollback triggers. Preserve public APIs and data formats unless an explicit migration is approved. Finish with a dependency-ordered checklist and a concise pull-request plan.

Codebase and refactor goal:
[describe]

Constraints, test coverage and deployment model:
[describe]
```
