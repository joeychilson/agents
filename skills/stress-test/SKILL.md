---
name: stress-test
description: >-
  Use for reproduce-first bug audits, code reviews grounded in real execution, or
  "extreme user" live stress testing of a CLI, backend, web app, or native macOS app
  to uncover real crashes, data corruption, or UX breaks without speculative ghost-hunting.
---

# Stress Test & Reproduce-First Audit

Replaces speculative code reviews with live, observed evidence. If a defect cannot be triggered against the real system or a genuine external trust boundary, it is not reported.

## Core Rule
**No proof, no finding.** Every reported bug must include:
1. The exact command, input, or interaction that triggered it.
2. The observed failure (crash, wrong output, corrupted state, freeze, broken layout, or real boundary breach).
3. Severity ranked by actual user/data impact (data loss / security boundary > crash / hang > broken core flow > polish).

Explicitly **exclude** hypothetical threat-model theater (e.g., validating internal typed calls, redacting local single-user secrets already on disk, or unreachable edge cases).

## Mode A: Reproduce-First Bug Audit
When reviewing recent changes or auditing a subsystem:
1. Read the code to form concrete failure hypotheses (race conditions, resource leaks, state corruption, broken error paths, real boundary inputs).
2. Test each hypothesis against the real running app/binary using the cheapest real proof:
   - **CLI / backend / core:** Execute directly against a temp directory/state.
   - **Web UI:** Drive the live app in a browser and inspect console/network/rendered UI.
   - **Native macOS UI:** Build, launch, and exercise via AppleScript, CLI harness, or UI automation.
3. Drop any hypothesis that does not reproduce. Report only confirmed defects with their repro steps.

## Mode B: Extreme-User Chaos Pass
When stress-testing an app before shipping or after a major milestone, operate it like an adversarial, impatient real user:
- **Inputs:** Empty states, huge payloads, deeply nested/malformed files, weird Unicode/emoji/whitespace/paths with spaces.
- **Interaction:** Rapid repeated clicks/submissions, canceling mid-operation, resizing windows to extremes, keyboard-only navigation.
- **Faults:** Killing the process mid-write (crash recovery / partial file corruption), missing permissions, offline/slow/error responses, stale/corrupt local config.

## Cleanup
- Delete all temporary reproduction scripts, temp files, and scratch state once verified or fixed.
- Only promote a repro into a permanent test if it protects data integrity, a real security boundary, or a core black-box contract.
