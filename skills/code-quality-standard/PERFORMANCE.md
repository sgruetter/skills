# Speed-by-Design Heuristic and Performance Guidance

Fast code comes from sound data layout, I/O topology, and algorithmic complexity before micro-tuning. Separate structural drag (fix by design) from constant-factor tuning (gate on measurement).

## 1. Five Structural Performance Drag Classes

Rank performance findings by physics order of magnitude before editing code:

| Tier | Class | Typical cost | What it matches |
| --- | --- | --- | --- |
| 1 | `P_io` | 10–500 ms per trip | Sequential `await` waterfalls on independent I/O, N+1 queries or per-item RPCs, missing or non-covering database indexes, middleware cloning or teeing streaming bodies, and unnecessary periodic polling that burns idle CPU or prevents serverless or worker hibernation. |
| 2 | `P_alg` | Explodes with `n` | Nested scans (`find`, `findIndex`, `includes`, `filter` inside loops or reactive renders), repeated full sorts per item or progress tick, and `O(n)` front-shifts inside loops. |
| 3 | `P_block` | Visible p50/p99 latency and jank | Synchronous CPU work (KDFs, crypto, codecs, large serialization) blocking an async worker or UI main thread, eager cold-start imports of heavy optional features or unused locales, forced synchronous layouts inside high-frequency UI loops, holding locks across `await` or I/O, and server-rendering static pages. |
| 4 | `P_mem` | Bandwidth, GC pauses, OOM | Whole-payload buffering on large streams, broken stream backpressure, `O(k²)` buffer or string accumulation in loops, cloning whole collections on high-frequency ticks, double-encoding binary frames on binary-capable transports, and per-call regex, encoder, or formatter construction. |
| 5 | `P_work` | Linear waste and energy | Unthrottled progress or event storms triggering coarse recomputation, recomputing unchanged or disconnected work, per-request rebuilds of reusable clients or keys, background animations running while hidden, and unbounded lists or caches. |

## 2. Two-Part Decision Heuristic

### Part A: Static Structural Drag Scan (`D_perf`)

Before profiling, mechanically scan non-test source files, database schemas, and build outputs for static drag signals across the five classes:
- **I/O topology**: `await` inside loops, adjacent independent `await` expressions, queries lacking index coverage (`EXPLAIN`), unbatched multi-row writes, and stream cloning in middleware.
- **Complexity**: collection scans or sorts nested inside loops or reactive derivations, and front-removal in loops.
- **Blocking and startup**: synchronous I/O, layout reads interleaved with writes inside event or animation loops, lock guards held across async points, and largest cold-start modules or bundles.
- **Allocations**: buffer concatenation, collection cloning, or parser/regex/formatter instantiation inside hot functions or loops, and whole-body buffering on potentially large streams.

### Part B: Speed-by-Design vs. Measure-Before-Tune Gate

- **Fix by design (no micro-benchmark required)**: eliminate a Tier 1–4 structural defect whenever the replacement is simpler or equally simple (for example, collapsing sequential independent I/O into a concurrent join or single SQL query, replacing an `O(n²)` scan with a single `O(n)` map or tree index, honoring stream backpressure, sending native binary frames, or lazy-loading heavy optional modules).
- **Measure before tuning (strictly gated)**: any optimization that adds code complexity (for example, custom caches, object pools, manual batching, unsafe code, WASM or native kernels, denormalization, or custom encoding fallbacks) must clear three checks:
  1. **Baseline**: collect a profile, query plan, bundle/binary breakdown, or benchmark on a realistic workload and data size.
  2. **Threshold**: confirm the target accounts for `>= 5%` of critical-path latency, CPU, or peak memory, or breaches an explicit platform budget (such as frame time, serverless memory/CPU limit, or latency SLO).
  3. **Verification**: measure before/after improvement and add a regression check (query-count test, size budget, or benchmark) where drift is likely.

## 3. Speed-by-Design Patterns

Apply the smallest idiomatic design that removes the measured drag class (examples are non-exhaustive):
- **`P_io`**: coalesce independent I/O (`Promise.all`, `tokio::join!`, `errgroup`), batch writes and deletes (`IN (...)`, bulk APIs), use covering indexes for hot aggregations, push non-critical side effects off the critical path, stream large transfers directly to object storage rather than proxying through application workers, and prefer event-driven wakeups over periodic polling.
- **`P_alg`**: pre-index relationships into a map, set, or tree once per data change so lookups and per-row renders run in `O(1)`; replace repeated front-shifts with a cursor index or ring buffer.
- **`P_block`**: offload CPU-bound work to dedicated workers or blocking thread pools; start predictable slow work ahead of time during idle periods without mutating state; isolate heavy optional dependencies behind dynamic imports or feature flags; animate UI gestures on compositor-only transforms and commit layout once on settle; keep static pages prerendered with immutable cache headers on versioned assets.
- **`P_mem`**: stream large payloads chunk-by-chunk with real backpressure (`O(1)` memory); preallocate destination buffers when final length is known; hoist reusable encoders, regexes, formatters, and cryptographic keys; use binary framing on binary-capable transports.
- **`P_work`**: coalesce or frame-throttle high-frequency progress updates; separate fast-changing values (progress counters) from structural identity (selected item, list membership) so reactive graphs do not cascade; bound every cache, queue, and rendered list.

## 4. Ecosystem Profiling and Verification Tools

Use the strongest profiling and benchmarking tools available in the host stack (illustrative starting points, non-exhaustive):

| Ecosystem | Illustrative profiling, query, and benchmark tools (non-exhaustive) |
| --- | --- |
| TypeScript / Web | Database query plans (`EXPLAIN`, `EXPLAIN ANALYZE`, or `EXPLAIN QUERY PLAN`), bundler chunk/visualizer reports, browser Performance and Memory profilers, Vitest `bench`, Lighthouse / Web Vitals, bundle size budgets. |
| Rust | `criterion` or `divan`, `cargo-flamegraph` / `samply` / `perf`, `dhat` or `heaptrack` allocation profilers, `cargo-bloat`, `clippy::perf`. |
| PHP | Database `EXPLAIN ANALYZE`, Blackfire, SPX, Excimer, or Xdebug profiler, integration query-count assertions, OPcache preloading. |
| Python | `py-spy`, `scalene`, `cProfile`, `tracemalloc`, `pytest-benchmark`, ORM query-count assertions. |
| Go | `go test -bench -benchmem`, `pprof` (CPU, allocs, mutex, goroutines), `go tool trace`, `benchstat`. |
