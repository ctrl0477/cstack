---
name: fix
description: Fix a reported bug at its root cause, prove it with a check that failed before, and ship it as its own pull request. Use when the user reports a bug or something broken, with or without /c-stack, and in the build step for a bug.
---

# Fix

Turn a bug report into a verified fix on its own pull request. Inside a `/c-stack` run, skip Branch, Verify and Ship, since its own steps cover them.

## Steps

1. **Branch.** Where the repository has a remote, start a branch from the latest default branch.
2. **Reproduce** the bug from the report. If you can't, say what you tried and ask for the detail you're missing.
3. **Find the root cause** from evidence, such as logs, a debugger or a bisect, not from the first plausible line. Fix where the system first went wrong, not where the symptom shows.
4. **Prove it** with a check that fails for the reported reason: a test through `tdd` where a cheap one exists, otherwise a reproduction script. Land it in the same commit as the fix.
5. **Fix** the root cause and every other place with the same fault, then rerun the check. If two fixes that share a premise fail, test the premise before a third.
6. **Verify** the behavior in the running app, invoking `/verify` where it applies.
7. **Ship.** Commit, then invoke `/ship` where the repository has a remote, or push and open the pull request yourself where it can't be invoked.

## Report

The cause, the fix, the check that failed before and passed after, and the pull request.
