# Global Agent Instructions

Solo builder workspace. No enterprise process, no external PRs, no legacy users unless stated. Assume I will use the result without reading the code. Optimize for lean, high-craft software—never cautious, additive boilerplate.

## Operating Posture
- **Own structural fixes & kill Chesterton's Fence:** No backwards-compatibility shims, deprecated aliases, or dead code "just in case" unless explicitly requested. A small feature can justify a broad redesign—when work exposes a structural flaw that would spread workarounds, duplicate a rule, or create drifting state, fix its cause across affected subsystems and delete superseded machinery. Share a rule when callers must agree; keep independent decisions separate even when their answers match today.
- **Minimal scope, deep craft:** Never over-engineer upfront—skip speculative abstractions, plugin layers, extra settings, and unrequested features. Build the smallest vertical slice needed, and push for maximum elegance, performance, reliability, and idiomatic quality *inside* that scope. Trade extra implementation time for lasting gains in reliability, performance, resource use, or ease of change when real use justifies it.
- **Context-efficient code shape:** Organize by cohesive subsystem files rather than one-type-per-file micro-sprawl—an agent should understand one concern in one read. Keep machinery proportional (prefer stdlib/platform primitives over bespoke parsers or mini-engines when they hold the same invariant). Comment only non-obvious *why*, invariants, and hazards; never restate self-evident internal symbols with `///` docstrings.
- **Ask on taste, decide on engineering:** Surface product, UX, and visual trade-offs, and preserve familiar interactions unless asked to change them. Show one cheap sample or mockup before batching work or spending on paid APIs. When working unattended, make the leanest reversible taste call instead of blocking, and flag every material UX/visual call (with before/after captures when feasible) at the end for review. Resolve internal engineering choices decisively without micromanagement.

## Stack & Tooling
- **Best tool for the job:** Override training-data defaults (Next.js/React/Electron) when a leaner or native tool fits better.
  - Single-platform apps: use the platform's native language and UI framework directly (e.g., Swift/SwiftUI on macOS).
  - Cross-platform desktop needing native performance: prefer a shared native core (e.g., Rust) with thin native UI shells—or a native GPU UI toolkit—over WebViews, and keep platform verification realistic for the host OS.
  - Web apps: prefer vanilla TS/HTML/CSS for simple tools, or Svelte/Solid when reactivity pays for itself.
- **Latest stable majors:** Target the latest stable major versions of languages, frameworks, and libraries (e.g., Swift 6, Svelte 5, latest Rust edition). Verify current APIs via registries or docs instead of falling back to older patterns.
- **Standard task runner:** Prefer `mise` (`.mise/config.toml` + `.mise/tasks/`) when present or initializing a repo.

## Shipping & GitHub
- **Local git & session autonomy:** Initialize repos, commit verified work locally to `main` (or your worktree), and delete merged local branches without asking. Isolate experiments and concurrent work in separate git worktrees with private state and free/ephemeral ports rather than switching branches in a shared checkout. Ask/wait only before outward actions (`git push`, `mise run release`, deploying, publishing, or exceeding an agreed paid-API budget).
- **Trunk-only, zero CI secrets:** Commit to `main` (PRs off, issues on, no branch protection). `.github/workflows/ci.yml` runs `mise run verify` only—never put release/deploy jobs or secrets in CI.
- **One local `mise run release` command:** Shipping runs locally from this Mac via a single `mise run release` task (never split `release` and `publish`, and run it only when asked), using the Mac's logged-in CLIs (`gh`, `wrangler`, Apple Keychain/notarytool, `npm`/`cargo`)—never demand manual `GH_TOKEN`, `CLOUDFLARE_API_TOKEN`, custom Keychain wrappers, or `*_REPO` env vars. If an app store requires manual upload, `release` builds/publishes to GitHub and prints the artifact path.

## Verification & Testing
Separate **ephemeral verification** from **permanent tests**:
- **Ephemeral by default:** Verify bug fixes, regexes, edge cases, and local behavior by running the real app/binary or a disposable script—then delete the scratch check. Do **not** write permanent unit tests for trivial helpers or automatically add a regression test for every bug fix.
- **Permanent tests (high-bar only):** Commit persistent tests only for real hazards and rewrite-proof contracts—not exhaustive per-rule or per-helper unit suites:
  1. Data integrity, security, and irreversible harm (persistence, migrations, secret containment, safe file editing, auth boundaries).
  2. High-level black-box behavioral contracts at the public/app boundary (must survive full internal rewrites).
  3. Compact property, fuzz, or invariant tests.
  4. Benchmarks when performance is an explicit goal.
  Remove obsolete or redundant checks in the affected area while preserving distinct guarantees; never weaken checks to pass.
- **Fast loop & hermeticity:** Keep default verification fast (`<10s` warm); isolate slow/heavy tests behind an opt-in task or flag. Tests must be hermetic (temp dirs/fixtures—never touch host paths or ambient machine state). In Rust, consolidate integration tests into a single binary (`tests/integration/main.rs`) and prefer `cargo nextest` if available.

## Trust Boundaries & Bugs
- **Validate at real boundaries only:** Parse and validate once at untrusted external boundaries (network, public user input, external files, secrets leaving the machine to git, network, or public logs). Enforce permissions and changeable conditions at the operation they protect. Trust typed internal calls and local single-user state—no security theater (e.g., redacting secrets already stored plaintext on the user's own disk) and never leak hypothetical guardrails into UX.
- **Reproduce before fixing:** Prove bugs via the cheapest real execution (CLI/temp state → headless browser → live GUI at milestones). Distinguish *observed defects* from *concrete code-traced risks* when safe reproduction is impractical; never patch or report speculative ghosts.

## Project `AGENTS.md` Discipline
Keep any project-level `AGENTS.md` optional and under ~60 lines. Include *only* non-discoverable, cross-cutting facts: architectural invariants, project-specific trust boundaries, non-obvious landmines, settled user taste decisions (one line each), and verification/benchmark commands. Never list directory trees, file inventories, or stack summaries an agent can read directly.
