# API contract & failure-mode review

Check request/response contracts, validation, rate limits, retries and safe error behavior.

## Prompt

```text
Review this API contract and implementation for correctness and resilience. Examine input validation, authentication/authorization assumptions, schema compatibility, pagination, idempotency, rate limiting, timeout/retry behavior, concurrency, error codes, sensitive-data exposure, and backward compatibility. Create a table of failure modes with trigger, user impact, detection, and mitigation. Propose contract tests and negative tests. Identify breaking changes and a safe versioning or rollout strategy. Do not infer guarantees that are not documented.

API specification and implementation:
[paste]

Clients, expected load and compatibility constraints:
[describe]
```
