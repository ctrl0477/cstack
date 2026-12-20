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
| [`how`](skills/how/SKILL.md) | you want to know how a subsystem works or where new code belongs. |
| [`why`](skills/why/SKILL.md) | you want to know why code is the way it is, from commits and pull requests. |
| [`architect`](skills/architect/SKILL.md) | you want types, signatures and module shape settled before code. |
| [`fix`](skills/fix/SKILL.md) | you report a bug, with or without `/c-stack`. It finds the root cause and proves the fix with a check. On its own, it also opens a pull request when the repository has a remote. |
| [`tdd`](skills/tdd/SKILL.md) | you want a failing regression test written before a bug fix. |
| [`blast-radius`](skills/blast-radius/SKILL.md) | you want to know what a change could break, with the safety claim proven. |
| [`technical-writing`](skills/technical-writing/SKILL.md) | you're writing docs, a spec, a pull request description or a commit message. |
| [`unslop`](skills/unslop/SKILL.md) | you want AI tells cut from a piece of writing. |
| [`correct`](skills/correct/SKILL.md) | agents keep making the same mistake in your repo and you want it made impossible. |

## Workflow

Type `/c-stack` with your task. That one command runs the whole stack:

```
/c-stack a habit tracker web app with SvelteKit and SQLite
/c-stack users get two notifications after a retry
```

The agent then runs six steps in order. For a new project it brainstorms the plan with you, starts building once you agree, and opens one pull request for the whole MVP. For a change or bug fix it runs straight through without stopping. Started on the default branch, it works on a new branch with its own pull request. Started on another branch, it stays there. After the MVP you can also just describe a bug, and `fix` takes it from there.

1. **Understand** the goal, the check that proves it done, and the code and history it touches.
2. **Plan** the data shape, settle open forks with throwaway prototypes, and for a new project split the work into milestones up to an MVP.
3. **Build** the smallest change that passes the check. In a new project, this starts with git, the repository and the scaffold.
4. **Verify** it with the check and `/verify`.
5. **Ship** small verified commits, through `/ship` when the repository has a remote. A new project commits each milestone, loops back to build the next, and ships once, at the MVP.
6. **Report** the outcome with its evidence and any open decisions.

At each step it invokes whichever installed skill fits, so a new skill joins the workflow through its description alone. It hands verifying and shipping to Claude Code's own `/verify` and `/ship`. Every other skill also works on its own when you type it.

## License

cstack is licensed under the GPL-3.0 (`LICENSE`). Its skills are ported from Cursor's [pstack](https://github.com/cursor/plugins/tree/main/pstack), whose MIT notice is kept in `LICENSE-pstack`.
