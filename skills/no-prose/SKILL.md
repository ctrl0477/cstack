---
name: no-prose
description: Audit agent-facing prose (CLAUDE.md, AGENTS.md, skills, rules, specs), replace enforceable rules with code, types, lints and tests, and prune what's left. Use in the ship step when a change adds or edits agent instructions, or when the user asks to cut instruction bloat.
---

# No prose

Replace agent-facing prose with checks that enforce it, and keep only the text an agent would get wrong without.

Scope is the repository, or the files and directories the caller names.

## Steps

1. **Inventory.** List every agent-facing text file in scope: `CLAUDE.md` at any level, `AGENTS.md`, `.claude/skills/**`, `.claude/rules/**`, and architecture or spec docs. For a multi-file audit, record byte sizes before and after. Classify each claim, not each file: restates code or an existing check, mechanically enforceable, or a judgment call.
2. **Delete what's already enforced.** Remove claims that restate code, types, package scripts, or rules a linter or compiler already checks.
3. **Enforce what can be.** Turn each enforceable claim into a type, a typed API, a lint whose error names the replacement, or a test. Prove each check fails on a real violation, then delete the prose it replaces, leaving no copy beside the check. Keep operational, security and policy guardrails until code that enforces them exists and passes.
4. **Prune the judgment calls.** Keep a claim only if an agent working in this repo would likely get it wrong without it, and it isn't general knowledge the agent already has. Cut examples and rationale the rule doesn't need.
5. **Place the survivors.** Keep always-on files such as the root `CLAUDE.md` to the few rules every task needs. Move task-specific judgment into an on-demand skill or a `CLAUDE.md` in the directory it governs.

## Report

What was deleted, what was enforced with each check's proof, what survived and where it lives, and byte sizes before and after for a multi-file audit. If nothing survived the enforcement step, say so briefly.
