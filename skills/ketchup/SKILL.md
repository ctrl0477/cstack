---
name: ketchup
description: Catch the user up on what changed in this session since their last message, in plain words and small visuals, and list every call waiting on them with what they need to decide it. Use in the report step after long unattended work, or for "catch me up", "what did I miss".
---

# Ketchup

Catch the user up on what changed since the last message they wrote before asking, and help them understand each change, not only where it stands. Then lay out every call waiting on them so they can make it from your reply alone. Assume they remember their last message and nothing after it.

Write like one person catching up another: plain words, short sentences, no jargon. Say what changed for the user, not how you did it: "the tests pass", not "CI is green". Leave out hashes, paths, commands, build numbers and test counts unless the user needs one to act. Call each pull request, branch or job by a name the user would know.

## Steps

1. **Gather, read-only.** Change no code, start no app or job, post nothing. Collect your own work since that message and messages from anyone else in the session. Check the current state of each pull request, CI run or job this session touched. Check each number you'll show against its source, and say so when you correct one.
2. **Find the action items.** An action item is a call only the user can make: a product choice, an approval, an irreversible step, or access you lack. Include any still waiting, even one raised before their last message. Work you can still do yourself is not one. Never invent a call to fill the reply. For each, collect its link, what it changes for users, the evidence behind your pick, its risk, and your pick. Write "unknown" for a fact you lack.
3. **Open** with one short sentence that names what waits on the user, or says nothing does. If nothing happened and nothing waits, say so and stop.
4. **Show what happened**, pictures first: screenshots and videos the work produced, then any diagram that explains a change. Then one bullet per thing the user asked for: what came of it, and whether it is done, still running, failed, or not checked, written as you'd say it aloud ("search was slow from a missing index"). Name bugs found and fixed on the way. Never mark done what still waits on the user. Then at most three lines that change what the user knows or must do, and one line naming work left that you can do yourself. Keep this part under 100 words, not counting pictures.
5. **List the action items.** Ask the call the user owns (merge, approve, pick) and give your pick, including anything that must happen first or can't be undone. A call about one item is one bullet of about 30 words: the call, your pick, what it changes for users, the evidence, and its risk, even when low ("Low risk: only the colors change"). When items share a call, state the call and pick once, then one bullet per item, riskiest first. For a call between options, give each option's gain and cost. Say what waiting costs only when it's more than a delay. Never cut or merge items to save words.

## Visuals

A visual is a screenshot, a video, or a Mermaid diagram or chart; a Markdown table is not. Draw one when a picture is easier than sentences: how a system works, a chain of pull requests with each one's state, a before and after, options side by side. Never draw a status list or boxes with nothing connecting them, and never give a fact twice. Keep each to at most six boxes of at most eight plain words. Embed screenshots of visible changes inline; if a visible change has none, mark its line "No screenshot yet" and say what changed on screen. Never invent a number or picture a screen you didn't capture.
