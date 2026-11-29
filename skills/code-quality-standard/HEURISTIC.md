# Branch-Collapsing Heuristic and Functional Guidance

Measure collapsible branching before adding abstractions. Apply a functional or algebraic pattern only when the codebase's measured Recoverable Cognitive Complexity (`ΔCC`) clears the cost gate.

## 1. Measure Recoverable Cognitive Complexity (`ΔCC`)

Scan every non-test source file with an AST parser for the host language (for example, TypeScript Compiler API, Rust `syn`, PHP `nikic/php-parser`, Python `ast`, Go `go/ast`, or tree-sitter) and classify each conditional branch (`if`, `else if`, ternary, `match`/`switch` arm, `catch`, short-circuit guard):

| Class | Name | What it matches |
| --- | --- | --- |
| `B_plumb` | Plumbing | Repeated `Result` early-return propagation in languages without native propagation syntax (`if (!res.ok) return res`, `if ($res->isErr()) return $res`), `Option`-to-`Result` conversions, and `Option` default or map branches. |
| `B_state` | Correlated-state guards | Repeated null or boolean guards (`if (!state.token)`, `if (a !== null && b !== null)`) caused by storing coupled state in separate mutable fields. |
| `B_dispatch` | Closed-tag dispatch | `if / else if` chains over a closed enum or literal tag replaceable by an exhaustive map, `match`, or `switch`. |
| `B_effect` | Effect-boundary boilerplate | Duplicated `try/catch`, status-to-error translation, payload decoding and validation, or best-effort resource cleanup shells. |
| `B_domain` | Essential domain logic | Genuine business rules, input validation, and edge-case checks. Leave untouched. |

Compute per file and across the codebase:
- Collapsible branches: `B_col = B_plumb + B_state + B_dispatch + B_effect`.
- Recoverable Cognitive Complexity: `ΔCC = sum(1 + nesting_depth)` over every branch in `B_col`.
- Rank files and classes by `ΔCC` descending to find the highest-leverage targets.

## 2. Abstraction Cost Gate

Introduce a helper, combinator, or state union only when it clears the cost gate:
- **Use native language syntax first**: when the language collapses a class natively (such as Rust `?` and `Option::ok_or`, or Swift optional chaining and typed `throws`) or treats explicit checks as the core idiom (such as Go `if err != nil`), keep the native construct instead of introducing wrappers and focus measurement on `B_state`, `B_dispatch`, and `B_effect`.
- **Cross-module combinator**: collapses `>= 5` call sites across the codebase.
- **Per-function generator or monadic pipeline**: apply only to functions with `>= 2` fallible steps; keep a direct `if (!result.ok) return result;` for single-step functions.
- **Module-local helper or state machine**: eliminates `>= 10 ΔCC` (or removes a class of illegal states) inside one cohesive module.
- **Heavy abstraction frameworks** (for example, `Effect`, `fp-ts`, monad-transformer stacks, or heavy pipeline libraries): skip unless measured `ΔCC` and concurrency requirements exceed the footprint, onboarding, and tooling cost.

Never pass an `await`, I/O call, or side-effecting expression as an eager fallback argument to `unwrapOr` or `mapOr`. Use a lazy closure (`unwrap_or_else` / `() => ...`) or a branch when evaluation has cost or side effects.

## 3. Standard Patterns as Guidance

Select the cleanest idiomatic pattern for each class that dominates the codebase's measured `ΔCC`. Treat the patterns and snippets below as high-leverage guidance, not an exhaustive catalog:

### Plain-Data Primitives and Small Combinators (`B_plumb`)

Use native absence and error types where the language provides them (Rust `std::option::Option` and `std::result::Result` with `?`, `ok_or`, `map_or`, `unwrap_or_else`; Swift `Optional`/`Result`; Go `(T, bool)` and `(T, error)`). In languages without built-in algebraic types (TypeScript, PHP, Python), keep `Option` and `Result` as minimal plain readonly data or value objects rather than heavy fluent wrapper classes; plain data preserves reactive proxies, serialization across workers and inter-process communication, structural assertions, and tree-shaking.

Add only the standalone functions that clear the cost gate. Illustrative TypeScript reference:
- **Generator `do`-notation (`runResult` + `unwrap`)** for functions with `>= 2` fallible `Result` steps (in PHP/Python, use an equivalent helper or `andThen` chain only when `>= 2` steps repeat across `>= 5` sites):
  ```ts
  export function* unwrap<TValue, TError>(
    result: Result<TValue, TError>,
  ): Generator<Result<never, TError>, TValue> {
    if (result.ok) return result.value;
    yield result;
    throw new Error('unwrap must be driven by runResult');
  }

  export const runResult = async <TValue, TError>(
    body: () => AsyncGenerator<Result<never, TError>, Result<TValue, TError>>,
  ): Promise<Result<TValue, TError>> => {
    const generator = body();
    const first = await generator.next();
    if (first.done === true) return first.value;
    let closed = await generator.return(first.value);
    while (closed.done !== true) {
      closed = await generator.return(first.value);
    }
    return first.value;
  };
  ```
- **`okOr`** (and a domain-error wrapper when one error type dominates) for `Option` to `Result` conversion:
  ```ts
  export const okOr = <TValue, TError>(option: Option<TValue>, error: TError): Result<TValue, TError> =>
    option.some ? ok(option.value) : err(error);
  ```
- **`unwrapOr` and `mapOr`** for value extraction and projection:
  ```ts
  export const unwrapOr = <TValue, TFallback>(option: Option<TValue>, fallback: TFallback): TValue | TFallback =>
    option.some ? option.value : fallback;

  export const mapOr = <TValue, TFallback, TOutput>(
    option: Option<TValue>,
    fallback: TFallback,
    map: (value: TValue) => TOutput,
  ): TFallback | TOutput => (option.some ? map(option.value) : fallback);
  ```

### Algebraic State Machines (`B_state`)

Collapse correlated mutable fields (such as connection handle, retry timer, status, failure flag, and sync flag; or session token, version, loading flag, and error state) into one tagged enum, sealed class hierarchy, or discriminated union where each variant holds only the fields valid in that phase. Store sub-state (such as save status) inside the phase where it is valid, expose explicit transition methods, and derive read-only facade accessors for callers. Re-verify the active phase after every `await` or yield point before mutating state or reading phase-scoped fields.

### Exhaustive Dispatch Tables (`B_dispatch`)

Replace closed-tag `if / else if` chains with exhaustive `match` expressions (Rust, PHP 8+), exhaustive `switch` statements, or lookup tables keyed by the closed union type (not `string` or `number`) so adding a variant fails compilation wherever dispatch is missing.

### Effect-Boundary Helpers (`B_effect`)

Keep domain logic pure (Functional Core) and push I/O error handling to thin boundary helpers (Imperative Shell):
- Network, database, or RPC boundary: one error-mapping wrapper (`tryEffect`) plus a typed response decoder (`parsePayload(raw, guard, fallback)`).
- Resource-iteration boundary: one `forEachHandle` or `ignoreClosed` helper around best-effort send, flush, or close loops.
