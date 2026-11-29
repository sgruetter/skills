# Code Quality Standard Reference

This opinionated standard applies to any software project: backend services, CLIs, libraries, systems software, and web or mobile apps. Translate each pillar to favor the host language's native features rather than fighting them. TypeScript snippets below serve as illustrative examples for languages without built-in `Option`/`Result` types.

## Pillar 1: Explicit Return Contracts

Functions make absence and expected failure explicit in their return shape:
- `void` / unit (`()`, `None`) for pure side effects.
- `T` (or async `T`) when a value is always produced.
- Explicit optionality (`Option<T>`, `Optional`, `(T, bool)`) when absence is expected and carries no error detail.
- Explicit error return (`Result<T, E>`, `(T, error)`, typed `throws`, or a closed domain union) when failure carries a reason or multiple outcomes exist.

Favor the host language's built-in constructs first: Rust `Option`/`Result`, Swift `Optional`/`Result` (or typed `throws`), Go `(T, bool)`/`(T, error)` (where returning a zero value or `nil` alongside `false` or a non-nil `error` is the native contract), and Kotlin compiler-checked nullability or sealed types. Do not wrap native constructs in redundant custom abstractions. In languages without built-in explicit absence and error types (such as TypeScript, PHP, or Python), define minimal plain-data `Option` and `Result` types with boolean checks instead of string comparisons. For example, in TypeScript:

```ts
export type Option<T> = { readonly some: true; readonly value: T } | { readonly some: false };
export const some = <T>(value: T): Option<T> => ({ some: true, value });
export const none: Option<never> = { some: false };
export const fromNullable = <T>(value: T | null | undefined): Option<T> =>
  value === null || value === undefined ? none : some(value);

export type Result<TValue, TError> =
  | { readonly ok: true; readonly value: TValue }
  | { readonly ok: false; readonly error: TError };
export const ok = <TValue>(value: TValue): Result<TValue, never> => ({ ok: true, value });
export const err = <TError>(error: TError): Result<never, TError> => ({ ok: false, error });
```

Keep external contracts intact by default (public package APIs, wire or CLI interfaces, framework hooks, third-party callbacks) and discuss each proposed contract change individually with the user so callers and behavior do not break. Exempt preserved external contracts, generated code, and tests via narrow file-scoped overrides with a brief reason. Add standalone combinators only where measured `ΔCC` clears the cost gate in [HEURISTIC.md](HEURISTIC.md).

## Pillar 2: Strict Static Analysis and Domain Modeling

Inspect the installed compiler, type-checker, and linter catalog for every build target and enable the upper end of meaningful, high-signal strictness: every check that catches real defects or unsoundness without noisy false positives. Treat the examples below as illustrative starting points, not a finite checklist:

| Ecosystem | Illustrative upper-end starting points (non-exhaustive) |
| --- | --- |
| TypeScript | `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitReturns`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters`, `erasableSyntaxOnly` (when avoiding non-erasable syntax such as TS enums), and newer high-signal flags in the installed compiler. |
| Rust | `clippy::pedantic`, `clippy::unwrap_used`, `clippy::expect_used`, `clippy::panic`, `unused_must_use`, `#![forbid(unsafe_code)]` where applicable, and additional high-signal nursery or restriction lints that fit the crate. |
| PHP | `declare(strict_types=1)`, PHPStan level `max` (or Psalm level `1`) with strict-rules and bleeding-edge checks, explicit parameter and return types, `readonly` classes, and backed enums. |
| Python / Go | `mypy --strict` or `pyright` strict plus high-signal Ruff rule sets; `golangci-lint` with bug-catching linters such as `errcheck`, `exhaustive`, `nilerr`, and `wrapcheck`. |

Model domain invariants in types:
- **Newtypes and branded identifiers**: wrap validated domain identifiers (for example, `EntityId`, `TenantId`, `EmailAddress`) in a single-field struct, readonly value object, or branded primitive constructed only through a validating guard or factory.
- **Exhaustive dispatch**: match closed enums or tagged/literal unions exhaustively (`match`, `switch`, or `Record<UnionType, Handler>`) so adding a variant fails compilation everywhere it is missed.
- **No illegal states**: collapse correlated booleans and nullable fields into a tagged enum or discriminated union with explicit transitions ([HEURISTIC.md](HEURISTIC.md)).
- **Functional Core, Imperative Shell**: isolate repeated I/O error handling in thin boundary helpers while keeping domain logic pure.
- **Closed interfaces**: replace unconstrained strings in options, props, flags, and event payloads with closed enums or unions.

## Pillar 3: Runtime Boundary Validation

Parse and validate every untrusted input crossing a process, network, storage, or user boundary into typed domain values before entering domain logic:
- **External ingress**: parse external payloads (for example, HTTP or RPC bodies, form fields, query parameters, CLI flags, environment variables, config files, queue messages, and third-party API responses) with the strongest idiomatic schema parser for the stack (for example, `serde`, Valinor, Symfony Validator, Zod, Valibot, or Pydantic) in a shared boundary helper.
- **Lightweight boundaries**: where binary or bundle size forbids a parser library (for example, browser storage, cross-window messages, URL fragments, or embedded targets), validate with zero-dependency structural guards that reject `null`, wrong container types (arrays vs. objects), and missing fields.
- **Boundary isolation**: forbid importing transport-only or privileged libraries into core domain or client targets through linter or module-visibility rules.

## Pillar 4: Architecture, Organization, and Dependency Boundaries

Enforce layering and structure by design mechanically through module visibility, architecture tests, or linter rules ([ORGANIZATION.md](ORGANIZATION.md)):
- **Acyclic graph and one-way layers**: keep both file-level and directory-level import graphs acyclic; lower layers (models, utilities, persistence) never import higher layers (domain services, state, UI, routes).
- **Transport vs. domain**: entrypoints (for example, HTTP, RPC, CLI, or queue handlers) parse input, call domain services, and map typed `Result` errors to exit codes or status codes. Domain services never import framework request or HTTP exception helpers.
- **Persistence and domain ownership**: SQL, ORM, and external storage queries live exclusively in repository or owning-domain modules. Entrypoints and sibling domains call the owning domain service instead of touching its tables or storage directly.
- **Single outbound wrapper**: when outbound network or RPC calls share concerns (for example, auth, retries, timeouts, telemetry, or signing), forbid raw client calls outside the dedicated wrapper.
- **Shallow plumbing limits**: avoid pass-through facades and deep prop-drilling or parameter-threading chains that multiply files touched per change; refactor only when driven by boundary violations or real co-change pain ([ORGANIZATION.md](ORGANIZATION.md)).

## Pillar 5: Simplification, Performance, and Lifecycle Hygiene

- **Remove dead code**: delete unused exports, unreachable helpers, stale configuration or styles, and unreferenced assets (when localized, delete unreferenced keys across all locale files together).
- **Single source of truth**: derive shared constants (for example, locales, sizes, timeouts, routes, or error codes) from one module. Consolidate duplicated test mocks and fixtures.
- **Speed by design**: eliminate structural I/O waterfalls, super-linear scans, main-thread or event-loop blocking, amplified copies, and redundant work; gate complexity-adding micro-tuning on profiler or benchmark evidence ([PERFORMANCE.md](PERFORMANCE.md)).
- **Fix lifecycle defects**: release every acquired resource on drop, shutdown, or unmount (for example, sockets, file handles, locks, timers, event listeners, background tasks, or third-party widgets). Re-verify active state after every `await` or yield point. Restore focus when UI overlays close.
- **Keep footprint lean**: apply the highest-leverage size and startup improvements for the target platform (for example, pruning unused dependencies, gating optional capabilities behind feature flags or lazy loading, and splitting heavy optional chunks with retryable error recovery for web apps).

## Pillar 6: Automated Repository Invariants and CI Parity

Encode every mechanical cross-file contract in the repository as a fast unit test (illustrative examples, not a finite list):
- Parity between static configuration files and runtime middleware or defaults.
- Parity between database schemas, migrations, API specifications, and domain types.
- Exact key, placeholder, and plural-variant parity across all locale files when localized.
- Complete registration of public commands, routes, or endpoints in manifests, and license notices for distributed dependencies.

Enforce tooling parity:
- Make the default `test` command a single non-watch run that fails on unhandled errors or panics.
- Add a versioned pre-push hook (or equivalent) running format check, lint, and static analysis.
- Run continuous integration on both pull requests and pushes to the default branch.
