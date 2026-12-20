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
| [`in-your-own-words`](skills/in-your-own-words/SKILL.md) | you want the agent to play back your goal and problem before it starts. |
| [`sharpen`](skills/sharpen/SKILL.md) | a prompt is shallow and you want a deeper version of the task, not a bigger one. |
| [`reframe`](skills/reframe/SKILL.md) | you're new to a domain and want its expert words and a rewritten description. |
| [`how`](skills/how/SKILL.md) | you want to know how a subsystem works or where new code belongs. |
| [`why`](skills/why/SKILL.md) | you want to know why code is the way it is, from commits and pull requests. |
| [`recall`](skills/recall/SKILL.md) | you're resuming work and want a brief of where a topic stands across past sessions. |
| [`architect`](skills/architect/SKILL.md) | you want types, signatures and module shape settled before code. |
| [`tdd`](skills/tdd/SKILL.md) | you want a failing regression test written before a bug fix. |
| [`show-me-your-work`](skills/show-me-your-work/SKILL.md) | you're stepping away and want a decision log you can audit afterward. |
| [`blast-radius`](skills/blast-radius/SKILL.md) | you want to know what a change could break, with the safety claim proven. |
| [`benchmark-checklist`](skills/benchmark-checklist/SKILL.md) | you're about to report or act on a measured speedup, regression or eval result. |
| [`no-comments`](skills/no-comments/SKILL.md) | you want needless comments stripped from a diff and the code they excused fixed. |
| [`technical-writing`](skills/technical-writing/SKILL.md) | you're writing docs, a spec, a pull request description or a commit message. |
| [`no-prose`](skills/no-prose/SKILL.md) | you want agent instructions replaced by checks and cut to what's needed. |
| [`unslop`](skills/unslop/SKILL.md) | you want AI tells cut from a piece of writing. |
| [`ketchup`](skills/ketchup/SKILL.md) | you've been away and want to catch up and see what waits on you. |
| [`reflect`](skills/reflect/SKILL.md) | you want this session's lessons turned into edits to your skills. |
| [`correct`](skills/correct/SKILL.md) | agents keep making the same mistake in your repo and you want it made impossible. |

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

## License

cstack is licensed under the GPL-3.0 (`LICENSE`). Its skills are ported from Cursor's [pstack](https://github.com/cursor/plugins/tree/main/pstack), whose MIT notice is kept in `LICENSE-pstack`.
