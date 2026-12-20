---
name: no-comments
description: Strip narration, workaround and dead comments from a diff, keep only those that earn their place, and fix the code that needed explaining. Use in the ship step before review, or when the user asks to clean up comments.
---

# No comments

Delete every comment in scope that doesn't earn its place, then fix the code that made a comment seem necessary.

Scope is the files or diff the caller names, otherwise the current diff against the base branch (default `main`), working tree included. Touch nothing outside it.

## Keep list

Only these survive:

- Legal and license headers.
- Non-obvious behavior forced by something we can't reshape: an external dependency, platform, vendor or protocol.
- Formatter directives such as `// prettier-ignore`.
- Lint suppressions whose rule is faulty, pedantic or style-only.
- Doc comments that define a public API contract.
- Issue or RFC links that explain a constraint code can't express.

When unsure whether a comment is on the list, delete it.

## Steps

1. **Hunt.** Find every comment in scope: narration, banners, commented-out code, workaround explanations, long justifications.
2. **Test the claims.** Treat `IMPORTANT`, `do not remove`, `fine for now` and long justifications as claims, not proof. Read nearby code; if the claim isn't obvious there, trace the named symbol or ask why on it. Keep it only if it proves a keep-list case true today on a live path.
3. **Delete** everything that fails, without rewording it into a shorter excuse.
4. **Flag the code.** A surprise in our own code is a design flaw, not a comment. Mark the exact symbol for a rename, extraction, type or redesign that makes the behavior obvious. Do the same for a suppression whose rule catches real bugs or protects safety, and delete the suppression.
5. **Fix the flags.** Fix trivial ones directly: delete a dead path, drop a parameter, use the real API. If a fix needs a new shape, sketch it once for the whole set with `architect`, then make the smallest root-cause fix in scope and remove the workaround. Never add a guard for a symptom. Report out-of-scope root causes as open.
6. **Encode constraints.** For a comment like `do not change wording` or `talk to X before changing` that isn't about something we can't change, add the cheapest type, runtime check, test or lint in scope that enforces it, then delete the comment. If nothing cheap fits, delete it and report the constraint open.

## Report

Deletion count, comments kept with their keep-list reason, flagged symbols with one line each, fixes made, constraints encoded, and constraints and root causes left open.
