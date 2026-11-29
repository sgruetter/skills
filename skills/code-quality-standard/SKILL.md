---
name: code-quality-standard
description: Audits and hardens a codebase to a strict, mechanically enforced engineering bar covering explicit return contracts, strict static analysis, boundary validation, branch collapsing, performance, and dependency boundaries. Use for codebase-wide quality audits, hardening passes, or architectural cleanup, not small local edits.
---

# Code Quality Standard

Lift any codebase to an opinionated, mechanically enforced engineering bar that favors the host language's native features while preserving existing behavior. Discuss every change to an external contract (public package APIs, wire or CLI interfaces, framework hooks) individually before altering its signature.

## 1. Baseline and Gap List

1. Read the project rules, build/package manifest, compiler and static-analyzer configurations, continuous integration workflows, and test setup.
2. Run the existing verification commands (format, lint, static analysis/type check, tests, build) and record the baseline.
3. Read [STANDARD.md](STANDARD.md) and scan the codebase against the pillars in scope (all six for a full audit, or only the requested pillars for a focused pass). Spawn parallel read-only subagents for large repositories.
4. Load each deep-dive reference only when its pillar is in scope: [HEURISTIC.md](HEURISTIC.md) for `Option`/`Result` design and collapsible branching (`B_col`, `ΔCC`), [PERFORMANCE.md](PERFORMANCE.md) for structural performance drag (`D_perf`), [ORGANIZATION.md](ORGANIZATION.md) for dependency graphs and co-change hotspots, and [AST-RULES.md](AST-RULES.md) for custom static-analysis rules or file-scoped overrides.
5. Present a short, structured gap list grouped by pillar and ranked by impact (physics performance tier, structural blast radius, measured `ΔCC`, and recurring pattern clusters when `Option`/`Result` design is in scope). Separate high-value fixes from optional items, skip speculative churn, and flag any external contract changes for individual discussion.
6. When the work spans multiple pillars, many files, major refactors, or any external contract change, stop before editing: write a phased plan for approval or ask the user what to tackle first, with a concrete recommendation stating what to do now, what is optional or deferred, and why. Proceed directly without pausing only when the scope is small, internal, and already approved.

Done when every gap maps to concrete files with baseline metrics for measured pillars, external contract impacts are surfaced, a clear recommendation is given, and the user confirms scope or approves the plan.

## 2. Tooling, Strict Analysis, and Invariants

1. Inspect the host toolchain's current options and enable the upper end of meaningful, high-signal compiler, type-checker, and static-analysis strictness for every build target in confirmed scope ([STANDARD.md](STANDARD.md) Pillar 2). Fix call sites instead of weakening checks.
2. Enable high-signal lint categories, acyclic module/directory rules, and layer or domain dependency boundaries ([ORGANIZATION.md](ORGANIZATION.md), [AST-RULES.md](AST-RULES.md)).
3. Align CI workflows, pre-push hooks, and test scripts, and add fast automated invariant tests for mechanical cross-file contracts ([STANDARD.md](STANDARD.md) Pillar 6).

Done when format, lint, static analysis, and tests pass with zero warnings and zero errors for every tooling item in confirmed scope.

## 3. Return Contracts, Domain Types, and Branch Collapsing

1. Enforce explicit return contracts in confirmed scope per [STANDARD.md](STANDARD.md) Pillar 1; when adding or extending `Option`/`Result` types, follow [HEURISTIC.md](HEURISTIC.md) Section 3 to research the optimal minimal representation and operations for this codebase. Keep preserved external contracts intact with narrow scoped overrides.
2. Enforce return contracts and unchecked-crash bans outside tests with custom static-analysis rules and colocated rule tests ([AST-RULES.md](AST-RULES.md)).
3. Wrap validated domain identifiers in newtypes or branded types, use exhaustive closed dispatch, and make domain services return typed errors free of transport-layer exceptions.
4. Apply only the operations and branch-collapsing patterns from [HEURISTIC.md](HEURISTIC.md) that clear its cost gate.

Done when custom lint rules report zero errors for confirmed scope, every added or extended `Option`/`Result` representation and operation has recorded production pattern counts and representation trade-offs, targeted domain modules compile with zero transport imports, and re-measured `ΔCC` drops on every targeted file with zero unintended behavior change.

## 4. Runtime Boundary Validation

1. Parse and validate every untrusted external input into typed domain values at the boundary using idiomatic schema parsers or zero-dependency structural type guards ([STANDARD.md](STANDARD.md) Pillar 3).
2. Enforce trust-boundary dependency isolation through linter or module-visibility rules.
3. Replace unchecked casts on external data with guards that reject wrong shapes and missing fields.

Done when zero unchecked type casts remain on parsed external input in confirmed scope and every guarded boundary has a test for malformed input.

## 5. Simplification, Performance, and Resource Discipline

1. Delete unused exports, dead code, duplicate utilities, stale configuration or styles, and unreferenced assets or locale keys ([STANDARD.md](STANDARD.md) Pillar 5).
2. Consolidate duplicated cross-boundary rules, pass-through chains, wiring, and test fixtures into single sources of truth where they clear the anti-churn gate ([ORGANIZATION.md](ORGANIZATION.md)).
3. Eliminate confirmed speed-by-design defects (`P_io`, `P_alg`, `P_block`, `P_mem`, `P_work`) and apply only profiler-gated tuning ([PERFORMANCE.md](PERFORMANCE.md)).
4. Fix resource lifecycle leaks on drop, shutdown, or unmount, apply high-leverage footprint reductions for the target platform, and resolve accessibility or focus defects when the codebase has a UI.

Done when build, performance/footprint checks, accessibility checks (when applicable), and tests for every new behavior pass.

## 6. Independent Review and Verification Loop

1. Spawn two parallel read-only reviewers over the full diff: one for Standards (plus Accessibility when the repository has a UI) and one for Correctness and Edge Cases.
2. For every confirmed bug, write a failing test first, verify it fails, apply the fix, and verify it passes.
3. Fix every verified defect and standards violation from both reviewers, and add tests for any untested new helpers.
4. Re-measure `B_col`, `ΔCC`, dependency-graph acyclicity, and targeted performance metrics for every pillar in scope to record exact before/after reductions. Run the full verification pipeline (format check, lint, static analysis/type check across all targets, full test suite with zero unhandled errors, and release or production build when applicable).

Done when every verification command exits with code 0, before/after metrics for measured pillars are recorded, and every verified defect and standards violation from both reviewers is fixed.
