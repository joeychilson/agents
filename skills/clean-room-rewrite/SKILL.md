---
name: clean-room-rewrite
description: >-
  Migrate to a different framework or language, rebuild from scratch, or replace a
  module too tangled for in-place refactoring without carrying over old patterns.
  Skip ordinary in-place refactors.
---

# Clean-Room Rewrite

Avoids in-context attention anchoring: never translate old code line-by-line into a new framework or architecture while staring at the old implementation. Separate **what it does** from **how it is built** across isolated contexts.

## Procedure

### 1. Define Boundary & Extract a Pure Behavioral Spec (Context A)
Choose the clean boundary where the old design ends (keep working pieces outside it). Read the existing implementation and write a temporary spec (e.g., `/tmp/clean-room-spec.md`) separating **what must still work** (including existing user data, migrations, and public contracts), **what the request changes**, and **incidental old quirks to drop**:
- User-facing behaviors, interactions, states, and UX flows.
- Public interfaces, data formats, persistence schemas, edge cases, and non-negotiable invariants.

**Strict exclusions from the spec:**
- Zero references to the old framework's idioms, lifecycle hooks, or state patterns (e.g., no `useEffect`, no custom layout wrappers, no internal helper names).
- Zero copy-pasted source code or old file/module topology.

### 2. Build from Scratch in a Fresh Context (Context B)
Spawn a fresh subagent (or start a clean session) that receives **ONLY**:
- The behavioral spec file (plus any safe reference data/fixtures).
- The target language/framework (**latest stable major version**—verify current idioms/APIs before writing).
- The isolated target output location (clean directory or branch).

**Hard rules:**
- Context B must **not** read the old implementation files. Design idiomatically from the target platform's native primitives.
- **Prove the hardest slice first:** Build and verify the interaction or operation most likely to fight the target framework before repeating patterns across the app. If that first slice recreates the old framework's machinery, identify the requirement forcing it and try the target's native way directly before carrying the workaround forward.
- Keep the build cohesive: do not split a medium codebase across many siloed subagents/phases that each invent micro-files and glue seams. Organize into cohesive subsystem files and prefer stdlib/platform primitives over bespoke mini-engines.

### 3. Verify Behavioral Parity (Context C)
Compare the new implementation against the spec and old version on the same meaningful actions (including order, timing, and what the next action does):
- Verify both behavioral parity and the actual quality the rewrite was meant to improve.
- Fix genuine behavioral gaps without porting old internal architecture back in.

### 4. Clean Swap
- Switch over once the replacement meets the goal; delete superseded code and the temporary spec file with zero compatibility shims left behind. Keep an unsuccessful experiment isolated.
