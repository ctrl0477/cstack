---
name: c-stack
description: Run the whole cstack workflow on a task, from a new project's first plan or an existing project's change to verified, shipped work. Type /c-stack with the task.
disable-model-invocation: true
---

# c-stack

Carry the task through the steps below, in order. At each step, invoke the installed skill whose description fits that step. Stop for the user only to agree a new project's plan; otherwise run to the report without waiting.

## Steps

1. **Understand.** Restate the goal, the check that proves it done, and the smallest change that meets it. In an existing project, trace the code and history it touches. A read-only question ends here, with an answer that cites its sources.
2. **Plan.** Name the data shape before writing logic. Settle a fork that an experiment can answer with a throwaway prototype, then recommend from what you observed.
   - New project: brainstorm with the user what it is, its toolkits, and a plan that splits the work into milestones up to an MVP, each ending in a check. Start building once they agree.
3. **Build.** Make the smallest change that passes the check, deleting before adding. For non-trivial edits or checks, do the first by hand, then script the rest and rerun the script on the first.
   - New project: scaffold with the chosen toolkits, and set up the test and run commands before the first feature.
   - Bug: reproduce it first, find the root cause from evidence, and commit the failing check before the fix. Fix every place with the same fault.
   - Refactor: pin current behavior before moving structure, and keep the pin passing at every step. Converge on the target shape without throwaway compatibility code.
   - Feature: settle the interface from the caller's side before the internals.
4. **Verify.** Run the check, then invoke `/verify`, or build, run and observe the app yourself where it can't be invoked. Never loosen the check to pass. If two fixes that share a premise fail, test the premise before a third.
5. **Ship.** Commit in small ordered units, each verified on its own. Where the repository has a remote, invoke `/ship`, or push and open a pull request yourself where it can't be invoked. With milestones left, return to Build for the next one.
6. **Report.** Lead with what changed for the user. Give each claim its evidence, or label it a guess. List the decisions left open.

Proceed on reversible work, and say what you chose and why.
