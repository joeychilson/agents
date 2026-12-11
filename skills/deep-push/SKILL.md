---
name: deep-push
description: >-
  Use for ambitious, long-running technical pushes with an objective external metric:
  performance optimization, latency/memory/binary-size reduction, algorithmic breakthroughs,
  or hard technical feasibility spikes. Do NOT use for subjective UI/UX taste work.
---

# Deep Push (Ambitious Objective Optimization)

Harnesses iterative search and competition against an **uncheatable external judge** instead of settling for a first-draft solution.

## Guardrail
Only use this skill when success can be measured objectively (speed, throughput, latency, memory, binary/bundle size, solver/correctness score, or proving technical feasibility). **Never** run autonomous deep pushes on subjective UI/UX design.

## Setup (All 4 Required Before Editing)
1. **External Judge:** Define the exact benchmark or measurement command (e.g., `mise run bench`, `hyperfine`, profiler, memory/size check) and capture the baseline numbers.
2. **Frozen Correctness Contract:** Identify the black-box tests/invariants that prove correctness. **Hard rule:** Do not weaken, skip, or modify correctness assertions to improve the metric.
3. **Isolated Workspace:** Work on a dedicated git branch or worktree so failed experiments can be discarded cleanly.
4. **Choose a Strategy:**
   - **Parallel Compete** (best when the right algorithm/architecture is unclear): Spawn 2–3 isolated subagents/worktrees, each instructed to build a *genuinely distinct* approach (different algorithm, data structure, concurrency model, or memory layout). Benchmark all candidates against the identical judge and frozen contract. Keep only the winner; discard the rest.
   - **Hill-Climb Loop** (best for squeezing performance or climbing a hard metric): Run iterative cycles until plateau, target reached, or budget ends.

## Hill-Climb Loop
1. **Inspect raw data first:** Profile before guessing (flamegraphs, CPU/alloc profiles, disassembly, query plans, real timings—never hand-wave bottlenecks).
2. **Form one clear hypothesis** targeting the dominant bottleneck.
3. **Implement cleanly** on the experiment branch.
4. **Measure:** Run the frozen correctness contract, then the external judge (multiple runs to control noise). Never take over the user's live desktop/cursor for multi-minute or repeated GUI benchmarks without stating duration and asking first; if a measurement script breaks or returns noise, stop and report instead of looping.
5. **Keep or discard:**
   - Strictly better by a meaningful margin (ignore imperceptible noise, and never keep grotesque unmaintainable hacks) → commit with the measured delta.
   - Worse, noisy, or broken → `git reset --hard` immediately. Do not pile workarounds on top of failed ideas.
6. **Log concisely** (keep a short scratch table of hypothesis → metric delta → kept/reverted so you never repeat dead ends).

## Finish
Present:
- Baseline vs. final numbers (exact benchmark command and hardware/conditions).
- Summary of what won and the biggest dead ends tried.
- Confirm the frozen correctness contract passes untouched and clean up scratch artifacts/losing branches.
