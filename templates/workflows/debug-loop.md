# Debug loop

Reproduce → capture logs and environment → isolate the smallest failing case → form one testable hypothesis → change one variable → add a regression test → verify the fix.

## Checklist

- [ ] Record expected and actual behavior.
- [ ] Reduce to a minimal reproduction.
- [ ] Trace evidence before guessing.
- [ ] Test one hypothesis at a time.
- [ ] Add a regression test and verify adjacent paths.
