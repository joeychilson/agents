---
name: stress-test
description: >-
  Run a reproduce-first bug audit or extreme-user live stress test against a real
  CLI, backend, web app, or desktop app to uncover crashes, data corruption, or UX
  breaks. Skip routine edits and checking a single isolated fix.
---

# Stress Test & Reproduce-First Audit

Replaces speculative code reviews with observed evidence. Report only real defects or concrete, reachable code-traced risks—**a clean result is valid**; never invent findings to look thorough.

## Core Rules
- **Distinguish proof from risk:** Every reported item must state whether it was **observed live** (with exact steps, input/conditions induced, and what a real user could hit) or is a **concrete code-traced risk** when safe reproduction is impractical. Rank by real user/data impact (data loss / security boundary > crash / hang > broken core flow > polish).
- **Zero threat-model theater:** Exclude speculative hardening (validating internal typed calls, redacting local single-user secrets already on disk, or impossible states).
- **Dry-run before automating:** Use a disposable profile, temp dirs, and controlled dependencies. Run **one** case first and inspect what it actually touches (a fake account or screenshot flow can still hit external URLs or trigger desktop side effects). If isolation fails, stop and switch to a safer method. Keep intrusive desktop automation brief and coordinated.

## Mode A: Reproduce-First Bug Audit
When reviewing recent changes or auditing a subsystem:
1. Form concrete failure hypotheses (race conditions, resource leaks, state corruption, broken error paths, real boundary inputs).
2. Test each hypothesis against the real running app/binary using the cheapest real proof:
   - **CLI / backend / core:** Execute directly against a temp directory/state.
   - **Web UI:** Drive the live app in a browser and inspect console, network, focus, and rendered UI.
   - **Native macOS UI:** Build, launch, and exercise via AppleScript, CLI harness, or UI automation.
3. Verify the driver/simulation itself isn't causing the failure before blaming the product. Drop hypotheses that neither reproduce nor trace to a concrete reachable bug.

## Mode B: Extreme-User Chaos Pass
Operate the live product like an adversarial, impatient, or first-time user (translate personas into real behavior—e.g., newcomer starting empty and recovering from a mistake, frequent user acting again while a prior action is still saving):
- **Inputs:** Empty states, large payloads (bound load and duration upfront; separate real workloads from artificial extremes), malformed files, weird Unicode/whitespace/paths with spaces.
- **Interaction:** Rapid repeated actions, canceling mid-operation, extreme window sizes, keyboard-only navigation, checking state *after* reopening or recovery.
- **Faults:** Killing mid-write (crash recovery / partial corruption), missing permissions, offline/slow/error responses, corrupt local config.

## Cleanup
- Stop all background processes and delete temporary reproduction scripts and scratch state once verified or fixed.
- Only promote a repro into a permanent test if it guards data integrity, a real security boundary, or a core black-box contract.
