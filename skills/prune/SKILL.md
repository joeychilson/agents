---
name: prune
description: >-
  Deliberately simplify a working codebase or module to remove structural bloat,
  duplicated responsibilities, unnecessary layers, or defensive clutter. Skip
  routine edits and framework migrations.
---

# Architectural Simplification Pass (`prune`)

Counteracts the additive bias of coding agents. The goal is **eliminating real complexity, duplicated responsibilities, and unnecessary layers**—never cosmetic edits, and never chasing line counts at the expense of performance, memory, or guarantees.

## Guardrails
- **Eliminate responsibilities, not just lines.** Reject any cut that drops an important guarantee or merely shifts cost elsewhere (e.g., retaining far more memory to save a few lines of conversion). Ignore cosmetic line savings; a **no-change result is valid** if the code is already clean.
- **No defensive bloat or compatibility shims.** Do not add wrappers, logging, or speculative guards during a prune pass. Internal APIs can change freely unless explicitly marked public/stable.

## Procedure

### 1. Lock External Behavior
Identify the existing fast verification command (e.g., `mise run verify`) or run a quick live smoke check of the target behavior before touching anything.

### 2. Top-Down Subsystem & Complexity Audit
Never settle for a 1–2% micro-trim of dead helpers. Start from the top:
1. Measure LOC by subsystem/folder and count files (noting micro-files under ~50 LOC). List the **top 3–5 largest subsystems/files**, and trace a real operation through them to see where decisions repeat or state exists only to stay in sync.
2. Challenge the largest consumers first:
   - **Disproportionate machinery:** Hand-rolled parsers, custom frameworks, or multi-file engines that a simpler stdlib/platform primitive handles while keeping the same guarantee.
   - **File & layer fragmentation:** Tiny one-type files, pass-through wrappers, single-implementation interfaces/traits, or glue layers that collapse into cohesive subsystem files.
   - **Duplicated rules & drifting state:** Multi-layer state machines or mirrored state that collapse into one source of truth.
   - **Context noise & ghost-hunting:** Restatement `///` docstrings on obvious internal symbols, redundant internal validation, and brittle tests tied solely to removed internals (preserve independent coverage of valuable behavior; flag test cuts clearly if unsure).
   - **Verify guarantees before removing guards:** Before deleting a check, identify what still enforces the rule (types, single entry point, or boundary check) and whether data or authority can change in between.

Rank the top 2–4 structural cuts by complexity removed. Either land real structural simplifications or justify why each top subsystem earns its size. If the scope is large, confirm the cut list with the user first; for focused targets, execute directly.

### 3. Execute & Verify
- Apply cuts independently, keeping genuine wins and dropping any cut that regresses behavior or shifts cost.
- Re-run verification and compare behavior before and after (including the next action when sequence/focus matters).

### 4. Report the Delta
Report concisely:
- `git diff --shortstat` plus what responsibilities, layers, or file sprawl were eliminated (and any cuts rejected to protect guarantees or resource usage).
