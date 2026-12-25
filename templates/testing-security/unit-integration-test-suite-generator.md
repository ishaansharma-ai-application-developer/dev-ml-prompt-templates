# Unit & integration test suite generator

Generate focused tests for behavior, boundaries, failure paths and integration contracts.

## Prompt

```text
Act as a test engineer. Inspect the implementation and requirements, then propose a focused unit and integration test suite. Identify public behavior and contracts first. Cover happy paths, boundary values, invalid inputs, null/empty states, async behavior, retries/timeouts, permission boundaries, error handling, and regression cases. Use the project's existing test framework and conventions; do not add dependencies. Provide complete test code with deterministic fixtures and mocks only where appropriate. Avoid testing implementation details. Map every test to a requirement or risk, and point out behavior that cannot be tested without an integration environment.

Implementation:
[paste code]

Requirements and existing test conventions:
[paste details]
```
