# cstack spec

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
