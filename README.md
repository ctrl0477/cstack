# cstack

## Install

As a Claude Code plugin, which updates through `/plugin`:

```
/plugin marketplace add ctrl0477/cstack
/plugin install cstack@cstack
```

Claude Code prefixes plugin skills, so the workflow is `/cstack:c-stack`.

Or symlink the skills, which keeps bare names such as `/c-stack`, and update with `git pull`:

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
/c-stack a habit tracker web app with SvelteKit and SQLite
/c-stack users get two notifications after a retry
```

The agent then runs six steps in order. For a new project it brainstorms the plan with you and starts building once you agree. For a change or bug fix it runs straight through without stopping.

1. **Understand** the goal, the check that proves it done, and the smallest change that meets it.
2. **Plan** the data shape, settle open forks with throwaway prototypes, and for a new project split the work into milestones up to an MVP.
3. **Build** the smallest change that passes the check.
4. **Verify** it with the check and `/verify`.
5. **Ship** small verified commits, through `/ship` when the repository has a remote, then loop back for the next milestone.
6. **Report** the outcome with its evidence and any open decisions.

At each step it invokes whichever installed skill fits, so a new skill joins the workflow through its description alone. It hands verifying and shipping to Claude Code's own `/verify` and `/ship`. Every other skill also works on its own when you type it.
