# Custom Static Analysis and Lint Rules Blueprint

Custom rules turn architecture and return-contract standards into instant build-time feedback. Pick the strongest native enforcement mechanism available in the host stack; fall back to multi-language static analysis when native tooling lacks custom rules. Examples below are non-exhaustive starting points:

| Ecosystem | Illustrative mechanisms (non-exhaustive) |
| --- | --- |
| TypeScript / JS | Oxlint `jsPlugins` or ESLint flat config (`no-restricted-imports`, custom ESTree rules). |
| Rust | Workspace `clippy` lints (`clippy.toml` `disallowed-methods` / `disallowed-types`), `dylint` custom lints, crate/module `pub(crate)` visibility. |
| PHP | PHPStan custom `Rule` classes, `phpstan-strict-rules`, Deptrac layer rules. |
| Python | Ruff rules, custom AST or LibCST checks, `import-linter` contracts. |
| Go | `golangci-lint`, `go/analysis` custom analyzers, `internal/` package boundaries. |
| Multi-language | Semgrep custom YAML rules in CI for rapid cross-language enforcement. |

## 1. Explicit Return Contracts and Crash Prevention

Enforce the host language's explicit return contract and forbid unchecked crash or panic APIs outside tests (inspect the codebase's actual APIs rather than matching only the examples below):
- **Languages with native `Option`/`Result` or `Optional` (for example, Rust, Swift)**: deny unchecked unwrap, force-unwrap, and panic APIs in library and binary targets (such as `clippy::unwrap_used`, `clippy::expect_used`, `clippy::panic`, `clippy::indexing_slicing`, and `clippy::unreachable`), allowing them only in test code.
- **Tuple-error languages (for example, Go)**: enforce checked error and boolean-ok handling (`errcheck`, `nilerr`, `wrapcheck`, `exhaustive`) without banning idiomatic `(*T, error)` nil returns.
- **Nullable-by-default languages adopting `Option`/`Result` (for example, TypeScript, PHP, Python)**: flag internal functions whose declared return type includes `null`/`undefined`/`None` (unless pure `void`) or whose return expressions produce bare `null`, `undefined`, or `void 0`. Exempt preserved external contracts (public package APIs, framework hooks, third-party callbacks), generated code, and tests with narrow scoped overrides.
  - *ESTree/TS-ESTree cases*: unwrap nested `TSParenthesizedType` and `Promise<T>`/`PromiseLike<T>`; flag `TSNullKeyword`, `TSUndefinedKeyword`, and unions containing either; on `ReturnStatement` and concise `ArrowFunctionExpression`, unwrap `ParenthesizedExpression`, `TSAsExpression`, and `TSSatisfiesExpression`, and recurse into `ConditionalExpression`, both sides of `&&`, and the right-hand side of `??` and `||`.

## 2. Persistence Isolation (`no-inline-sql-outside-repository`)

Keep all SQL and raw database queries inside repository or persistence modules by scoping the exemption strictly to the persistence directory (for example, `src/db/**`, `src/Repository/**`, or a dedicated storage crate).

**Cases to cover:**
- Match calls to every query API used by the repository's database driver or ORM (for example, `.query(...)`, `.prepare(...)`, `.exec(...)`, `DB::select(...)`, or `sqlx::query*`).
- Extract static string prefixes across literals, template strings, and concatenations.
- Match SQL keywords after optional whitespace and SQL comments (`-- ...`, `/* ... */`), for example `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, `WITH`, `CREATE`, `ALTER`, `DROP`, `PRAGMA`.

## 3. Single Outbound Client Wrapper (`no-raw-outbound-client`)

Force internal or managed outbound requests through the project's central client wrapper (for shared concerns such as auth, retries, timeouts, telemetry, or request signing).

**Cases to cover:**
- Match every raw transport entry point used in the host stack (for example, `fetch`, `globalThis.fetch`, `reqwest::get`, `curl_exec`, `http.DefaultClient`, or `requests.get`) targeting managed endpoints or invoked outside the wrapper.
- Disable the rule only on the wrapper module itself (verify the exact path exists). Exempt single intentional exceptions with an inline disable comment and reason instead of weakening the rule globally.

## 4. Layer and Import-Boundary Rules

Forbid domain modules from importing transport frameworks, database drivers, or privileged runtime packages, and forbid client bundles from importing server-only modules.

**Oxlint and ESLint override pitfall:**
- An override block that configures `no-restricted-imports` **replaces** the top-level `no-restricted-imports` rule for matching files instead of merging arrays.
- Repeat every global banned import inside every file override that also configures `no-restricted-imports`.
- Include every client-bundled file extension and shared module in client-isolation overrides (for example, `.ts`, `.tsx`, single-file UI components, and universal route loaders), and scope transport-layer persistence bans to server-only entrypoints and handlers.

## 5. Testing Custom Rules

Write colocated unit tests for every custom rule covering:
- Positive cases for each forbidden syntax form (including edge cases such as `Promise<(T | null)>`, `void 0`, leading SQL comments, `WITH` common table expressions, and wrapped or aliased client calls).
- Negative cases confirming valid constructs (`Option<T>`, `Result<T, E>`, non-SQL regex `.exec()`, computed member calls, wrapper internals, unmanaged external URLs) produce zero reports.
