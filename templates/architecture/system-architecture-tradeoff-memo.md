# System architecture & trade-off memo

Compare viable designs and produce a decision memo with constraints, failure modes and migration steps.

## Prompt

```text
Act as a pragmatic staff engineer. Create an architecture decision memo for the system described below. Start with goals, non-goals, constraints, scale assumptions, and quality attributes. Compare at least two viable options across complexity, reliability, latency, cost, security, operability, and future change. Make trade-offs explicit; identify bottlenecks, failure modes, and operational ownership. Recommend one option with rationale, a component/data-flow outline, observability plan, rollout and migration steps, and unresolved questions. Label assumptions and avoid adding infrastructure without a clear need.

System and requirements:
[describe system]

Constraints and expected scale:
[add constraints]
```
