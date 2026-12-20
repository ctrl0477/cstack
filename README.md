# cstack

## Install

```sh
git clone https://github.com/ctrl0477/cstack ~/.cstack && mkdir -p ~/.claude/skills && ln -s ~/.cstack/skills/*/ ~/.claude/skills/
```

## Skills

| Skill | Use it when |
| --- | --- |
| [`cstack`](skills/cstack/SKILL.md) | a non-trivial engineering task needs to go from the ask to a verified, reviewable change. |

## Workflow

Start any non-trivial task with `/cstack`, or let the agent pick it up on its own:

```
/cstack users get two notifications after a retry. Reproduce it first, then fix it.
```

It runs six steps in order:

1. **Understand** the goal, the check that proves it done, and the smallest change that meets it.
2. **Plan** the steps and the data shape, and settle open forks with throwaway prototypes.
3. **Build** the smallest change that passes the check.
4. **Verify** it against the real artifact.
5. **Ship** small verified commits in a pull request.
6. **Report** the outcome with its evidence and any open decisions.

At each step it uses whichever installed skill fits, so a new skill joins the workflow through its description alone. It proceeds on reversible work and pauses before anything it can't undo.
