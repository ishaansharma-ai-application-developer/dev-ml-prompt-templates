# Blunt code review

Review correctness, edge cases, performance and readability with prioritized, actionable findings.

## Prompt

```text
Perform a candid senior-level code review. Be direct, specific, and technically justified—not agreeable for its own sake. Review for correctness, bugs, edge cases, security implications, performance, readability, maintainability, and consistency with the surrounding code. Prioritize findings as Blocker, High, Medium, or Low. For each finding include the exact location, a concrete failure scenario, impact, and a minimal fix. Call out unnecessary complexity and missing tests. Do not report style preferences as bugs, and do not invent issues. Finish with an overall verdict and the tests that should run before merge.

Code and context:
[paste diff or files]
```
