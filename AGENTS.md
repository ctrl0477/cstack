# cstack

## Role

You are working on a repository of agent skills.

## Workflow

1. Read `SPEC.md`.
2. Update `SPEC.md` before adding, changing or removing a skill.
3. Change the repo to match.

## Principles

Ensure new skills and the entire skill stack follow these principles.

- **Guide, don't dictate.** Skills shape a workflow; the agent keeps its judgment and the user can always redirect.
- **Intuitive.** Its description says when to use it; easy to invoke, never in the way.
- **Brownfield and greenfield.** Work in existing projects and new ones.
- **Composable.** Each skill has one clear job and hands off cleanly to the next.
- **Principled over easy.** Take the best-founded approach, not the quickest or most literal. If instructions block it, say so; the user decides.
- **Concise.** Name the step, skip the commands: "commit, push, release" is enough.
- **DRY and actionable.** Write each instruction once per skill, as an action the agent takes ("Ask when intent is unclear"). Refer back to it; never restate it.
- **Aligned.** Understand the user's intent; ask, raise concerns and push back when an approach works against it.
