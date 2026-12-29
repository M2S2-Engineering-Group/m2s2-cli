# Wire e2e Suite into CI + Fix Dependabot Title Gap — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** make the existing, proven `tests/e2e.rs` suite actually run in CI (today it's `#[ignore]`d and never executes anywhere), and fix the gap that would otherwise block Dependabot PRs from ever reaching that CI: Dependabot's default commit titles here have no conventional-commit prefix at all, so they fail `pr-title.yml`'s check before any job runs.

**Architecture:** two new/modified GitHub Actions workflows plus one `dependabot.yml` edit. No changes to `tests/e2e.rs` itself — the suite already exists and is already correct per its own doc comment; this plan only gives it somewhere to run.

**Tech Stack:** GitHub Actions, Rust/Cargo (`cargo test -- --ignored`), existing `amannn/action-semantic-pull-request` PR-title check.

**Spec:** `docs/superpowers/specs/2026-12-21-dependabot-ci-auto-merge-design.md` (in `m2s2-ecosystem`) — "The m2s2-cli portion" section.

## Global Constraints

- `tests/e2e.rs` scenarios need `--test-threads=1` (fixed dev-server ports collide: 5173 Vite, 4200 `ng serve`, 8080 Go/Node, 8000 uvicorn, 5000 Flask).
- Each scenario hits real npm/network and takes several minutes — do not run the full 13-scenario matrix on every PR.
- `M2S2_E2E_SKIP_DEV_ASSERT=1` downgrades the dev-server-up check to a warning; `M2S2_E2E_SKIP_DEV_SPAWN=1` skips the dev-smoke-test step entirely. Only set these if the runner actually needs them — verify empirically, don't assume.
- `pr-title.yml`'s allowed types: `feat`, `fix`, `perf`, `refactor`, `test`, `docs`, `chore`, `ci`, `build` (`requireScope: false`).
- `m2s2-cli` is already onboarded to `m2s2-dependency-agent` (PR #62, merged; `.github/dependency-agent.yml` has `enabled: true`; `routine/config.json`'s `sources` already lists it) — no dependency-agent-side change is needed for cli. Once Task 1 fixes the title gap, cli's Dependabot PRs are reviewed and merged by that existing mechanism automatically; this plan only needs to make cli's own CI (titles + e2e coverage) correct.

## Review Focus

- A Dependabot PR whose title Dependabot generates by default (no prefix at all, e.g. "Bump clap from 4.5.0 to 4.5.1") must become well-formed (`chore(deps): bump clap from 4.5.0 to 4.5.1`) after Task 1 — verify against a real open Dependabot PR's title, not just the YAML.
- The full 13-scenario matrix must still be reachable on demand (`workflow_dispatch`) even though it's not on every PR — a scenario that regresses between scheduled runs shouldn't go undetected for a full week.
- The representative per-PR subset must cover each language runtime (Rust toolchain aside: React/Node, Angular, Vue, Go, Python) at least once, not just one language repeated — a Python-only regression must not slip through because the subset happened to pick three JS scenarios.
- A scenario that needs `M2S2_E2E_SKIP_DEV_ASSERT`/`M2S2_E2E_SKIP_DEV_SPAWN` on the GitHub-hosted runner must have that documented as a workflow comment, not a silent env var nobody explains later.

---

### Task 1: Dependabot commit-message config

**Files:**
- Modify: `.github/dependabot.yml`

**Interfaces:** none — standalone config change.

- [ ] **Step 1: Add `commit-message` to both ecosystem blocks**

  ```yaml
  version: 2
  updates:
    - package-ecosystem: "cargo"
      directory: "/"
      schedule:
        interval: "weekly"
      commit-message:
        prefix: "chore"
        include: "scope"
      ignore:
        - dependency-name: "*"
          update-types: ["version-update:semver-major"]

    - package-ecosystem: "github-actions"
      directory: "/"
      schedule:
        interval: "weekly"
      commit-message:
        prefix: "chore"
        include: "scope"
      ignore:
        - dependency-name: "*"
          update-types: ["version-update:semver-major"]
  ```

  No `prefix-development` — this repo doesn't gate releases by dependency type the way design-system does, so both normal and dev dependencies get the same `chore(deps): ...` / `chore(deps-dev): ...` title (Dependabot still distinguishes `deps` vs `deps-dev` in the generated scope even with one shared prefix).

- [ ] **Step 2: Verify**

  Run: `git diff .github/dependabot.yml`
  Expected: both blocks gained the same 3-line `commit-message` key; `ignore`/`schedule` unchanged.

- [ ] **Step 3: Commit**

  ```bash
  git add .github/dependabot.yml
  git commit -m "chore(ci): add commit-message prefix for dependabot PR titles"
  ```

---

### Task 2: Representative e2e job on every PR

**Files:**
- Modify: `.github/workflows/ci.yml`

**Interfaces:**
- Consumes: `tests/e2e.rs`'s existing `#[ignore]`d test functions — no changes to that file.

- [ ] **Step 1: Add an `e2e` job to `ci.yml`**, alongside the existing `build`/`test`/`clippy`/`fmt` jobs:

  ```yaml
  e2e:
    name: e2e (representative subset)
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - uses: actions/setup-go@v5
        with:
          go-version: 'stable'
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Run representative e2e scenarios
        run: |
          cargo test --test e2e \
            new_react_frontend_e2e \
            new_go_gin_backend_e2e \
            new_node_express_backend_e2e \
            new_python_fastapi_backend_e2e \
            new_react_gin_fullstack_e2e \
            -- --ignored --test-threads=1 --nocapture
  ```

  This set covers React (frontend), Go/gin (backend), Node/express (backend), Python/fastapi (backend), and a React+Go fullstack combo — one scenario per language runtime plus one fullstack integration, per the Review Focus requirement above. Angular and Vue frontends and the Echo/Fiber/Fastify/Flask backends are covered by Task 3's full matrix, not every PR.

- [ ] **Step 2: Run it and observe whether the dev-smoke-test step needs the skip env vars**

  Push this change on a branch and let the `e2e` job run on GitHub-hosted `ubuntu-22.04`.
  Expected: all 5 scenarios pass. If the dev-server-up check fails specifically with a loopback-probe timeout (not a real build/lint/test failure), add `M2S2_E2E_SKIP_DEV_ASSERT: '1'` to the job's `env:`; if the runner kills the process outright on spawning a process-group child, add `M2S2_E2E_SKIP_DEV_SPAWN: '1'` instead, with a one-line comment above `env:` explaining which failure mode required it (don't add either preemptively without observing the actual failure first).

- [ ] **Step 3: Commit**

  ```bash
  git add .github/workflows/ci.yml
  git commit -m "test(ci): run representative e2e scenarios on every PR"
  ```

---

### Task 3: Full e2e matrix on schedule + manual dispatch

**Files:**
- Create: `.github/workflows/e2e-full.yml`

**Interfaces:**
- Consumes: all 13 named `_e2e` test functions in `tests/e2e.rs` (`new_react_frontend_e2e`, `new_angular_frontend_e2e`, `new_vue_frontend_e2e`, `new_go_gin_backend_e2e`, `new_go_echo_backend_e2e`, `new_go_fiber_backend_e2e`, `new_node_express_backend_e2e`, `new_node_fastify_backend_e2e`, `new_python_fastapi_backend_e2e`, `new_python_flask_backend_e2e`, `new_react_gin_fullstack_e2e`, `new_vue_fastapi_fullstack_e2e`, `new_angular_express_fullstack_e2e`).

- [ ] **Step 1: Create `.github/workflows/e2e-full.yml`**

  ```yaml
  name: E2E Full Matrix

  on:
    schedule:
      - cron: '0 6 * * 0'  # weekly, Sunday 06:00 UTC
    workflow_dispatch:

  jobs:
    e2e-full:
      name: e2e (full matrix)
      runs-on: ubuntu-22.04
      steps:
        - uses: actions/checkout@v4
        - uses: dtolnay/rust-toolchain@stable
        - uses: Swatinem/rust-cache@v2
        - uses: actions/setup-node@v4
          with:
            node-version: '24'
        - uses: actions/setup-go@v5
          with:
            go-version: 'stable'
        - uses: actions/setup-python@v5
          with:
            python-version: '3.12'
        - name: Run full e2e matrix
          run: cargo test --test e2e -- --ignored --test-threads=1 --nocapture
  ```

  Use whatever skip env vars Task 2 Step 2 determined necessary, applied the same way here.

- [ ] **Step 2: Verify via manual dispatch**

  Run: trigger `workflow_dispatch` on this workflow (via `gh workflow run e2e-full.yml` or the Actions UI) once it's on the default branch.
  Expected: all 13 scenarios pass (or fail for a real, reproducible reason — not a flake from running them concurrently; `--test-threads=1` should rule that out).

- [ ] **Step 3: Commit**

  ```bash
  git add .github/workflows/e2e-full.yml
  git commit -m "ci: add scheduled full e2e matrix"
  ```
