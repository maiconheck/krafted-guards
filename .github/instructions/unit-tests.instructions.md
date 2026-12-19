---
description: "Unit test conventions for Krafted Guards"
applyTo: "src/Krafted/Krafted.UnitTest/**/*.cs"
---

# Unit test standards

- Use xUnit and follow the structure and naming established in the nearest relevant tests.
- Apply **Roy Osherove's unit-test naming convention** through the repository's existing `GuardAgainst<Scenario>_<Condition>_<ExpectedBehavior>` pattern.
- Use `[Fact]` for a single invariant scenario and `[Theory]` when multiple inputs verify the same behavior.
- Use the repository's assertion helper alias where applicable: `using Assert = Krafted.UnitTest.TestSupport.AssertHelper;`.
- When **Test Doubles** are appropriate, use NSubstitute, prefer substitutes for interfaces, and follow the library's [official documentation](https://nsubstitute.github.io/).
- Apply **Design by Contract (DbC)** to contract verification: test public contracts and observable behavior through every relevant public entry point, including constructors, rather than private implementation details. Include preconditions, postconditions, and invariants as applicable.
- Verify expected results and observable state changes. For stateful types, verify invariants after construction and every public operation that can change state.
- For a new or changed guard, cover the meaningful equivalence partitions, boundaries, and decision outcomes. Include valid, invalid, and null inputs as applicable.
- When a guard throws, verify the exception type and the relevant message, parameter name, and actual value. Cover both the default message and a supplied custom message when the API supports one.
- Verify fluent behavior when a change can affect the returned `Guard` instance or chain continuation.
- Optimize tests for readability, clarity, and simplicity. Express the behavior with as little incidental setup and duplication as possible, but do not extract helpers that hide intent.
- Apply **Single Concept per Test**: keep each test focused on one behavioral concept. Multiple assertions are appropriate when they jointly verify that concept.
- For **Arrange-Act-Assert (AAA)**, add `// Arrange`, `// Act`, and `// Assert` comments when the test contains three distinct statements or groups of statements, each corresponding to one phase. Omit them when the phases are not structurally separate—for example, when theory data provides the arrangement or when Act and Assert occur in the same statement, as with `Assert.Throws` or `Assert.DoesNotThrows`.
- Apply **FIRST (Fast, Independent, Repeatable, Self-Validating, Timely)**: keep tests fast, isolated, deterministic, repeatable, and self-validating. Do not depend on execution order, the file system, network, databases, wall-clock timing, or uncontrolled randomness. Add or update tests as part of the same production change, before declaring it complete.
- If a unit test requires disproportionate setup or effort, reconsider the production design and its testability.
- Use enough intention-revealing test data to exercise the behavior with appropriate confidence. Determine the number of cases from the contract's complexity, equivalence partitions, boundaries, and algorithmic risk; broader representative datasets are appropriate for validators such as CPF, CNPJ, and NIF. Prefer realistic domain values, and avoid arbitrary or repetitive cases that add neither meaningful variation nor confidence.
- Do not test framework behavior, generated or boilerplate code, trivial auto-properties, or behavior already owned and verified by another type.
- Treat line and branch coverage as evidence of exercised behavior, not as substitutes for meaningful assertions. Do not add vacuous tests solely to increase coverage.
- Run the relevant test subset while iterating. Before declaring a production-code change complete, run the complete multi-target test suite through the repository's build and test workflow.
