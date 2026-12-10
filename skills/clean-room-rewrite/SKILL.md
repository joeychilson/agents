---
name: clean-room-rewrite
description: >-
  Use when migrating a codebase or subsystem to a different framework or language
  (e.g., React to Svelte, hand-rolled UI to SwiftUI), or when an existing module is
  too tangled for in-place refactoring without carrying over old patterns.
---

# Clean-Room Rewrite

Avoids in-context attention anchoring: never translate old code line-by-line into a new framework or architecture while staring at the old implementation. Separate **what it does** from **how it is built** across isolated contexts.

## Procedure

### 1. Extract a Pure Behavioral Spec (Context A)
Read the existing implementation and write a temporary spec (e.g., `/tmp/clean-room-spec.md`) capturing ONLY external truth:
- User-facing behaviors, interactions, states, and UX flows.
- Public interfaces, data formats, persistence schemas, and edge cases.
- Non-negotiable invariants and performance/platform requirements.

**Strict exclusions from the spec:**
- Zero references to the old framework's idioms, lifecycle hooks, or state patterns (e.g., no `useEffect`, no custom layout wrappers, no internal helper names).
- Zero copy-pasted source code or old file/module topology.

### 2. Build from Scratch in a Fresh Context (Context B)
Spawn a fresh subagent (or start a clean session) that receives **ONLY**:
- The behavioral spec file.
- The target language/framework (**latest stable major version**—verify current idioms/APIs before writing).
- The target output location (a clean directory or branch).

**Hard rules:**
- Context B must **not** read the old implementation files. It designs and builds the target idiomatically from first principles using the target platform's native primitives.
- Keep the build cohesive: do not split a medium codebase across many siloed subagents/phases that each invent micro-files and glue seams. Organize into cohesive subsystem files and prefer stdlib/platform primitives over bespoke mini-engines.

### 3. Verify Behavioral Parity (Context C)
Compare the new implementation against the spec and any existing black-box contracts or live flows:
- Run the new app/binary against the same real scenarios and edge cases.
- Fix only genuine behavioral gaps—never port old internal architecture back in.

### 4. Clean Swap
- Replace the old code completely and delete the temporary spec file.
- Leave zero adapter layers, compatibility shims, or dead files behind.
