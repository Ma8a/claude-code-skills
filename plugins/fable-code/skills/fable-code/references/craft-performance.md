# Craft — performance

Load for: slowness, high memory, low throughput, "make it faster". First rule: do not optimize on a hunch.

## Measure first — always

Your intuition about the bottleneck is wrong often enough that acting on it wastes effort and adds complexity for nothing. Before changing anything:

1. **Reproduce the slowness** with a representative workload and realistic data size. Performance at N=10 tells you nothing about N=1,000,000.
2. **Profile** to find where time or memory actually goes. Use the real tool, not `print(time)`: a sampling/CPU profiler (`py-spy`, `perf`, `dotnet-trace`, `pprof`, Chrome/Node profiler, JFR), a memory profiler for allocation, an APM/flame graph for services. See the language playbook.
3. **Read the profile**: rank by cumulative/self time. Optimize the top item; a 90%-of-time function made 2× faster beats a 2%-of-time function made 100× faster.
4. **Set a target.** "Fast enough" is a number (p95 < 200 ms, job < 5 min). Without one you never stop, or you stop too early.

## Big-O is about scaling, not speed

Profiling finds the hot spot; complexity tells you whether it will get worse. They answer different questions — use both.

- The classic real bug: an accidental O(n²) — a loop doing a linear lookup each iteration, or a query inside a loop (the N+1). Replace inner linear scans with a hash set/map lookup (O(1)); this single move fixes most "mysteriously slow with more data" reports.
- Constants matter at fixed N. O(n) with a huge per-item cost can lose to O(n log n) with a tiny one. Big-O picks the algorithm; the profiler tunes the constant.
- Know your data structure costs: hash map for membership/dedupe, not a list scan; the right container for the access pattern (random access vs append vs ordered). Choosing the container correctly often removes the problem before any tuning.

## Know which resource you're bound on

The fix depends entirely on the bottleneck — diagnose it before choosing a tactic:

- **I/O-bound** (DB, disk, network — the common case in real apps): reduce round trips. Batch queries, fetch in one call not N, add the missing index, cache hot reads, use connection pooling, parallelize independent I/O (async/threads — I/O parallelism helps even with a GIL). CPU tricks do nothing here.
- **CPU-bound**: reduce the work. Better algorithm, memoize repeats, hoist invariants out of loops, avoid redundant recompute, then consider parallelism across cores or vectorization.
- **Memory-bound**: shrink the working set. Stream instead of loading everything, process in chunks, use generators/iterators, pick compact representations, fix leaks (unbounded caches, listeners never removed, references that outlive use).

Confusing these wastes the most time: threading a CPU pool onto an I/O-bound service adds complexity and changes nothing.

## Caching — powerful and dangerous

Cache only after measuring that the cost is real and the data is reused. Then decide invalidation up front — a cache without an eviction/TTL story becomes a correctness bug and a memory leak. Key it precisely, bound its size, and confirm the hit rate justifies it. A wrong-but-fast answer is not an optimization.

## When NOT to optimize

- When it's fast enough against the target. Stop. Further gains cost readability for no user benefit.
- Before it's correct. A fast wrong answer is worthless; get it right, then measure.
- On cold paths — startup, admin scripts, once-a-day jobs. Optimize the hot path; leave the rest legible.
- When the win is a guess. No profile, no change. "This looks slow" is not evidence.
- Micro-optimizations (loop unrolling, exotic bit tricks) the compiler/JIT already does — you sacrifice clarity to lose a benchmark.

## Verify the win

Measure again after each change and compare to the baseline number — a benchmark before/after, not a feeling. Keep the change only if it moved the metric enough to matter; revert speedups that complicate the code for a rounding-error gain. Guard against regressions with a benchmark on the critical path where it's worth it.

## Checklist

- [ ] Reproduced with realistic data size and a target number set
- [ ] Profiled; optimizing the actual top consumer, not a guess
- [ ] Identified the bound (I/O vs CPU vs memory) and matched the tactic
- [ ] Killed accidental O(n²) / N+1 queries; right data structure for the access
- [ ] Any cache has bounds and an invalidation story
- [ ] Correctness unchanged; re-measured and confirmed the gain vs baseline
- [ ] Left cold paths legible
