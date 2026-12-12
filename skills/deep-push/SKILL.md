---
name: deep-push
description: >-
  Run an ambitious technical push against an objective metric—performance, memory,
  binary size, algorithms, or hard technical feasibility spikes. Skip routine
  optimization, ordinary refactors, and subjective UI/UX work.
---

# Deep Push (Ambitious Objective Optimization)

Harnesses iterative search and competition against an **uncheatable external judge** instead of settling for a first-draft solution.

## Guardrail
Only use this skill when success can be measured objectively (speed, throughput, latency, memory, binary/bundle size, solver/correctness score, or technical feasibility). **Never** run autonomous deep pushes on subjective UI/UX design.

## Setup
1. **External Judge & Workload:** Identify what limits real use (not just a synthetic microbenchmark), define the exact measurement command, and capture baseline numbers. For feasibility spikes, target the assumption most likely to sink the idea first.
2. **Frozen Correctness Contract:** Identify independent checks/invariants that prove correctness. **Hard rule:** Never weaken, skip, or modify correctness assertions to improve a score.
3. **Isolated Workspace:** Work on a dedicated git branch or worktree so failed experiments stay isolated and the best working revision stays recoverable.
4. **Choose a Strategy:**
   - **Cheapest discriminating probe first** (prefer a small experiment to settle an architectural choice; spawn **Parallel Compete** with 2–3 distinct subagent approaches only when a smaller probe cannot settle a consequential design choice).
   - **Hill-Climb Loop** for iterative optimization against a real metric.

## Hill-Climb Loop
1. **Inspect raw data first:** Profile before guessing (flamegraphs, CPU/alloc profiles, `vmmap`/`footprint`, disassembly, query plans, real timings). Look for ways to **remove the expensive work altogether** (better representation, algorithm, or platform facility), not just micro-tune the current path.
2. **Form one clear hypothesis** targeting the dominant real-workload bottleneck.
3. **Implement cleanly** on the experiment branch.
4. **Measure efficiently & safely:** Reuse valid expensive reference answers while inputs hold and time new attempts separately. Never take over the user's live desktop/cursor for multi-minute or repeated GUI benchmarks without stating duration and asking first; if a measurement script breaks or returns noise, stop and report instead of looping.
5. **Keep or discard:**
   - Judge added complexity against the **simplest credible fix on the real workload**, including displaced costs (memory, startup, maintainability). Keep only meaningful wins above noise; discard regressions cleanly.
   - Stop at the goal, budget, or when no credible next experiment earns its cost—**spare time/budget alone is never a reason to keep churning**, and a **negative result is a valid outcome** when it settles the question.
6. **Log concisely:** Keep a brief scratch table of hypothesis → metric delta → kept/discarded. Leave resume notes only if another session must continue from the best revision.

## Finish
Present baseline vs. final numbers (exact command, workload, and any unmeasured component scope), what won, the biggest dead ends ruled out, and confirm the frozen correctness contract passes untouched with scratch artifacts cleaned up.
