---
name: tdd
description: Write a focused failing test before fixing a bug, then make it pass. Use in the build step when the bug has an obvious cheap local test target, or when the user asks for TDD, a failing test or a regression test. Skip when the test path is unclear, expensive or integration-heavy.
---

# TDD

Make the broken behavior executable before changing production code: a focused regression test that fails before the fix and passes after it.

## Steps

1. **Understand the bug.** Name the intended behavior, the current behavior, the affected path and the smallest reproduction.
2. **Choose the narrowest check** already used for that code path: unit, component, integration or regression test. If no practical test path exists, use the closest executable check instead (a targeted script, a reproduction command, browser automation, a log assertion) rather than build a harness from scratch.
3. **Write the failing test.** Drive the code through its public interface with a concrete input, and derive the expected value from the requirement, not from the code under test.
4. **Run it before fixing.** Confirm it fails for the intended reason. If it passes or fails for another reason, fix the test first.
5. **Fix the bug** with the smallest change that meets the intended behavior and keeps nearby contracts.
6. **Rerun it** and confirm it passes.

## A good test

Judge each test you write, change or keep against two imagined edits. If the behavior breaks (a wrong value, a skipped or doubled effect), the test must fail. If only the internals change, it must still pass. Rewrite or delete a test that misses either.

Prefer no new test over a bad one: one that mostly tests mocks, pins internals, depends on timing or global state, or needs heavy infrastructure for a small fix. Never weaken an assertion to match a wrong implementation. Make a flaky bug's test deterministic. Land the focused test before widening coverage.

## Report

Name the test or check that failed before and the failure it gave, and the run that passed after. If you couldn't show a failure first, say why and name the check you used instead.
