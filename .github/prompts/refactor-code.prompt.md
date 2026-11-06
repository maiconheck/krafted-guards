# Refactor code

Refactor the code identified in the current request to improve clarity, cohesion, expressiveness, testability, and maintainability while preserving its public contract and observable behavior.

Establish the target, objective, and constraints from the current request and repository evidence. Ask a focused question only if a material decision remains unresolved.

1. Read the current implementation, relevant tests, callers, and build/analyzer configuration. Work from the latest files and preserve unrelated user changes.
2. Identify concrete design problems and code smells. Distinguish them from formatting preferences already governed by `.editorconfig`.
3. Choose a supported API, existing abstraction, or established pattern when it fits the problem. Explain a material structural decision and avoid speculative extensibility.
4. For a simple local refactoring, proceed directly. For complex work, present a concise plan. Follow the repository's reviewable-stage and approval agreement for broad refactoring, keeping each stage buildable.
5. Fully resolve the identified problems within scope using the simplest coherent design. Substantial restructuring is appropriate when necessary; incidental cleanup must remain focused.
6. Preserve API compatibility, null semantics, validation order, exception/message behavior, ownership, and target-framework support unless the task explicitly requires a change. Use compatible fallbacks when adopting target-specific modern C# or .NET APIs.
7. Keep tests focused on observable contracts. Add or adjust verification where needed without rewriting tests simply to mirror a new internal structure.
8. Apply performance guidance proportionately. Measure before retaining an optimization that adds meaningful complexity, and keep unmeasured performance expectations distinct from results.
9. Inspect the final diff for unintended changes. Run focused checks while iterating and the complete applicable build/test workflow before completion; report unexecuted or failed checks explicitly.

Follow the [repository instructions](../copilot-instructions.md), [software design standards](../instructions/software-design.instructions.md), [C# standards](../instructions/csharp.instructions.md), [performance standards](../instructions/performance.instructions.md), and applicable guard, test, and documentation instructions.

Finish with a concise account of the problems resolved, concrete benefits, validation results, and remaining limits. Surface out-of-scope opportunities separately.
