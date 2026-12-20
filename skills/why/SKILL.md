---
name: why
description: Explain why code works the way it does from the record: design rationale, why an option was picked, regressions, postmortems, or data-backed thresholds. Use in the understand step, or for "why is X like this". For runtime behavior, use how.
---

# Why

Answer "why is X like this?" from the record, not the code.

1. Find the commit that introduced the target and each later change to it (`git log -L`, blame).
2. Read their pull request discussions and linked issues, and other sources if the trail is thin.
3. Answer with what the authors wrote, cited. Mark your own inferences as inferences, and say what the record does not answer.
