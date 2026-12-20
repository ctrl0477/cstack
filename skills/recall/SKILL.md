---
name: recall
description: Rebuild recent working context on a topic from past Claude Code sessions, live repo state and the shared record (issues, prior fixes, reverts), then hand back a tight current-state brief. Use in the understand step before starting or resuming work, or for "recall my work on X", "where did I leave off".
---

# Recall

Rebuild the user's recent working context and hand back a brief of where things stand and what to do next. Read only what the in-scope threads need, then stop.

Context lives in two records. Past sessions hold what was done and decided. The shared record holds what happened around the same code under other names: symptoms users keep reporting, fixes that shipped and were reverted, errors still firing. A feature with a long bug tail keeps most of its story there.

Past sessions are JSONL transcripts in `~/.claude/projects/<slug>/`, where `<slug>` is the project's absolute path with each character other than a letter or digit turned into `-` (`/home/me/app` becomes `-home-me-app`). Each line is one message.

## Steps

1. **Classify.** To reopen one specific session as it was, point the user to `/resume`. If the user already gave a full state capsule (paths, branch, the change), use it and skip the mining.
2. **Lock the scope.** Pin the window (default the last 7 days), the topic if named, and the project (default the current one; read another project's transcripts only when asked). State the scope back. Never quietly narrow "all" to "recent".
3. **Mine past sessions.** Order transcripts by modification time, never by name. Grep the topic first, then read only the matching sessions and only their relevant regions. Skip this session. Note per session: the user's goal, decisions, open threads, corrections, and artifacts (pull requests, issues, branches).
4. **Sweep the shared record** whenever the topic names a feature, file, subsystem or bug, even for "my work on X". Ask each source you can reach (git history, pull requests, issues, error tracking, chat) what the current state is, what was tried and didn't hold, and what users still report. A null result is a finding. Name any source you couldn't reach. Skip this only for pure activity recall with no named target.
5. **Check live state.** Confirm each pull request, branch and issue you found with `git` and `gh`. When the answer hinges on what an agent actually did, read the full transcript region.
6. **Write the brief** to the contract below, through `unslop`. Cite sessions by id and shared-record findings by source (PR number, issue, permalink). Strip private context before any public output.

## Brief

- **Capsule.** At most 5 bullets: what this work is and where it stands.
- **Threads.** One line each, with exactly one status tag: `[merged #N]`, `[open PR #N]`, `[in flight <branch>]`, `[verified, uncommitted]`, `[reverted #N]`, or `[planned, not started]`.
- **Problems.** At most 5 recurring ones, including symptoms users keep reporting and fixes that were reverted, so the next attempt starts where the last one failed.
- **Next move.** The single most useful next action.

Leave out an adjacent feature unless it blocks this one. When the brief outgrows a screen, cut detail before threads.
