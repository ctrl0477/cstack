---
name: technical-writing
description: Standard for technical writing (Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax). Use when writing or reviewing docs, READMEs or specs, and in the ship step for pull request descriptions and commit messages.
---

# Technical writing

Write so a tired engineer understands on the first read. This skill covers structure and sentences. `unslop` covers word choice and AI tells, so run the text through it too. When a rule makes a sentence worse, fix the sentence another way or leave it alone.

## Pick the mode (Diátaxis)

One document, one mode. Split and link instead of mixing.

- **Tutorial: learning by doing.** Say what the learner will build. Every step produces a visible result, and you say what they should see.
- **How-to: steps to a goal.** Solve the reader's problem. Assume competence. Action only. Name the guide by the task.
- **Reference: facts for lookup.** Only describe. Be dry, complete, and sure. Mirror the structure of the thing described.
- **Explanation: understanding and why.** One bounded topic: decisions, history, constraints, alternatives. Opinion belongs here and nowhere else.

## Write to the reader (Google developer style)

- Talk to the reader as "you", in the present tense.
- Write instructions as commands, with the condition first and the common case first.
- No "please", and never "simply", "easy", or "quickly" in a procedure.
- Don't pre-announce. Link with words that say where the link goes.
- Headings carry the point. One h1 per page, no skipped levels.
- Number sequences and bullet everything else. Introduce a list with a sentence, and keep items parallel.
- Code in code font, UI elements in bold, serial commas.

## Load one statement at a time (STE)

- One instruction per sentence. Split instructions past about 20 words and other sentences past about 25, but keep a long sentence that carries one thought.
- Put the warning or condition before the step it guards.
- Give each word one meaning, and pick one word per action.

## Leave no sentence open to two readings (Global English)

- Keep "only" and "not" next to the word they change, and break up long noun strings.
- Make every "it", "they", and "this" point at one obvious thing.
- Keep small structural words such as "that", and say which parts "and" or "or" joins.
- No semicolons, slashes, "(s)", or Latin abbreviations.

## Name real things

Write the real symbol, file, flag, command, or path, not a synonym. Use the words a developer would say out loud, and define a named pattern the first time. Make every count or tree claim true at the commit that lands it.

## Pull requests and commits

Every section but Diátaxis applies. A pull request body is a briefing a reviewer reads in under a minute: link logs, SHA lists, and metric tables instead of pasting them.
