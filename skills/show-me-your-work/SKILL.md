---
name: show-me-your-work
description: Keep a reviewable decision trail for long or unattended work, a TSV log with one row per decision (what, why, evidence, result). Use in the build step for autonomous or multi-phase runs and work the user reviews after stepping away, or when the user asks to see your work.
---

# Show me your work

Keep one decision log for the run, then audit it against what happened before handing back.

## The log

A TSV file, one row per decision, append-only. Cells stay on one line. Columns:

- **ts.** ISO 8601 timestamp.
- **phase.** The phase or workstream.
- **decision.** What was chosen or done, in one line.
- **why.** The reason in plain words.
- **evidence.** A pointer that proves it: commit SHA, PR number, `file:line`, or an artifact path. Never a paragraph.
- **result.** The outcome: `tests green`, `reverted`, `open`, `INCONCLUSIVE`.

```
ts	phase	decision	why	evidence	result
2026-05-24T09:40:00Z	harness	took screenshots of the old version before changing anything	to compare old against new and catch any visual change	scripts/snapshot.sh, baseline/	saved 120 reference screenshots
2026-05-24T11:15:00Z	widget	moved the widget styles over without changing how it looks	keep the change small and the result identical	commit 7c21e0a, pixel-diff 0	looks identical, tests pass
```

Keep it at `decisions.tsv` in the work directory, or `.audit/<task-slug>.tsv` when several efforts run at once, and out of git. Commit it only when a reviewer needs the trail to trust the result.

## Steps

1. **Log decision points**, not every action: a fork chosen, a unit finished with its check result, a pivot or revert with its trigger, a blocker. One row per loop iteration. Append with `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`, which stamps `ts`, writes the header on first use, flattens tabs and newlines, and quotes cells a spreadsheet would run as formulas. Write rows plainly, through `unslop`. Prefer evidence that committed scripts produce.
2. **Mark runs.** A run is one session, including its later turns. When a run adds to a log that already has rows, its first row has phase `start`, names the `ts` range of earlier rows it didn't write, and names this session as evidence. Read the last rows before writing to see whether another run wrote since; if so, start again with a `start` row. Use `start` for nothing else.
3. **Correct, never edit.** A wrong call gets a new row that supersedes it. Never edit or delete a row.
4. **Audit before handing back.** Read this session's transcript, the newest `.jsonl` in this project's folder under `~/.claude/projects/`, and no other project's. Walk this run's rows against it. Each row must map to a real decision or action, and its evidence must resolve and show what it claims. Add a row for any fork, pivot or abandoned approach that shaped the work but isn't logged. Supersede a row that is wrong with what actually happened.
5. **Flag for the user.** End the reply with an **Attention** section that points to the rows the user should check: weak or missing evidence, checks claimed without proof in the transcript, risky choices, and gaps a skim would miss. "No flags" is a valid value.

Render the log with `column -s$'\t' -t decisions.tsv`. Other skills that need an audit trail hand it to this skill rather than define their own format.
