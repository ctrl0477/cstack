---
name: c-stack
description: Run the whole cstack workflow on a task. A new project goes from a brainstormed plan to a shipped MVP, and a change to an existing project goes straight to verified, shipped work. Type /c-stack with the task.
disable-model-invocation: true
---

# c-stack

Carry the task through the steps below, in order. At each step, invoke every installed skill whose description fits that step. Stop for the user only to agree on a new project's plan. Otherwise run to the report without waiting, and say what you chose and why.

## Steps

1. **Understand.** Restate the goal and the check that proves it done. In an existing project, trace the code and history it touches.
2. **Plan.** Name the data shape before writing logic. When an experiment can settle a design fork, build a throwaway prototype and choose from what you observed.
   - New project: brainstorm with the user what it is, its toolkits, whether it gets a GitHub repository, and a plan that splits the work into milestones up to an MVP, each ending in a check. Recommend from any prototypes. Start building once they agree.
3. **Build.** Make the smallest change that passes the check, deleting before adding. When the same edit or check repeats across many places, do one by hand, script the rest, and confirm the script reproduces the one you did by hand.
   - New project: init git unless the folder is already in a repository, create the agreed repository, scaffold with the chosen toolkits, and set up the test and run commands before the first feature.
   - Existing project with a remote: if you're on the default branch, start a branch from its latest commit, so the change gets its own pull request. Stay on any other branch.
   - Bug: prove it with a failing check before the fix, and fix the root cause everywhere it occurs.
   - Refactor: pin current behavior before moving structure, and keep the pin passing at every step. Converge on the target shape without throwaway compatibility code.
   - Feature: settle the interface from the caller's side before the internals.
4. **Verify.** Run the check, then invoke `/verify`, or build, run and observe the app yourself where it can't be invoked. Never loosen the check to pass. If two fixes that share a premise fail, test the premise before a third.
5. **Ship.** Commit in small ordered units, each verified on its own. Where the repository has a remote, invoke `/ship`, or push and open a pull request yourself where it can't be invoked.
   - New project: commit each milestone and return to Build for the next. Ship once, at the MVP.
6. **Report.** Lead with what changed for the user. Give each claim its evidence, or label it a guess. Name the skills you used, and list the decisions left open.
