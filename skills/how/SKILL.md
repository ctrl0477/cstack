---
name: how
description: Explain how a subsystem works, walk through code before changing it, or answer where code belongs (which module owns this, is this the right layer). Use in the understand step, or for "how does X work". For why code is shaped the way it is, use why.
---

# How

Answer "how does X work?" from the codebase. If the scope is ambiguous, state your reading and explore. The user can redirect.

Trace the entry points, runtime flow, data shapes and module boundaries that answer the question. Write an explanation that gives a senior engineer new to this area a mental model solid enough to start working in it, citing `file:line`. For a placement question, name the module or layer that should own the code and the boundary that decides it.
