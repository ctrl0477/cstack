---
name: technical-writing
description: Standard for technical writing (Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax). Use in the ship step when writing or reviewing docs, READMEs, specs, pull request descriptions or commit messages.
---

# Technical writing

Write so a tired engineer understands on the first read. `unslop` owns word choice and AI tells. This skill owns structure and sentences. When a rule makes a sentence worse, fix the sentence another way or leave it alone.

## Steps

1. **Pick the mode (Diátaxis).** One document, one mode. Split and link instead of mixing. Skip this step for pull request descriptions and commit messages.
   - **Tutorial: learning by doing.** Say what the learner will build. Every step produces a visible result, and you say what they should see. Explanation gets one clause and a link.
   - **How-to: steps to a goal.** Solve the reader's problem. Assume competence. Action only. Allow forks. Name the guide by the task.
   - **Reference: facts for lookup.** Only describe. Be dry, complete, and sure. Mirror the structure of the thing described.
   - **Explanation: understanding and why.** One bounded topic. Give design decisions, history, constraints, and alternatives. Opinion is allowed here and nowhere else.
2. **Write to the reader (Google developer style).**
   - Talk to the reader as "you", in the present tense.
   - Write instructions as commands. Put the condition before the instruction and the common case first.
   - Never write "please", "simply", "easy", or "quickly" in a procedure.
   - Don't pre-announce, and don't start consecutive sentences with the same phrase.
   - Link with words that say where the link goes.
   - Make headings carry the point. Use one h1 per page and skip no levels.
   - Number sequences and bullet everything else. Introduce a list with a complete sentence, and keep items parallel.
   - Put code in code font and UI elements in bold. Use serial commas. Drop "etc.".
3. **Load one statement at a time (STE).**
   - Give each instruction its own sentence.
   - Split instructions longer than about 20 words and other sentences longer than about 25. Keep a long sentence that carries one thought.
   - Put the warning or condition before the step it guards.
   - Give each word one meaning, and pick one word per action.
   - Avoid "-ing" words where you can.
4. **Leave no sentence open to two readings (Global English).**
   - Keep "only" and "not" next to the word they change.
   - Break up long noun strings.
   - Make every "it", "they", and "this" point at one obvious thing. Never use "this" or "which" to point at a whole clause.
   - Keep the small words that show structure, such as "that". Repeat the article in a series when it prevents a misread, and say which parts "and" or "or" joins.
   - Use no semicolons, slashes, or "(s)". Make text in parentheses a full grammatical unit.
   - Skip idioms and Latin abbreviations.
5. **Name real things.** Write the real symbol, file, flag, command, or path, not a synonym. Use the words a developer would say out loud, and say what a named pattern means the first time. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.
6. **Run the text through `unslop`.**

## Pull requests and commits

A pull request body is a briefing a reviewer reads in under a minute. Link logs, SHA lists, and metric tables instead of pasting them. Product UI strings are not documentation. Follow the product's copy guidelines for those.
