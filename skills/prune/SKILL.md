---
name: prune
description: >-
  Use when a codebase or module has accumulated bloat, over-engineering, premature
  abstractions, or defensive clutter and needs a deliberate architectural subtractive
  pass that reduces complexity and net lines of code without changing external behavior.
---

# Subtractive Simplification Pass (`prune`)

Counteracts the additive bias of coding agents. The goal is **structural simplification that deletes code**, not cosmetic cleanup, comment trimming, or adding defensive wrappers.

## Hard Constraints
- **Net LOC must decrease meaningfully.** If a pass ends with more lines—or only deletes dead comments—it failed.
- **Zero new tests, wrappers, or guards.** Do not add regression tests, logging, or defensive validation during a pruning pass.
- **No compatibility shims.** Internal APIs can change freely unless the user explicitly marks an interface as public/stable.

## Procedure

### 1. Lock External Behavior
Identify the existing fast verification command (e.g., `mise run verify`) or run a quick live smoke check of the target behavior so you have a baseline before touching anything.

### 2. Top-Down LOC & Complexity Audit (Challenge the Biggest Costs First)
Never settle for a 1–2% micro-trim of dead helpers. Start from the top:
1. Measure LOC by subsystem/folder and count files (especially micro-files under ~50 LOC). List the **top 3–5 largest subsystems/files**.
2. Challenge the largest consumers first before looking at minor cleanups:
   - **Disproportionate machinery:** Hand-rolled parsers, custom frameworks, or multi-file engines that can be replaced by a simpler stdlib/platform design holding the same invariant.
   - **File & layer fragmentation:** Tiny one-type files, pass-through wrappers, single-implementation interfaces/traits, or glue layers that collapse into cohesive subsystem files.
   - **Convoluted state & control flow:** Multi-layer state machines or duplicated state that collapse into a simpler data model.
   - **Context noise & ghost-hunting:** Restatement `///` docstrings on obvious internal symbols, redundant internal validation, speculative guards, and brittle helper-level unit tests that don't protect hazards or public contracts (flag test cuts clearly if unsure).

Rank the top 2–4 structural cuts by complexity removed. Either land a real structural reduction or explicitly justify why each top subsystem earns its size. If the scope is large, confirm the cut list with the user before editing; for focused targets, execute directly.

### 3. Execute & Verify
- Apply the simplifications, deleting superseded files/types cleanly.
- Re-run the baseline verification or live check to confirm identical external behavior.

### 4. Report the Delta
Report concisely:
- `git diff --shortstat` (exact lines added vs. deleted).
- Which abstractions, layers, or concepts were eliminated.
