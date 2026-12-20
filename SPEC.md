# cstack spec

cstack is a streamlined hard fork of Cursor's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (read at v0.15.51), redesigned for Claude Code. Every skill follows `AGENTS.md`.

## Decisions

- **One user's workflow.** cstack serves one dev flow, and a skill that doesn't help it goes. New project: describe it and its toolkits, brainstorm a plan with the agent, build to an MVP, then report bugs one at a time for fixes. Existing project: describe a change and let the agent make it without discussion (decided).
- **One workflow.** The `c-stack` skill below replaces pstack's `poteto-mode` router and its playbooks. Each other skill's description names the workflow step it serves.
- **One entry point.** Typing `/c-stack` runs the whole stack, and the agent invokes every other skill itself from there. `c-stack` is the only user-only skill. Every other skill stays invocable by the agent, so `c-stack` can call it, and by the user, so it works by hand.
- **No subagents.** Skills run in the main session. cstack ships no named agents, spawns no subagents and sets no per-role models. Built-ins it hands off to may use their own, such as `/ship`'s review. _(guess)_
- **Plugin and symlink installs.** The repository is both a Claude Code plugin and its own marketplace (`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` at the root). The manifest sets no `version`, so each push to `main` reaches plugin users. Claude Code prefixes plugin skills with the plugin name (`/cstack:c-stack`), so the README also keeps the symlink install into `~/.claude/skills/`, which keeps bare names (`/c-stack`).
- **No surprises.** cstack complements the user's workflow and adds no behavior they didn't ask for (decided). A skill the agent reaches for on its own stays inside the user's ask: it may read, edit, test and commit as that ask needs, but it branches, pushes, opens a pull request or runs a repository-wide audit only in a `/c-stack` run or when the user asks. Git steps never move the user off a branch they're working on.
- **No hooks.** Hooks run in every session whether or not the user started `c-stack`, so cstack ships none. Its behavior comes only from skills the user or `c-stack` invokes.
- **Native names.** Skills use Claude Code tools, commands and paths (`/ship`, `CLAUDE.md`, `.claude/skills/`), so pstack's Claude Code adapter goes.
- **Pull requests.** In a `/c-stack` run, a new project ships as one pull request at its MVP. After that, each feature, change or bug fix gets its own pull request. A run on the default branch starts a new branch from its latest commit. A run already on another branch stays there (decided).
- **pstack notice.** `LICENSE-pstack` at the root keeps pstack's MIT notice for every skill ported from it, and the README's License section points to it. Skills keep no per-file copy. _(guess)_
- **Defer to built-ins.** cstack is for Claude Code only. Where Claude Code ships the job, cstack drops its copy and never reuses the built-in's name: `/code-review`, `/security-review`, `/simplify`, `/batch`, `/run`, `/verify`, `/ship`, `/steward`, `/goal`, `/loop`, `/plan`, `/recap`, `/resume`.

## Skills

### c-stack

The core workflow, renamed from pstack's `poteto-mode`. It takes a non-trivial engineering task from the user's ask to a verified, reviewable result, and hands each step to whichever other skill fits it.

- **Source.** pstack's `poteto-mode`, its playbooks, and the stage order of its guide (understand, design, build, verify, ship).
- **Invocation.** Only the user starts it, by typing `/c-stack` (`disable-model-invocation: true`, decided). From there it runs every step to the report without waiting, except that a new project stops once for the user to agree its plan (decided).
- **Steps.** Understand, plan, build, verify, ship, report (decided). Task types (new project, bug fix, refactor, feature, prototype) are branches inside those steps, not separate playbooks.
- **Handoffs.** The skill names steps, not other cstack skills. Claude Code already shows the agent every installed skill's description, so each new skill's description names the step it serves (for example "use when verifying a change"), and the workflow picks it up without an edit.
- **Built-ins.** Verify ends with `/verify` and ship hands off to `/ship`. Where the agent can't invoke one (Claude Code may keep some bundled skills user-only), it does that step itself, so the run never stalls. Claude Code already tracks steps as tasks and confirms irreversible actions, so the skill says neither.
- **New and existing projects.** A new project brainstorms what it is, its toolkits, whether it gets a GitHub repository, and a milestone plan up to an MVP with the user. It inits git, creates the agreed repository, scaffolds with test and run commands first, then loops build and verify once per milestone, committing each, and ships once at the MVP. A change to an existing project runs straight through without discussion on a branch of its own (decided).
- **Bugs.** A bug branch keeps only the outcome: prove it with a failing check, fix the root cause everywhere. The `fix` skill owns the procedure, so a bug reported in plain words after the MVP gets it without `/c-stack`.
- **Shipping.** Commits always. Invokes `/ship` only where the repository has a remote, so a local project isn't pushed or given a pull request _(guess)_. `/ship` starts a watch that keeps pushing to its branch and limits git, gh and web tools, so a new project runs it once at the MVP, never between milestones.
- **Report.** Names the skills the run used, so a skipped skill shows.
- **No subagents.** The skill does all work in the session. It never spawns or delegates to subagents.

Dropped from pstack:

- The 22 playbooks, folded into the six steps.
- The inline index of 24 principles. A principle the steps need is stated once as an action, and the rest are left to the pstack map below.
- Subagent delegation, model and effort routing per role, `worker.md`, and the `poteto-agent` wrapper.
- Cursor-only tools (bugbot, `cursor-team-kit` skills).

### fix

Takes a reported bug to a verified fix on its own pull request: branch, reproduce, root cause, failing check, fix every instance, verify, ship. Model-invocable, so it runs when the user reports a bug in plain words, with or without `/c-stack`. It branches and ships only in a `/c-stack` run, which includes bug reports later in the same session, or when the user asks. Otherwise it stops at a commit and offers to ship. It writes the failing check through `tdd`. Source: pstack's bug fix and runtime forensics playbooks and `fix-root-causes`. The name avoids the built-ins `/bug` and `/debug` (decided: Andrew asked for the reviewer's call).

### Ported skills

Every **keep** and **rework** row in the skills map below is a skill under `skills/<name>/`, ported with these changes:

- **Invocation.** No `disable-model-invocation`, so `c-stack` and the user can both invoke it. The description says when to use it and names the step it serves.
- **Native.** Claude Code paths and tools (`CLAUDE.md`, `.claude/skills/`), "user" for pstack's "operator", and no Cursor names.
- **In session.** Work pstack hands to a subagent, an arena or another vendor's model happens in the session, or goes when it can't.
- **Self-contained.** A reference to a dropped skill, playbook or principle is replaced by the rule it stood for, stated once, or removed. A skill may still hand a job to a kept skill by name (`unslop` for wording).
- **Trimmed.** Lines the agent already follows unprompted go.
- **Guide, don't dictate.** Each skill opens with its purpose. Use numbered steps only where order matters to the job. A standard or a short skill stays as guidance the agent applies with judgment. A rule two skills share lives in the one that owns it, and the other hands off by name (decided).

## pstack map

Each pstack piece, with its purpose and what cstack does with it. Verdicts: **keep** (port with light edits), **rework** (same job, redesigned for Claude Code or merged), **drop**. Step is the `c-stack` step a kept skill serves. `c-stack` can drive every kept skill, and the user can also invoke each one directly. _(guess)_ marks a call made without your input.

### Skills

| pstack | Verdict | Step | Purpose | Note |
| --- | --- | --- | --- | --- |
| `poteto-mode` | rework | | Router: picks a playbook, applies principles, routes to skills. | Renamed `c-stack`. |
| `poteto-help` | drop | | Helps pick a skill, playbook or principle. | Few skills and clear descriptions make it unneeded. |
| `setup-pstack` | drop | | Writes a per-role model config. | Claude only. |
| `automate-me` | drop | | Drafts a personal `-mode` router skill from transcripts. | _(guess)_ |
| `figure-it-out` | drop | | Designs a playbook when none fits. | `c-stack` has no playbooks to fall outside. _(guess)_ |
| `in-your-own-words` | drop | | Plays back the user's goal and problem before work starts. | Doesn't serve the workflow: `c-stack` already restates the goal in understand. |
| `sharpen` | drop | | Rewrites a prompt to be deeper, not bigger. | Doesn't serve the workflow: the user describes the task, and brainstorming deepens it. |
| `reframe` | drop | | Gives the expert words for what the user is building and rewrites their description. | Doesn't serve the workflow: a vocabulary lesson, not a step toward building. |
| `how` | rework | understand | Explains how a subsystem works and where code belongs. | Explores in the session instead of one read-only subagent. |
| `why` | keep | understand | Explains why code is the way it is, from commits and PRs. | |
| `teach` | drop | | Weaves `how` and `why` into one explanation. | A composition the user can ask for. _(guess)_ |
| `recall` | drop | | Rebuilds recent context from chat history and the record. | Doesn't serve the workflow: one user, whose state is in git and the session. `/resume` reopens a session. |
| `architect` | keep | plan | Settles types, signatures and module shape before code. | Holds the design principles (see Principles). The arena handoff goes. Sketches alternatives only when more than one shape fits. |
| `arena` | drop | | Runs N attempts at one task, then grafts the best parts into one. | Needs subagents. |
| `swarm` | drop | | Fans out N workers over slices and returns one report. | `/batch`. |
| `tdd` | keep | build | Writes the failing test first when a cheap local test exists. | Holds test-behavior-not-implementation. |
| `show-me-your-work` | drop | | Keeps a decision log for unattended work. | Doesn't serve the workflow: the user reviews pull requests, not decision logs. |
| `blast-radius` | keep | verify | Finds what a change could break and proves the safety claim by running code. | The arena step goes. Proof scripts stay out of the repository unless the user wants them kept. |
| `interrogate` | drop | | Adversaries try to break a change; only findings a run proves survive. | `/code-review` and `/security-review`. |
| `benchmark-checklist` | drop | | Vets a measured number before it is reported or acted on. | Doesn't serve the workflow: no measured-performance work in it. |
| `create-verification-skill` | drop | | Generates a project skill that drives the app like a user. | `/run-skill-generator`, `/run` and `/verify`. |
| `maintain-verification-skill` | drop | | Brings that skill back in line with the app. | Same. |
| `create-formal-verification-skill` | drop | | Generates a skill that formally verifies one property. | Niche. |
| `maintain-formal-verification-skill` | drop | | Keeps formal verification in line with the code. | Niche. |
| `statechart` | drop | | Checks a TLA+ or Lean proof and draws it as Mermaid. | Niche. |
| `no-comments` | drop | | Strips comments before review. | Doesn't serve the workflow: a cleanup pass on every change that the user didn't ask for. `/simplify` covers cleanup. |
| `technical-writing` | keep | ship | Standard for docs, PR descriptions and commit messages. | Keeps only structure and sentence rules `unslop` doesn't own, and hands wording to it. |
| `unslop` | keep | ship, report | Cuts AI tells from writing. | Owns the wording rules. Renumbered without gaps, since no cstack skill cites them by number. _(guess)_ |
| `ketchup` | drop | | Catches the user up on this chat and lists what waits on them. | Doesn't serve the workflow: the user merges as work lands, and `c-stack`'s report lists open decisions. |
| `ketchup-video` | drop | | `ketchup` as a subtitled slide video. | |
| `bro` | drop | | Restates the last message in plain words. | `unslop` covers it. _(guess)_ |
| `reflect` | drop | | Turns a finished task's lessons into skill edits. | Doesn't serve the workflow: it maintains skills, not the project. `correct` handles repeat mistakes. |
| `correct` | keep | | Makes repeated agent mistakes impossible, enforcement before docs. | Holds encode-lessons-in-structure. The rule table lives in `CLAUDE.md`. _(guess)_ Runs only when the user names a repeat, so a bug report doesn't start a repo audit. A named repeat gets that one class fixed. The repository-wide sweep runs only when the user asks to correct the repo. No exception ceremony: one user. |
| `no-prose` | drop | | Replaces agent-facing prose with code, types, lints and tests; prunes the rest. | Doesn't serve the workflow: it audits agent instructions, not the project. |
| `typescript-best-practices` | drop | | TypeScript syntax rules. | Language-specific. |
| `make-bot-ui` | drop | | Builds a page that wakes a Grok Bot over a webhook. | Cursor-specific. |

### Principles

pstack ships 24 `principle-*` skills, one rule each, indexed by `poteto-mode`. cstack has no principle skills: each kept rule is stated once, as an action, in the skill named in the Note.

| pstack | Verdict | Purpose | Note |
| --- | --- | --- | --- |
| `subtract-before-you-add`, `laziness-protocol` | rework | Delete first; make the smallest change. | `c-stack` build. |
| `prove-it-works` | rework | Check the real artifact, not a proxy. | `c-stack` verify. |
| `attack-the-premise` | rework | Test the shared premise after two failed fixes. | `c-stack` verify. |
| `fix-root-causes` | rework | Fix where the system first went wrong, and every instance of the fault. | `fix`. |
| `exhaust-the-design-space` | rework | Prototype competing options before committing. | `c-stack` plan. |
| `sequence-verifiable-units` | rework | Small units, each checked before the next. | `c-stack` ship. |
| `build-the-lever` | rework | Script non-trivial edits and checks instead of doing them by hand. | `c-stack` build. |
| `outcome-oriented-execution` | rework | Converge on the end state without throwaway compatibility code. | `c-stack` build, refactor branch. |
| `foundational-thinking`, `model-the-domain`, `type-system-discipline`, `boundary-discipline`, `minimize-reader-load`, `separate-before-serializing-shared-state`, `make-operations-idempotent`, `redesign-from-first-principles`, `migrate-callers-then-delete-legacy-apis`, `experience-first` | rework | Design rules for data shape, types, boundaries, state and APIs. | `architect`. |
| `test-behavior-not-implementation` | rework | Tests assert what users of the code observe. | `tdd`. |
| `explain-the-number` | drop | Find the limiter before trusting a number. | Went with `benchmark-checklist`. |
| `encode-lessons-in-structure` | rework | Enforce a repeated lesson in code, not text. | `correct`. |
| `guard-the-context-window` | drop | Routes bulk work to subagents. | No subagents. |
| `never-block-on-the-human` | drop | Proceed on reversible work without asking. | `c-stack`'s rule to proceed on reversible work and the Aligned conduct rule cover it. |

### Playbooks

pstack ships 22 playbooks inside `poteto-mode`.

| pstack | Verdict | Purpose | Note |
| --- | --- | --- | --- |
| investigation | drop | Answers a read-only question. | Not in the workflow. `how` and `why` answer questions by hand. |
| bug fix | rework | Reproduces, root-causes and fixes a defect. | `fix`. |
| runtime forensics | rework | Diagnoses a live symptom from instrumentation. | `fix`. _(guess)_ |
| feature | rework | Builds behavior from a named data shape. | `c-stack` build step. |
| refactoring | rework | Behavior-preserving restructure. | `c-stack` build step. |
| prototype | rework | Settles a design fork cheaply by building it. | `c-stack` plan step. |
| autonomous run | drop | Drives a long task to done without stopping. | `/goal` and `/loop`. |
| multi-phase plan | drop | Plans work across phases or stacked PRs. | `/plan`. |
| opening a PR | drop | Opens a PR from small commits with a briefing body. | `/ship`. |
| perf issue | drop | Improves a measured slowness against a baseline. | Not in the workflow. |
| hillclimb | drop | Loops hypotheses to move one metric, one commit per win. | Not in the workflow. |
| trace forensics | drop | Diagnoses a captured profile or trace. | Not in the workflow. |
| babysit | drop | Drives a PR to merge-ready: conflicts, reviews, CI. | `/steward`. |
| shipping | drop | Verifies a green stack and lands it bottom-up. | `/ship`. |
| session pickup | drop | Resumes a prior agent's work. | `/resume`. |
| pause safely | drop | Suspends work so it can resume. | Each run ends in commits, so nothing needs pausing. |
| visual parity | drop | Pixel-exact UI match. | Needs Cursor's `control-ui`. |
| authoring a skill | drop | Writes a SKILL.md. | `AGENTS.md`. |
| eval | drop | Blinded test of a skill or prompt change. | _(guess)_ |
| autopilot-full | drop | Runs independent PRs to merged, one owner each. | _(guess)_ |
| autopilot-stack | drop | Builds and verifies PRs for the user to land. | _(guess)_ |
| worktree cleanup | drop | Prunes merged worktrees and simulators. | |

### Other

| pstack | Verdict | Purpose | Note |
| --- | --- | --- | --- |
| `poteto-agent` agent | drop | Delegate that reads `poteto-mode` first. | No subagents. |
| `comment-sicko` agent | drop | Read-only comment reviewer. | No subagents. |
| Claude Code adapter (`docs/harness/`) | drop | Maps Cursor names to Claude Code. | Native names. |
| Guide (`docs/guide/`) | drop | Walkthrough of a first task. | `README.md` covers it. |
| benny automation | drop | Slack triage and bug-fix automations. | Cursor automations only. |
| Plugin manifest and harness generator | rework | Packages pstack for Cursor and Claude Code. | One Claude Code manifest and marketplace at the repository root, with no generated tree. See Decisions. |
| `cursor-team-kit` references (`deslop`, `control-cli`, `control-ui`) | drop | External skills pstack calls. | `/simplify` replaces `deslop`. |
