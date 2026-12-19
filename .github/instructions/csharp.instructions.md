---
description: "Modern, idiomatic C#/.NET, language semantics, and multi-target compatibility"
applyTo: "**/*.cs"
---

# C# engineering standards

## Conventions and modern language features

- Follow the repository's applicable `.editorconfig` settings and established C# conventions. Apply Microsoft's current C# coding conventions and .NET library design guidelines where compatible with those conventions and the supported target frameworks.
- Always write modern, idiomatic C# using the latest stable language version available within the project's configured SDK and target frameworks as the reference. Currently, this is C# 14 for net10.0. Determine the effective language version separately for each target from applicable LangVersion settings and SDK defaults.
- With the current configuration and no explicit LangVersion, net8.0 uses C# 12, net9.0 test builds use C# 13, and net10.0 uses C# 14. Recheck these facts when the SDK, target frameworks, or build properties change; the newest SDK does not make every target use its newest language version.
- When a selected language feature or .NET API is unavailable on an older target, use conditional compilation with SDK-defined target-framework symbols and provide a compatible fallback. Choose the minimum supported framework boundary, such as NET10_0_OR_GREATER for C# 14 features under the current defaults. Ensure each active branch is valid for its effective language version and available APIs.
- Keep conditional sections focused, guard target-specific imports and declarations as well as implementations, and share target-independent logic. Preserve documented contracts across branches and validate every configured target, including any intermediate target used by the tests.
- Use contemporary constructs such as pattern matching, switch expressions, target-typed construction, collection expressions, records, and primary constructors when they express the intended semantics clearly. Respect `.editorconfig` preferences and evaluate each construct's equality, initialization, capture, lifetime, and collection behavior rather than replacing syntax mechanically.
- Keep language selection reproducible. Use target-aligned defaults or an intentionally selected explicit version; do not introduce floating LangVersion=latest or preview features as a shortcut to resolve compatibility errors.

## Types, nullability, and value semantics

- Select class, record, struct, and record struct according to identity, equality, mutability, and ownership requirements. Prefer immutable value representations when appropriate; do not turn a reference type into a value type or record solely for conciseness.
- Keep value equality and GetHashCode consistent. Avoid mutable equality-defining state in dictionary keys or set elements, and use the appropriate equality comparer for the contract.
- Use generic types and constraints to express the operations a caller must support. Prefer type-safe generic APIs over object-based dispatch, casts, dynamic, or reflection when a supported direct abstraction fits the requirement.
- Honor nullable reference annotations and the documented null semantics. Establish valid null flow with checks, pattern matching, and accurate nullable attributes; use the null-forgiving operator only where the invariant is demonstrable, not to silence an unexplained warning.
- Treat nullability annotations as compile-time information. Validate required inputs at public/runtime boundaries when the contract requires it, and preserve intentionally nullable or optional inputs.
- Use pattern matching or an explicit comparer when null or equality checks must avoid an overloaded operator. Do not assume reference equality, value equality, and overloaded == have interchangeable semantics.
- Make numeric range, precision, rounding, and overflow behavior deliberate. Choose numeric types from the domain's requirements and preserve established checked/unchecked and conversion semantics.

## Collections and LINQ semantics

- Express collection requirements through a suitable contract: enumeration, count, indexing, lookup, or mutation. Do not assume an IEnumerable can be indexed, replayed, or enumerated without side effects, and do not expose a mutable backing collection as if a read-only interface made its contents immutable.
- Use LINQ for transformations and queries that remain clear and preserve intended semantics. Use an explicit loop when ordered side effects, mutation, early exit, or error handling would otherwise be hidden in a query.
- Account for deferred execution, captured variables, source mutation, and the point at which enumeration throws. Materialize deliberately when a snapshot or repeated stable access is required; keep the cost decision in the performance guidance.
- Choose First, Single, and their default-returning variants according to the contract's cardinality and absence rules. Do not replace one with another merely to suppress an exception or change how duplicates are handled.
- Specify equality and ordering comparers when the domain requires them. Preserve ordering, duplicate handling, and null semantics when changing collection types or query operators.

## Asynchrony, cancellation, and concurrency

- Use Task/Task<T> as the default return types for genuinely asynchronous operations, and use the Async suffix for asynchronous methods. Reserve async void for event handlers that require it; keep simple synchronous computations synchronous.
- Use async/await through the call chain. Avoid blocking with Result, Wait, or GetAwaiter().GetResult(), and do not discard an asynchronous operation without an explicit owner for completion, cancellation, and exceptions.
- Use a native asynchronous API for I/O-bound work. Use Task.Run for CPU offloading only when the caller's execution model needs it; do not wrap asynchronous I/O or ordinary library methods in Task.Run to make them appear asynchronous.
- Accept and propagate CancellationToken when an operation supports cooperative cancellation. Check cancellation at suitable boundaries, preserve cancellation as cancellation, and dispose cancellation registrations and linked token sources that the code owns.
- In context-independent library internals, use ConfigureAwait(false) where appropriate. Preserve required synchronization-context behavior in UI, callback, and other context-dependent code.
- When starting independent asynchronous operations together, observe every operation's completion and failure, and define cancellation and partial-failure behavior. Keep the concurrency limit and resource-cost decisions in the performance guidance.
- Treat shared mutable state as requiring a synchronization design. Use an appropriate dedicated lock or asynchronous synchronization primitive, never hold a monitor across await, and avoid locking this, publicly accessible objects, strings, or Type objects.

## Exceptions and resource ownership

- Use the most appropriate existing exception type for a violated contract and preserve useful parameter information. Prefer supported validation primitives where their behavior matches the required contract; preserve Krafted's exception factory and guard conventions when working inside the library.
- Catch exceptions only to recover, translate at an appropriate boundary, or add necessary context. Preserve the stack with throw; when rethrowing in a catch block, and preserve the original exception as the cause when translating it.
- Keep failed operations from leaving partially updated observable state. Do not hide a failure by returning null, an empty result, or another success-shaped value unless the public contract explicitly defines that outcome.
- Dispose owned resources deterministically with using or await using as appropriate. Distinguish ownership from borrowing, do not dispose dependencies owned by callers or a container, and follow the documented dispose patterns when implementing IDisposable or IAsyncDisposable.

## Text, culture, and diagnostics

- Make string comparison rules explicit. Use Ordinal or OrdinalIgnoreCase for non-linguistic identifiers and protocol-like values; use an appropriate culture for linguistic operations, and keep comparer semantics consistent across equality, ordering, and collections.
- Specify the intended culture and format when parsing or formatting dates and numbers. Use invariant representations for machine-readable interchange when required, and preserve documented regional and user-facing behavior.
- Use Regex only when its pattern semantics fit the task. Treat patterns as trusted code, escape literal text incorporated into a pattern, and apply an appropriate timeout for unconstrained input. Preserve the repository's regex factory and existing public timeout/failure behavior.
- Resolve the cause of compiler, analyzer, and nullable warnings. Do not weaken configuration, add broad suppressions, or use null-forgiving expressions to conceal an unaddressed defect.
