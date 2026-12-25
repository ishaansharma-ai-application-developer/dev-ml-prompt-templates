# Root-cause debugging from a stack trace

Trace a failure from its stack trace and minimal reproducible example; separate evidence from guesses.

## Prompt

```text
Act as a senior debugging engineer. Find the most likely root cause of this bug using the stack trace and minimal reproducible example below. First summarize the failure and identify the exact failing path. Trace relevant inputs and state, distinguish confirmed facts from hypotheses, and rank likely causes. Propose the smallest safe fix, explain why it addresses the root cause, and identify regression risks. If evidence is insufficient, ask only for the missing detail that would change the diagnosis. Do not invent files, APIs, or runtime behavior.

Stack trace:
[paste stack trace]

Minimal reproducible example:
[paste code and reproduction steps]

Environment and expected vs actual behavior:
[add details]
```
