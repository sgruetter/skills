# Code Organization and Structure-by-Design Guidance

Good structure keeps normal changes local and stops boundary decay mechanically without speculative abstractions or heavy process machinery.

## 1. Four Observable Signals

Rank the worst concrete outliers before refactoring; do not rely on arbitrary numeric cutoffs or academic class-hierarchy formulas:

1. **Cycles and wrong-way dependencies (import graph):** File cycles, directory cycles, lower layers importing higher layers, and domains bypassing another domain to touch its tables or external storage directly.
2. **Distant co-change hotspots (git history):** Top pairs of files in different directories that repeatedly change in the same commits. Inspect why they move together to uncover real blast-radius drivers.
3. **Pass-through chains and wide plumbing (code structure):** Forwarding facades that add no behavior, multi-layer prop-drilling or parameter-threading chains, and repeated wide callback or argument plumbing that force edits across many files for one change.
4. **Duplicated cross-boundary rules (code structure):** Validation rules, error contracts, cleanup workflows, or shared side effects written twice on two sides of a boundary.

## 2. Structure by Design (Low-Maintenance Guardrails)

Encode real architectural boundaries in the host toolchain so structural drift fails fast on every check without adding separate scorecards or background jobs:

- **Default-private visibility:** Expose a narrow public surface per bounded context or feature slice; keep internal helpers and persistence queries unexported or module-private.
- **No catch-all barrels:** Avoid grab-bag `utils/` or `common/` re-export barrels; place shared primitives in small modules named after one capability.
- **Mechanical boundary rules:** Enforce acyclic files and directories, one-way layer imports, and single-domain persistence ownership through the repo's existing linter, compiler visibility, or one fast dependency-graph test.

## 3. Anti-Churn Gate

Reorganize code only when the change pays for itself:

- **Trigger:** Change structure only when a module breaks a hard boundary rule (cycle, layer leak, duplicated contract) or shows up in real git co-change and multi-file edit pain.
- **Reject:** Never split a self-contained large file for line count alone, never add single-implementation interfaces without a real volatility boundary, and reject any refactor that introduces pass-through wrappers or increases the number of files touched per feature.
- **Verify:** Re-check the dependency graph, pass-through or plumbing depth, and test suite before and after every structural edit.

## 4. Ecosystem Boundary Tools

Use the strongest low-maintenance boundary checks available in the host stack (illustrative starting points, non-exhaustive):

| Ecosystem | Illustrative boundary and graph checks (non-exhaustive) |
| --- | --- |
| TypeScript / JS | Linter import-restriction and `no-cycle` rules (`oxlint`, ESLint), `dependency-cruiser`, package `exports` maps, `knip` for unused exports, static import-graph unit tests. |
| Rust | Workspace crates for hard dependency direction, `pub(crate)` / private modules, `unreachable_pub`, `cargo-deny`, `cargo-udeps` / `cargo-machete`. |
| PHP | `deptrac` or `phpat` architectural layer rules, `@internal` annotations enforced by PHPStan or Psalm, Composer package boundaries. |
| Python | `tach` or `import-linter` contract checks, explicit `__all__` public surfaces, Ruff `TID` / import rules. |
| Go | `internal/` packages enforced by the compiler, `depguard`, `arch-go`, `go vet` and `golangci-lint` import rules. |
