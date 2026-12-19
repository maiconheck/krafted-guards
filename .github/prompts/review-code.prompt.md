# Review code

Perform an evidence-based, read-only review of the code, symbol, commit, or current diff identified in the request. Do not edit files. If the target cannot be determined from the available context, ask a focused question.

Read the relevant current implementation, tests, callers, and configuration before concluding. Review the complete selected scope for:

- correctness, regressions, edge cases, validation order, and incomplete behavior;
- **Design by Contract (DbC)** obligations, public API, nullability, exception, message, argument-expression, and ownership contracts;
- meaningful test assertions, relevant partitions and boundaries, and branches missed by the tests;
- **High Cohesion**, **Low Coupling**, **Encapsulation**, **Explicit Dependencies**, duplicated knowledge under **Don't Repeat Yourself (DRY)**, ad hoc solutions, and unjustified complexity;
- idiomatic modern C#, appropriate supported APIs, and valid conditional-compilation fallbacks for every configured target;
- resource leaks, race conditions, cancellation failures, unobserved tasks, and security risks where applicable;
- avoidable algorithmic work, allocation pressure, repeated enumeration, unbounded retention/concurrency, and costly regex behavior where relevant;
- unsupported or deprecated APIs, commands, configuration, and unjustified diagnostic suppression;
- documentation that contradicts or omits the selected public contract.

Follow the [repository instructions](../copilot-instructions.md), [software design standards](../instructions/software-design.instructions.md), [C# standards](../instructions/csharp.instructions.md), [performance standards](../instructions/performance.instructions.md), and other instructions applicable to the reviewed files.

Report findings first, ordered by severity. For each finding, identify the location, affected execution path, concrete impact, supporting code or authoritative evidence, and a technically sound correction. Distinguish confirmed defects from unresolved questions, risks, and unmeasured performance hypotheses. Do not turn personal style preferences into defects.

If there are no findings, state that explicitly. End with the inspected scope, checks actually performed, and remaining validation limits. Do not imply that an unexecuted build, test, benchmark, or conditional branch passed.
