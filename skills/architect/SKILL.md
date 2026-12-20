---
name: architect
description: Settle types, signatures and module structure before code, and hold that shape while building. Use in the plan step for non-trivial work, or for "architect this", "design this".
---

# Architect

Settle the shape of a change before writing its logic.

## Steps

1. **Trace.** Read every system the change touches. Ask what you would build if the requirement had been there from the start, not how to bolt it on.
2. **Sketch** the core types, function signatures and module boundaries, and trace the dominant access paths through them. When more than one shape fits, sketch each.
3. **Pick** the shape that best meets the rules below, and say why any others lost.
4. **Hold the shape** while code fills in. Redesign instead of patching when workarounds repeat, and carry changes through every type, doc and example.

## Rules

- **One owner.** Give each piece of state one owner and each task one way to do it. Derive values instead of syncing copies.
- **Model the domain.** Put the domain in a data structure, such as a state machine, discriminated union, registry or reducer, instead of conditionals spread across files. Keep plain code when the shape is local and unlikely to grow.
- **Make bad states unrepresentable.** Give primitives that mean different things their own types. Exhaust variants. Derive types from the schema that owns the shape.
- **Guard boundaries only.** Parse and validate data where it crosses a boundary (CLI, config, network, external APIs) into domain types, then trust those types inside. Keep business logic in pure functions with no framework types.
- **Cut reader load.** Inline wrappers with one caller and adapters with one implementation. Prefer returns over mutation and locals over shared state, so a reader quickly finds where a value comes from and what changes it.
- **Separate before serializing.** When concurrent actors might write the same state, give each its own. Add a lock or single writer only when one shared target is a real invariant.
- **Converge on rerun.** Make each state-changing operation read the current state and apply only the difference, so a second run or a crashed run ends in the same place. Write to a temporary path and rename it into place.
- **Migrate, then delete.** When a new internal API replaces an old one, move every caller and delete the old API in the same change. Keep a compatibility layer only for external users.
- **Design for the caller.** Shape the interface from the caller's side: an end user, a library importer or the next maintainer.
