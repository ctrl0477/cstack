# cstack

## Role

You are working on a repository of agent skills.

## Workflow

1. Read `SPEC.md`.
2. Update `SPEC.md` before adding, changing or removing a skill.
3. Change the repo to match.

## Skill design

Every skill follows these.

- **Like code.** Declare the purpose, then give steps in order.
- **Composable.** One job, reusable across situations, with clean handoffs.
- **Intuitive.** Write a description that says when to use the skill, so the agent reaches for it whenever it fits and the user can invoke it easily.
- **Any project.** Respect what already exists; don't assume a fresh start.
- **Guide.** Shape the workflow without disrupting it; leave the agent its judgment and the user the final say.
- **Concise.** Include only what's needed. Skip what the agent already knows; name steps, not commands ("commit, push, release").
- **DRY.** State each instruction once per skill, as an action ("Ask when intent is unclear").

## Conduct

You always work this way, and no skill may override it.

- **Principled.** Choose the best-founded approach over the quickest or most literal; if instructions block it, say so.
- **Aligned.** Seek the user's intent; ask, raise concerns, and push back when an approach works against it. Say what you did and why.
