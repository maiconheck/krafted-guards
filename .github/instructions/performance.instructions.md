---
description: "Efficient C#/.NET code and evidence-based performance optimization"
applyTo: "**/*.cs"
---

# Performance standards

## Proportionate engineering and evidence

- Write efficient code by avoiding unnecessary work, avoidable allocations, and unsuitable algorithms during normal implementation. Use straightforward supported APIs without requiring a benchmark for every ordinary coding choice.
- Before an optimization that adds complexity, changes a representation, or replaces a clear implementation, identify the relevant workload, suspected bottleneck, and expected benefit. Profile or benchmark as appropriate, establish a baseline, and compare the result under equivalent conditions.
- Evaluate the metric the workload needs: latency, throughput, allocations, retained memory, GC activity, startup, or contention. Distinguish steady-state gains from construction, initialization, and cold-start costs.
- Optimize the algorithm, data access pattern, and unnecessary repeated work before introducing low-level techniques. Check scaling across realistic small, typical, large, valid, invalid, and near-matching inputs as applicable.
- Preserve correctness, security, public API, null behavior, exceptions, and documented ordering while optimizing. Performance differences between target-specific implementations are acceptable; contract differences require an explicit task requirement.
- Keep an optimization only when its benefit justifies its complexity and maintenance cost. Report measurements with the tested runtime, framework, architecture, build configuration, workload, and important limitations; describe unmeasured benefits as expectations.

## Algorithms, collections, and LINQ

- Choose data structures by access pattern, mutation frequency, size, ordering, and comparer requirements. Consider a set or dictionary for repeated membership/lookups, but account for construction and memory costs before replacing a small linear scan.
- For an existence check, use a suitable collection property or short-circuiting operation rather than counting all matches. Use direct lookup APIs such as TryGetValue when they avoid redundant searches and preserve the required semantics.
- Avoid repeated enumeration of a deferred or expensive sequence. Combine work, use an appropriate collection contract, or materialize once when a stable snapshot is needed; account for the added memory and changed evaluation timing.
- Avoid intermediate lists, arrays, sorting, or projections that the result does not need. Use an operator matching the actual result, and keep short-circuiting where the contract permits it.
- Do not replace every LINQ query with a loop or assume a loop is always faster. In a measured hot path, inspect enumerator, iterator, delegate, and closure costs and choose the simplest implementation that achieves the required result.
- Pre-size collections when a reliable size is cheaply known. Avoid oversized speculative capacity and extra enumeration solely to discover a count.
- Consider immutable or frozen collections for data created infrequently and read repeatedly. Account for build cost, expected lookup volume, memory, comparer semantics, and target availability; do not rebuild a frozen collection on each call.

## Allocations, buffers, and caches

- Avoid unnecessary boxing, capturing closures, delegate creation, temporary objects, and defensive copies in frequently executed code. Use static lambdas or reused immutable data when they remove a real cost without changing ownership or lifetime.
- Consider Span<T>, ReadOnlySpan<T>, and span-based parsing/search APIs when they avoid materializing slices or copying buffers. Respect ref safety, ownership, and lifetime rules. Use Memory<T> or ReadOnlyMemory<T> for views that must be stored or cross asynchronous boundaries, and keep their backing storage valid until all consumers finish. These views do not transfer ownership or extend a pooled or unmanaged buffer's lifetime; copy the data when it must outlive the available storage lease.
- Use stackalloc only for small, bounded, non-escaping buffers. Avoid allocation inside loops, bound input-derived sizes, initialize every element before reading it, and provide an appropriate alternative for larger buffers.
- Introduce pooling only when allocation pressure and reuse justify it. Treat rented buffers as potentially larger than requested and uninitialized, return each buffer to the same pool exactly once in guaranteed cleanup, and stop using it after return.
- For pooled storage, handle sensitive data and retained object references explicitly. Clear sensitive content before relinquishing ownership when confidentiality requires it, and apply the appropriate pool-clearing policy; do not assume returning a buffer always erases its contents.
- Use struct, readonly struct, in, ref, unsafe code, or specialized low-level APIs only with a justified benefit and a correct ownership/copying model. Do not replace reference types or bypass safe code merely because a technique is described as faster.
- Cache only data whose repeated cost warrants retention. Define bounds or eviction where cardinality can grow, use complete keys including relevant options/culture, preserve invalidation semantics, and handle concurrent access and retained memory.

## Strings and regular expressions

- Use comparison-aware string APIs directly rather than allocating uppercase/lowercase copies solely for comparison. Preserve the intended culture and case semantics.
- For repeated text construction, select an appropriate supported mechanism such as StringBuilder when it avoids repeated copying. Keep simple concatenation or interpolation where it is clear and efficient; do not introduce a builder for every short string.
- Select regex interpretation, reuse, compilation, or source generation according to pattern stability, call frequency, startup, and target support. Source generation requires an appropriate compile-time pattern; dynamic patterns need a suitable runtime strategy. Preserve the existing Krafted regex factory boundary when changing its implementation.
- Test regex behavior and cost with representative matching, failing, and near-matching input. Control excessive backtracking with a suitable pattern, supported engine/options, and timeout; verify captures and matching semantics before changing engines, and do not treat timeout as protection against arbitrary malicious patterns.

## Asynchronous work and concurrency

- Avoid unnecessary task scheduling and unbounded fan-out. Use concurrency limits suited to CPU, memory, connection, and downstream service capacity, and measure contention and coordination overhead before adding parallelism or PLINQ.
- Prefer Task/Task<T> for ordinary asynchronous API design. Consider ValueTask only when measured allocation savings justify its usage constraints; consume it according to its documented single-consumption model, converting once to Task when shared or repeated consumption is required.
- Do not introduce asynchronous operations, parallelism, pooling, or process-wide GC settings to optimize tiny synchronous guard checks without evidence and a task requirement that justifies the resulting design change.

## Measurement and regression verification

- Use BenchmarkDotNet for repeatable microbenchmarks when appropriate, and representative profiling or end-to-end measurements for costs a microbenchmark cannot model. Run optimized Release builds without an attached debugger; include realistic setup, warmup, and consumed results so the optimizer cannot eliminate the work.
- Compare baseline and candidate on the relevant target runtimes, with the same inputs and environment. Avoid extrapolating one runtime's result to all targets, and report variability and allocation results alongside timing when material.
- Keep correctness tests separate from timing benchmarks. Verify every conditional-compilation branch through the multi-target build/test workflow; do not add wall-clock assertions to unit tests or weaken functional tests and quality gates to demonstrate a performance gain.
