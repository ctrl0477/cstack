---
name: correct
description: Find the mistakes agents keep repeating in this repo and make each one impossible, preferring architecture, then types, then lints, then tests, and docs last. Use when the user says agents keep making a mistake, or asks to correct the repo. A single bug report is not a repeat.
---

# Correct

Change the repo so the next agent can't make the mistakes the user keeps correcting.

Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.

## Steps

When the user names one repeated mistake, take only that class through the steps below. Sweep the whole repo only when they ask you to correct it.

1. **Find the classes.** Read recent commits, reverts, review comments, `CLAUDE.md` and other agent instruction files, and comments that explain workarounds. Group the mistakes into classes. A class counts once it has happened twice.
2. **Pick the highest level that works** for each class:
   1. **Architecture.** Apply `architect`'s rules: one owner per piece of state, one supported way per task. Hide internals so the wrong import fails. Replace hand-synced lists with one source of truth. Delete old ways and dead code an agent would copy.
   2. **Types, then lints.** Make the bad state impossible to write. If bad code still compiles, add a lint or CI check whose error names the file, type or function to use instead. If the pattern is already common, fail only when a change adds more.
   3. **Tests of behavior.** Fix or delete any test that passes when its behavior breaks, or fails when only internals change.
   4. **Docs or agent rules.** Use them last and only for judgment calls, since nothing fails when an agent skips them. Make such a rule prominent and give an example of the mistake.
3. **Fix and prove.** Fix the most frequent classes now, one commit each. Prove each new check fails on a real past mistake. Run the same command locally and in CI. Put any exception on the offending line with a reason.
4. **Keep the rule table** in `CLAUDE.md`, pairing each rule with what enforces it. When the user corrects you, fix the mistake and add the rule. If the rule was already there and nothing enforces it, fix it at a higher level in the same change. Drop a rule once its mistake can't happen.

## Report

Each class with its evidence, the level you picked, and why a higher level didn't work.
