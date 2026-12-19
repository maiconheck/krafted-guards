# Generate unit tests

Generate or improve tests for the type, member, behavior, or change identified in the current request. Resolve the target from repository evidence; ask a focused question only when the required contract remains materially ambiguous.

1. Read the production implementation, documented public contract, current tests, relevant callers, and test-project configuration.
2. Map **Design by Contract (DbC)** preconditions, postconditions, and invariants to the behavior owned by the target, its meaningful equivalence partitions, boundaries, decision outcomes, and optional/null semantics.
3. Follow the existing xUnit structure, **Roy Osherove's unit-test naming convention** as adapted by the guard tests, assertion helper alias, Fact/Theory choices, and **Test Double** conventions. Do not introduce production interfaces to enable test doubles.
4. Exercise relevant public entry points, including constructors and state-changing operations where applicable. Avoid assertions tied to private implementation details.
5. Apply **Single Concept per Test** and use intention-revealing data. Choose case counts from contract and algorithmic risk rather than a fixed quota; use broader representative CPF, CNPJ, or NIF datasets when warranted.
6. Verify relevant results, state, exception type, message, ParamName, ActualValue, custom-message selection, caller expression, and fluent chain behavior as the target's contract requires.
7. Apply the **FIRST** qualities from the unit-test instructions: keep setup minimal and tests deterministic and isolated. Keep **Arrange-Act-Assert (AAA)** comments conditional on structurally separate phases. Avoid redundant cases, tests of framework/other-type behavior, and assertions that cannot detect a defect.
8. Preserve production behavior while adding tests. If implementation and documentation disagree or a production defect prevents a meaningful test, report the discrepancy and resolve the intended contract before changing production code outside the request.
9. Run the relevant subset while iterating and the complete applicable build/test workflow before completion. Every dotnet test invocation, including filtered runs, must exercise all configured target frameworks without --framework.

Follow the [repository instructions](../copilot-instructions.md), [unit-test standards](../instructions/unit-tests.instructions.md), and other instructions applicable to the affected code. Keep timing benchmarks separate from unit tests.

Finish with the behaviors covered, relevant remaining gaps, and checks actually executed. Coverage percentage is supporting evidence, not proof of completeness.
