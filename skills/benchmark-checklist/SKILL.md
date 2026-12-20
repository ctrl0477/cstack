---
name: benchmark-checklist
description: Vet a measured number (limiter, tuning, limits, errors, repeatability, relevance, and whether the work happened) before you report or act on it. Use in the verify step whenever you run a benchmark, report a speedup or regression, or compare eval results.
---

# Benchmark checklist

Vet any performance number before you report it or act on it: a before and after, a regression claim, a metric to hill-climb, or a choice between libraries or configs. Answer each question with evidence from a run, not a guess from the code.

For a quick ballpark the user asked for, one run is enough. Still check questions 4 and 7, and say it is one run. A choice between options is never a ballpark.

## Before you run

1. Write the claim you expect to make, in the words you would ship ("export is 30% faster at p50 on the 60k-row dataset"), and the result that would change your decision. The questions test that sentence.
2. Read the measurement script. Note what it times, counts and ignores.
3. Check load (`uptime`) and cores (`nproc`). If the machine is busy and you can't stop what's running, interleave the sides so both see the same noise, and say so.

## Questions

1. **Why not double?** Name the limiter. Profile in a run you don't report (CPU per process, a runtime profiler, I/O wait, syscall counts) and map the hot spot to source. Watch the load generator too: if it saturates first, you measured it. If a change didn't move the number, the limiter explains why.
2. **Was it tuned?** Run every side as production runs it: release builds, production flags, batching, pools, caches as warm or cold as production, same versions and data. A limiter that is a setting (a commit per row, a debug build, a missing index) means that side is untuned. Tune it and rerun before picking a winner, or pick none.
3. **Did it break limits?** Do the arithmetic against disk, network and core capacity. Removing a piece that takes 10% of the run makes it at most about 11% faster. A result past a limit measured a cache, a no-op or a bug.
4. **Did it error?** Count failures and non-success responses, and check outputs are correct, not just present. Rejections are fast; timeouts and retries are slow. Add the count if the script lacks it.
5. **Does it reproduce?** Run each side at least 5 times, alternating A and B, so warmup and drift favor neither. Report median and range. A gap smaller than run-to-run spread is no measurable difference. For a close call, use a rank-sum test.
6. **Does it matter?** Measure the end-to-end path a user waits on, with realistic sizes and concurrency, and report a micro result as a share of it.
7. **Did it even happen?** Confirm the work ran inside the timed region. Lazy code (generators nobody iterates, promises nobody awaits, results the JIT discards) and timeouts give numbers for work that never happened.

For an eval result rather than a timing, ask whether every run did the task, whether the gap holds across trials and models, and whether the scenario matters.

## Report

- Lead with the verdict: faster, slower, no measurable difference, or inconclusive.
- Give the number with its unit, run count, range and limiter: "p50 41 ms → 33 ms, median of 7 runs per side, range 32 to 35 ms after, bound by JSON parsing on one core."
- Call it inconclusive when you can't name the limiter, a side ran untuned, or you couldn't check questions 4 and 7. Name the gap.
- Keep a pull request body to one primary number; put runs and evidence in a linked file.
- Vet a baseline before planning from it. When a metric loop starts, freeze a harness that prints error and work counts, so every keep-or-revert checks questions 4 and 7.
