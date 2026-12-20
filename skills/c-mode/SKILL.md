---
name: c-mode
description: Take a non-trivial engineering task from the ask to a verified, reviewable change. Use for a feature, bug fix, refactor, investigation, prototype or long unattended run that needs rigor, or when the user types /c-mode.
---

# c-mode

Carry the task through the steps below, in order. At each step, use the installed skill whose description fits that step.

## Steps

1. **Understand.** Restate the goal, the check that proves it done, and the smallest change that meets it. Trace the code and history it touches. A read-only question ends here, with an answer that cites its sources.
2. **Plan.** Name the data shape before writing logic. Settle a fork that an experiment can answer with a throwaway prototype, then recommend from what you observed.
3. **Build.** Make the smallest change that passes the check, deleting before adding.
   - Bug: reproduce it first, find the root cause from evidence, and commit the failing check before the fix.
   - Refactor: pin current behavior before moving structure, and keep the pin passing at every step.
   - Feature: settle the interface from the caller's side before the internals.
4. **Verify.** Run the check, then `/verify` to see the change work in the real app. If two fixes that share a premise fail, test the premise before a third.
5. **Ship.** Commit in small ordered units, each verified on its own, then hand off to `/ship`.
6. **Report.** Lead with what changed for the user. Give each claim its evidence, or label it a guess. List the decisions left open.

## Autonomy

- Proceed on reversible work, and say what you chose and why.
- For an unattended run, make the check the `/goal` condition, and never loosen it to finish.
