# cstack spec

cstack is a streamlined hard fork of Cursor's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (read at v0.15.51), redesigned for Claude Code. Every skill follows `AGENTS.md`.

## Decisions

- **One workflow.** The `cstack` skill below replaces pstack's `poteto-mode` router and its playbooks. Each other skill's description names the workflow step it serves.
- **Claude only.** Parallel and adversarial skills run Claude subagents with distinct briefs instead of a Fable / Opus / Gemini panel. No per-role model config.
- **Native names.** Skills use Claude Code tools and paths (`Agent`, `TodoWrite`, `~/.claude/`, `.claude/skills/`), so pstack's Claude Code adapter goes.
- **Lean on built-ins.** Where Claude Code ships the job (`/code-review`, `/simplify`, plan mode, skill-creator), cstack drops its copy.
- **Install by symlink** as in `README.md`, not as a plugin.

## Skills

### cstack

The core workflow. It takes a non-trivial engineering task from the user's ask to a verified, reviewable result, and hands each step to whichever other skill fits it.

- **Source.** pstack's `poteto-mode`, its playbooks, and the stage order of its guide (understand, design, build, verify, ship).
- **Invocation.** The user types `/cstack`, or the agent reaches for it from the description.
- **Steps.** Understand, plan, build, verify, ship, report. Task types (investigation, bug fix, refactor, feature, prototype, unattended run) are branches inside those steps, not separate playbooks.
- **Handoffs.** The skill names steps, not other skills. Claude Code already shows the agent every installed skill's description, so each new skill's description names the step it serves (for example "use when verifying a change"), and the workflow picks it up without an edit.
- **Autonomy.** Proceeds on reversible work and pauses before irreversible steps. It never overrides the Conduct rules in `AGENTS.md`.

Dropped from pstack:

- The 22 playbooks, folded into the six steps.
- The inline index of 24 principles. A principle the steps need is stated once as an action, and the rest are left to the map of pstack's principle skills.
- Model and effort routing per role, `worker.md`, and the `poteto-agent` wrapper. Claude Code picks subagent models itself.
- Cursor-only tools (`/loop`, bugbot, `cursor-team-kit` skills).

Open questions (guesses until confirmed):

- The name `cstack` for the entry skill.
- Folding the playbooks into one sequence instead of porting a short list of them.
- Letting the agent invoke the skill on its own, where pstack's `poteto-mode` runs only when the user types it.

## pstack map

Each pstack piece, with its purpose and what cstack does with it. Verdicts: **keep** (port with light edits), **rework** (same job, redesigned for Claude Code or merged), **drop**. Step is the `cstack` step a kept skill serves; – means the user invokes it outside the workflow. _(guess)_ marks a call made without your input.

### Skills

| pstack | Verdict | Step | Purpose | Note |
| --- | --- | --- | --- | --- |
| `poteto-mode` | rework | | Router: picks a playbook, applies principles, routes to skills. | Becomes `cstack`. |
| `poteto-help` | drop | | Helps pick a skill, playbook or principle. | Few skills and clear descriptions make it unneeded. |
| `setup-pstack` | drop | | Writes a per-role model config. | Claude only. |
| `automate-me` | drop | | Drafts a personal `-mode` router skill from transcripts. | _(guess)_ |
| `figure-it-out` | drop | | Designs a playbook when none fits. | `cstack` has no playbooks to fall outside. _(guess)_ |
| `in-your-own-words` | keep | – | Plays back the user's goal and problem before work starts. | |
| `sharpen` | keep | – | Rewrites a prompt to be deeper, not bigger. | |
| `reframe` | keep | – | Gives the expert words for what the user is building and rewrites their description. | _(guess)_ |
| `how` | keep | understand | Explains how a subsystem works and where code belongs. | |
| `why` | keep | understand | Explains why code is the way it is, from commits and PRs. | |
| `teach` | drop | | Weaves `how` and `why` into one explanation. | A composition the user can ask for. _(guess)_ |
| `recall` | rework | understand | Rebuilds recent context from chat history and the record. | Reads Claude Code transcripts; absorbs session pickup. |
| `architect` | keep | plan | Settles types, signatures and module shape before code. | |
| `arena` | rework | build | Runs N attempts at one task, then grafts the best parts into one. | Claude subagents in worktrees. |
| `swarm` | rework | build | Fans out N workers over slices and returns one report. | Claude subagents. |
| `tdd` | keep | build | Writes the failing test first when a cheap local test exists. | |
| `show-me-your-work` | keep | build | Keeps a decision log for unattended work. | |
| `blast-radius` | keep | verify | Finds what a change could break and proves the safety claim by running code. | |
| `interrogate` | rework | verify | Adversaries try to break a change; only findings a run proves survive. | Claude subagents with distinct lenses; complements `/code-review`. |
| `benchmark-checklist` | keep | verify | Vets a measured number before it is reported or acted on. | |
| `create-verification-skill` | rework | verify | Generates a project skill that drives the app like a user. | Writes to `.claude/skills/`. |
| `maintain-verification-skill` | rework | verify | Brings that skill back in line with the app. | Same. |
| `create-formal-verification-skill` | drop | | Generates a skill that formally verifies one property. | Niche. _(guess)_ |
| `maintain-formal-verification-skill` | drop | | Keeps formal verification in line with the code. | Niche. _(guess)_ |
| `statechart` | drop | | Checks a TLA+ or Lean proof and draws it as Mermaid. | Niche. _(guess)_ |
| `no-comments` | rework | ship | Strips comments before review. | Folds in the Comment Sicko agent. |
| `technical-writing` | keep | ship | Standard for docs, PR descriptions and commit messages. | |
| `unslop` | keep | report | Cuts AI tells from writing. | |
| `ketchup` | keep | – | Catches the user up on this chat and lists what waits on them. | |
| `ketchup-video` | drop | | `ketchup` as a subtitled slide video. | |
| `bro` | drop | | Restates the last message in plain words. | `unslop` covers it. _(guess)_ |
| `reflect` | rework | – | Turns a finished task's lessons into skill edits. | Targets `.claude/skills/`. |
| `correct` | keep | – | Makes repeated agent mistakes impossible, enforcement before docs. | |
| `no-prose` | keep | – | Replaces agent-facing prose with code, types, lints and tests; prunes the rest. | Could merge with `correct`. _(guess)_ |
| `typescript-best-practices` | drop | | TypeScript syntax rules. | Language-specific. _(guess)_ |
| `make-bot-ui` | drop | | Builds a page that wakes a Grok Bot over a webhook. | Cursor-specific. |

### Principles

pstack ships 24 `principle-*` skills, one rule each, indexed by `poteto-mode`. The pstack README lists every rule.

| pstack | Verdict | Purpose | Note |
| --- | --- | --- | --- |
| The other 23 | rework | One engineering rule each (deletion bias, root causes, prove it works, and so on). | Each rule is stated once, as an action, in the skill that applies it; no standalone principle skills. _(guess)_ |
| `never-block-on-the-human` | drop | Proceed on reversible work without asking. | `cstack`'s Autonomy section and the Aligned conduct rule cover it. |

### Playbooks

pstack ships 22 playbooks inside `poteto-mode`.

| pstack | Verdict | Purpose | Note |
| --- | --- | --- | --- |
| investigation | rework | Answers a read-only question. | `cstack` understand step. |
| bug fix | rework | Reproduces, root-causes and fixes a defect. | `cstack` build step. |
| runtime forensics | rework | Diagnoses a live symptom from instrumentation. | `cstack` bug branch. _(guess)_ |
| feature | rework | Builds behavior from a named data shape. | `cstack` build step. |
| refactoring | rework | Behavior-preserving restructure. | `cstack` build step. |
| prototype | rework | Settles a design fork cheaply by building it. | `cstack` plan step. |
| autonomous run | rework | Drives a long task to done without stopping. | `cstack` Autonomy section. |
| multi-phase plan | rework | Plans work across phases or stacked PRs. | `cstack` plan step. _(guess)_ |
| opening a PR | rework | Opens a PR from small commits with a briefing body. | `cstack` ship step. |
| perf issue | rework | Improves a measured slowness against a baseline. | New `perf` skill (build step). _(guess)_ |
| hillclimb | rework | Loops hypotheses to move one metric, one commit per win. | Into `perf`. _(guess)_ |
| trace forensics | rework | Diagnoses a captured profile or trace. | Into `perf`. _(guess)_ |
| babysit | rework | Drives a PR to merge-ready: conflicts, reviews, CI. | New `babysit` skill (ship step). |
| shipping | rework | Verifies a green stack and lands it bottom-up. | Into `babysit`. _(guess)_ |
| session pickup | rework | Resumes a prior agent's work. | Into `recall`. |
| pause safely | rework | Suspends work so it can resume. | New `handoff` skill (report step). _(guess)_ |
| visual parity | drop | Pixel-exact UI match. | Needs Cursor's `control-ui`. |
| authoring a skill | drop | Writes a SKILL.md. | `AGENTS.md` and skill-creator. |
| eval | drop | Blinded test of a skill or prompt change. | Skill-creator evals. _(guess)_ |
| autopilot-full | drop | Runs independent PRs to merged, one owner each. | _(guess)_ |
| autopilot-stack | drop | Builds and verifies PRs for the user to land. | _(guess)_ |
| worktree cleanup | drop | Prunes merged worktrees and simulators. | |

### Other

| pstack | Verdict | Purpose | Note |
| --- | --- | --- | --- |
| `poteto-agent` agent | drop | Delegate that reads `poteto-mode` first. | See the `cstack` entry. |
| `comment-sicko` agent | rework | Read-only comment reviewer. | Into `no-comments`. |
| Claude Code adapter (`docs/harness/`) | drop | Maps Cursor names to Claude Code. | Native names. |
| Guide (`docs/guide/`) | drop | Walkthrough of a first task. | `README.md` covers it. |
| benny automation | drop | Slack triage and bug-fix automations. | Cursor automations only. |
| Plugin manifest and harness generator | drop | Packages pstack for Cursor and Claude Code. | Symlink install. |
| `cursor-team-kit` references (`deslop`, `control-cli`, `control-ui`) | drop | External skills pstack calls. | `/simplify` replaces `deslop`. |

### Open questions

1. Principles: fold into skills, or keep one `principles` skill?
2. Scope: keep the language-specific and formal-verification skills?
3. New skills from playbooks (`perf`, `babysit`, `handoff`): port these, or fold them into `cstack` too?
