---
name: repo-init
description: >-
  Create a new repository, standardize .mise build/verify/release tooling, or prepare
  a solo project for public GitHub release. Skip disposable experiments and routine
  edits to established repos.
---

# Standard Solo Repository Setup

Eliminates per-model variation and setup guesswork by giving every project the same clean, minimal layout and task interface. Keep everything lean—add only what the project actually uses.

## 1. Tooling & Tasks (`.mise/`)
Keep all `mise` configuration inside `.mise/` (never a root `tasks/` folder that could collide with language packages):
- `.mise/config.toml`: Pin the latest stable major versions of runtimes and tools the project uses.
- `.mise/tasks/`: Define a consistent, stack-agnostic command surface:
  - `verify` — **fast loop (`<10s` warm)**: build/typecheck + fast hazard/contract checks. If it slows down, diagnose build, link, setup, and run time separately before cutting coverage.
  - `build` — app or binary build (optimize and strip release builds; for installed desktop apps, isolate dev builds with a separate `.dev` bundle ID / data directory so dev never touches the installed release app's state).
  - `release` *(only when the project has a shipping target; skip for disposable experiments)* — single end-to-end local shipping command (never split into `release` + `publish` or `deploy`). Must check for a clean git tree, run `verify`, build/sign/package, tag (`v<version>` for single-project repos; `<folder>-v<version>` only for multi-package monorepos), and publish using this Mac's existing logins (`gh`, `wrangler`, Apple Keychain, package CLIs)—zero manual env tokens or `*_REPO` vars:
    - **Web app / site:** `verify` → build → `wrangler deploy`.
    - **macOS / desktop app:** `verify` → stripped release build + `.dSYM` → auto-discovered Keychain sign & notarize → DMG → `gh release create` (+ update download redirect & deploy bundled `site/` if present).
    - **Browser extension:** `verify` → prod build + zip → `gh release create` (attaches zip) → print zip path for Chrome Web Store upload.
    - **CLI / library:** `verify` → build/archive → tag → `gh release create` and/or registry publish (`npm`/`cargo`).
  - `test-full` *(only if slow/resource-dependent tests exist)* — opt-in local suite kept out of `verify` and CI; fail clearly if required inputs are missing, and run locally before release.
  - `bench` *(only if performance matters)* — reproducible external benchmark command.

## 2. Standard Repo Files
- **`LICENSE`**: MIT License with `Copyright (c) <current year> Joey Chilson`.
- **`THIRD_PARTY.md`** *(only when bundling or adapting third-party code/assets)*: Concise table or list of component, source URL, and license/notice. Do not create an empty file.
- **`README.md` (strictly for humans)**:
  - Concise, direct, zero AI marketing fluff ("blazingly fast", "modern", emoji bullet walls, feature-list bloat).
  - Structure: title + one-sentence description, clean badges (CI, license—only if on GitHub), brief install/usage (store README screenshots in `.github/screenshots/`), and `## License` linking `[MIT](LICENSE)`.
  - Do not maintain a `CHANGELOG.md` or tracked store-listing folders—GitHub Release notes carry the changelog and store dashboards hold store copy.
- **Project `AGENTS.md`** *(optional—create ONLY if the repo actually has non-discoverable rules)*:
  - Hard cap: **under ~60 lines** (for multi-package monorepos like `macos/` + `site/`, keep each package self-contained with its own `.mise/` and optional `AGENTS.md`, and keep root `AGENTS.md` under ~20 lines for cross-folder contracts only).
  - Include ONLY non-discoverable, cross-cutting facts: architectural invariants, project-specific trust boundaries, non-obvious landmines, settled user taste decisions, and `mise` verification/benchmark notes.
  - **Never** include directory trees, file lists, or stack summaries.

## 3. Optional Public GitHub Files (Only When Publishing to GitHub)
Skip these for local-only experiments; add them when preparing a public repo (preparing does not grant permission to publish or change remote settings without authorization):
- **Repository settings (with user authorization):** Issues on; PRs, wiki, projects, and discussions off; secret scanning + push protection on; short one-line description and 3–5 topics; zero branch protection rules.
- **`.github/workflows/ci.yml`**: Keep thin (~15–25 lines). Trigger on `push` to `main`, checkout, install `mise` (`jdx/mise-action`), and run `mise run verify` only. Zero secrets and zero release/deploy jobs in CI.
- **`.github/ISSUE_TEMPLATE/bug_report.yml`** (or `.md`): Minimal form requesting **what happened**, **exact reproduction steps**, **expected behavior**, and **OS / version**—structured for reproduce-first triage.
- **`SECURITY.md`** *(only for repos handling user data, credentials, or network traffic)*: 4–6 lines directing reporters to a working private reporting channel (GitHub Private Vulnerability Reporting / Security Advisories) rather than public issues.
