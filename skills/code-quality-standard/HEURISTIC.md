# Branch-Collapsing Heuristic and Functional Guidance

Measure collapsible branching and recurring error-handling patterns before adding abstractions. Design or extend functional and algebraic helpers only from codebase evidence that clears the cost gate.

## 1. Measure Collapsible Branching and Recurring Patterns (`ΔCC`)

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
- Cluster recurring production patterns across all non-test source files in scope (including downstream consumer packages or repositories when designing shared primitives): group repeated manual branches, error-propagation chains, and hard-to-test error or cleanup paths, and record exact occurrence counts per cluster so API design follows observed codebase structure.

## 2. Abstraction Cost Gate

Introduce a helper, combinator, method, or state union only when it clears the cost gate:
- **Use native language syntax first**: when the language collapses a class natively (such as Rust `?` and `Option::ok_or`, or Swift optional chaining and typed `throws`) or treats explicit checks as the core idiom (such as Go `if err != nil`), keep the native construct instead of introducing wrappers and focus measurement on `B_state`, `B_dispatch`, and `B_effect`.
- **Cross-module combinator or method**: collapses `>= 5` production call sites (repeated manual branches or hard-to-test error paths) across the codebase.
- **Multi-step sequencing** (fluent chain, pipeline, or generator `do`-notation): apply to functions with `>= 2` fallible steps; keep a direct guard for single-step functions.
- **Module-local helper or state machine**: eliminates `>= 10 ΔCC` (or removes a class of illegal states) inside one cohesive module.
- **Heavy abstraction frameworks** (for example, `Effect`, `fp-ts`, monad-transformer stacks, or heavy pipeline libraries): skip unless measured `ΔCC` and concurrency requirements exceed the footprint, onboarding, and tooling cost.

## 3. Codebase-Fitted `Option` and `Result` Design

When adding or extending `Option`/`Result` types or helpers around them, derive both representation and operations from observed codebase evidence. Treat all examples below as illustrative starting points rather than a fixed catalog:

1. **Research the optimal minimal, high-performance representation**: Prefer minimal plain readonly data by default (monomorphic object shapes, shared singletons such as `none`, fast boolean/tag discriminants, and zero wrapper overhead). When extending an existing implementation, inspect its current representation, callers, and external-contract compatibility before proposing any representation change. Step up to a lightweight host-idiomatic alternative (such as prototype/method-backed value objects or native extensions) only when codebase research shows a clear advantage without violating serialization, reactive-proxy, or hot-path performance requirements. Keep methods on shared prototypes or static namespaces instead of attaching per-instance closures to each value. Check the constraints that matter in the host stack (illustrative axes):
   - Type narrowing, type inference, and exhaustiveness under the repository's strict compiler or type-checker settings.
   - Runtime, performance, and boundary constraints: hot-path allocation cost, serialization across workers, inter-process communication, or wire formats, reactive proxies, and exact runtime identification.
   - Test-suite expectations, such as structural deep-equality assertions against plain literals.
   - Toolchain and packaging behavior: tree-shaking, bundle or binary footprint, and unused-export or dead-code checks across shared libraries whose consumers migrate incrementally.
   - Interoperability with preserved external contracts during phased adoption.
2. **Derive operations from measured pattern clusters**: Map the recurring production pattern clusters from Section 1 directly to candidate operations (for example, chaining fallible steps, converting absence to errors, or remapping errors), letting the codebase scan determine what fits best.
3. **Gate, verify, and design safely**: Audit existing local helpers first so new operations extend rather than duplicate them. Add an operation only when it clears the Section 2 cost gate on this codebase's production files, and report the measured pattern counts and representation trade-offs justifying each decision. Evaluate costly or side-effecting fallbacks lazily through a closure or explicit branch; never pass an `await`, I/O call, or side-effecting expression as an eager fallback argument.

Illustrative minimal, high-performance shapes in TypeScript (shown only to contrast representation mechanics; research both representation and operations for the target codebase):

```ts
// Default: plain readonly data + standalone helper
export const ok = <TValue>(value: TValue): Result<TValue, never> => ({ ok: true, value });
export const err = <TError>(error: TError): Result<never, TError> => ({ ok: false, error });
export const okOr = <TValue, TError>(option: Option<TValue>, error: TError): Result<TValue, TError> =>
  option.some ? ok(option.value) : err(error);

// When research justifies fluent methods: prototype-backed value object
// Zero per-instance closures; preserves `result.ok` narrowing (prototype differs from plain literals).
class OkValue<TValue> {
  readonly ok = true as const;
  readonly value: TValue;
  constructor(value: TValue) {
    this.value = value;
  }
  map<TOutput>(fn: (value: TValue) => TOutput): OkValue<TOutput> {
    return new OkValue(fn(this.value));
  }
}
```

## 4. Structural Patterns for Remaining Branch Classes

Select the cleanest idiomatic pattern for each structural class that dominates the codebase's measured `ΔCC` (illustrative guidance):

### Algebraic State Machines (`B_state`)

Collapse correlated mutable fields (such as connection handle, retry timer, status, failure flag, and sync flag; or session token, version, loading flag, and error state) into one tagged enum, sealed class hierarchy, or discriminated union where each variant holds only the fields valid in that phase. Store sub-state (such as save status) inside the phase where it is valid, expose explicit transition methods, and derive read-only facade accessors for callers. Re-verify the active phase after every `await` or yield point before mutating state or reading phase-scoped fields.

### Exhaustive Dispatch Tables (`B_dispatch`)

Replace closed-tag `if / else if` chains with exhaustive `match` expressions (Rust, PHP 8+), exhaustive `switch` statements, or lookup tables keyed by the closed union type (not `string` or `number`) so adding a variant fails compilation wherever dispatch is missing.

### Effect-Boundary Helpers (`B_effect`)

Keep domain logic pure (Functional Core) and push recurring I/O, transport, decoding, and cleanup error handling to thin boundary helpers (Imperative Shell) derived from the codebase's own repeated effect sites (for example, an error-mapping wrapper, a typed payload decoder, or a best-effort resource-iteration helper).
