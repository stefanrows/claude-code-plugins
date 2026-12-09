---
name: merge-to-main
description: Safe merge-to-main workflow with pre-merge checks, conventional commits, doc updates, and post-deploy verification. Use when the user asks to merge, ship, land, or release changes to the main branch.
---

# Merge to Main Workflow

A fast, safe workflow for landing changes on `main`. The goal: `main` stays green and deployable, docs match the code, and the user approves exactly once.

These apply in every phase:

- **Scope once.** Detect the tooling and the change set in a single pass, then reuse both.
- **Run only what the change can break**, cheapest first, independent checks in parallel. A green check on untouched code is wasted time, and CI re-runs the slow suites on the PR anyway.
- **One confirmation gate.** Batch everything the user must approve into a single question.
- **Project rules win.** A merge workflow defined in the project's `AGENTS.md`, `CLAUDE.md`, or `docs/` takes precedence over this one.
- **Unity project** (`ProjectSettings/ProjectVersion.txt` exists): read `references/unity.md` before Phase 3. It adds change-set rules, checks, staging and post-merge monitoring to the phases below.

## Phase 1 — Scope

1. **Branch.** The work lands from a branch cut from current `origin/main`. On `main`, or with only uncommitted changes: `git fetch origin && git switch -c <type>/<slug> origin/main`, which leaves the local `main` checkout untouched. Already on an unmerged feature branch that holds this work: keep it, and rebase onto `origin/main` if it is behind. Don't reuse a branch that was already merged: after a squash merge its history no longer matches `main`, so the next PR shows stale commits. Prefixes: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, `test/`.
2. **Detect tooling.** Find the project's own lint, test, build and docs-build commands (manifest scripts, `Makefile`, CI workflows), and whether it has a container build, a docs app or API spec, and an auto-deploy from `main`.
3. **Compute the change set**: `git diff --name-only origin/main...HEAD` plus planned edits. It decides which checks run:
   - Source code → lint + tests + build (+ container build if a Dockerfile exists and code or deps changed).
   - Behavior that docs describe (APIs, CLI, config/env, UI flows, permissions, error codes) → the matching doc pages change in this branch.
   - Docs only → the docs build and link checks, if the project has them.
   - Lockfile or dependencies only → tests + build + container.

## Phase 2 — Update docs (in-branch, never a follow-up)

Update the docs this change made wrong: repo docs (`README.md`, `docs/`, `AGENTS.md`/`CLAUDE.md`) and any in-app or routed docs found in Phase 1. In-app docs are part of the product, so a stale page blocks the merge the same way a failing test does. Docs the change did not affect stay as they are.

## Phase 3 — Verify

- Run the checks Phase 1 selected, with the project's own commands.
- **Container build (if applicable):** start it in the background and continue to Phase 4; it must be green before merging. If the Dockerfile already runs the compile and test steps, the image build is the build check.
- A check that could not run is reported as skipped, with the reason. Never report it as passed.

## Phase 4 — Commit & confirm (single gate)

- **Stage docs with the code they describe**, in the same commit. Compare the staged list with the Phase 1 change set; files you did not expect belong in the summary.
- **Conventional Commits:** `<type>(<optional scope>): <subject>` — types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `build`, `ci`. Subject under 72 chars; put the *why* in the body when it's not obvious.
- **One confirmation before merge.** Present a single summary — branch, commits, changed files, check results (including the background container build) — and ask once. Don't drip-feed questions across the workflow; batch anything needing user input into this gate.
- **"ship now" = autonomous mode.** If the invocation explicitly waived confirmation — "ship now", "merge without asking", "no confirmation" — post the same summary and merge immediately. A bare "merge to main" or "ship this" is intent, not authorization: it still gets the gate. In autonomous mode:
  - No questions at all: wherever you would ask, take the sensible default and note it in the summary.
  - Checks still run. A failed check is fixed in-branch and re-run, at most 2 fix attempts per check. Still red → do not merge; report what was tried. Never merge red.
  - Unexpected files in the diff: leave them out of the commit and list them in the summary. Don't stop.
  - Project `CLAUDE.md`/`AGENTS.md` blockers are not waivable by "ship now". If one applies, stop and name it.

## Phase 5 — Merge, clean up, monitor

- **Default merge method: PR, wait for CI.** After approval, push the branch, open a PR via `gh pr create`, wait for CI to go green, then merge via `gh pr merge`. Delete the branch locally and on the remote after merge. Don't ask which merge method to use — this is the default. Use a local fast-forward merge (merge to local `main`, push directly, skipping the PR/CI wait) only when the user explicitly asks for it (e.g. "local merge", "skip the PR", "fast-forward") or the project's own `CLAUDE.md`/`docs/` says so. If the push fails on auth, run `gh auth setup-git` rather than configuring a PAT or SSH key.
- **If `main` auto-deploys** (GitHub Actions, Vercel, Fly, etc.): watch the run identified in Phase 1 and confirm health checks pass. Prefer watching in the background (`gh run watch` or polling) over blocking idle.
- **Fix forward immediately.** If runtime errors appear post-deploy, create a `fix/` branch and ship a correction right away — never leave `main` broken. Outside "ship now", the fix PR gets the normal single gate. Under "ship now" it needs no approval: one fix-forward cycle (same checks, same PR/CI path); if `main` is still unhealthy after it, `git revert` the merge commit, push, and report.
