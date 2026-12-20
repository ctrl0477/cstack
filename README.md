# cstack

## Install

```sh
git clone https://github.com/ctrl0477/cstack ~/.cstack && mkdir -p ~/.claude/skills && ln -s ~/.cstack/skills/*/ ~/.claude/skills/
```

## Skills

| Skill | Use it when |
| --- | --- |
| [`c-stack`](skills/c-stack/SKILL.md) | you want the whole workflow run on a task, from the ask to a verified, shipped change. Only runs when you type it. |

## Workflow

Type `/c-stack` with your task. That one command runs the whole stack:

```
/c-stack users get two notifications after a retry. Reproduce it first, then fix it.
```

The agent then runs six steps in order without stopping between them:

1. **Understand** the goal, the check that proves it done, and the smallest change that meets it.
2. **Plan** the steps and the data shape, and settle open forks with throwaway prototypes.
3. **Build** the smallest change that passes the check.
4. **Verify** it with the check and `/verify`.
5. **Ship** small verified commits through `/ship`.
6. **Report** the outcome with its evidence and any open decisions.

At each step it invokes whichever installed skill fits, so a new skill joins the workflow through its description alone. It hands verifying and shipping to Claude Code's own `/verify` and `/ship`. Every other skill also works on its own when you type it.
