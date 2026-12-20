---
name: blast-radius
description: Find what a change could break beyond its diff, and prove the one fact it's safe because of by running real code. Use in the verify step for a risky or untrusted change, or for "blast radius of X", "what could this break".
---

# Blast radius

Find what a change breaks somewhere else, before it ships. Listing callers is not the job; grep does that. The job is the breakage grep won't show.

A writeup that sounds right reads as convincing whether or not it's true, so don't hand back a writeup alone. Find the one or two facts the change's safety depends on and prove them by running code.

## How sure you are

Take each fact as far down this list as is cheap, and say where it stopped.

1. You said so. Worthless on its own.
2. You pointed at the line: a real `file:line`, or the library's own source.
3. You walked the failure step by step and showed it can't be reached.
4. You ran a script or test that calls the real code and fails loudly if you're wrong.
5. You reproduced it in the running app.

## Steps

1. **Read the change**: the diff, the symbols it adds, changes and deletes, and what it now does differently, including what the diff doesn't spell out.
2. **Find the one fact it's safe because of**, such as "this call only drops already-dead cache entries". If that fact holds, most risky cases clear at once. Spend your time here, not on a long list of maybes.
3. **Look where grep stops.** Read the source of the libraries you call, at the pinned version and with any local patch. Work out when things run: microtasks, teardown, render order. Follow what a symbol search misses: JSON an API returns, a database column, a wire format, another language reading the same bytes, a feature flag, code three hops downstream.
4. **Rate each risk** by real chance and real cost. Keep the confirmed ones, and list the cleared ones separately. Cite a real `file:line`; a search that finds nothing is still an answer. Never invent a caller or an API.
5. **Prove the one fact.** Write a script or test that runs the real code, run it, and paste what happened.

## Report

Write it through `unslop`, and strip anything private before it goes anywhere public.

- **What it does**, including the part that isn't obvious.
- **The one fact it's safe because of**, the level you got it to, and the proof, or "unproven".
- **Risks**: how each breaks, its `file:line`, how likely and how bad, and how to check.
- **Cleared**: what you checked and why it's fine.
- **Before you merge**: the cheapest test or repro that catches the real bug, including your script.
