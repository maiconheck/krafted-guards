---
description: "Clean Code, software design principles, and context-driven patterns for C# code"
applyTo: "**/*.cs"
---

# Software design standards

## Clarity and cohesive responsibilities

- Choose precise, intention-revealing names for types, members, parameters, variables, and files. Use consistent domain vocabulary and make units, roles, and meaningful distinctions explicit.
- Keep each function focused on one coherent operation and keep its steps at a consistent level of abstraction. Extract meaningful, named responsibilities when this improves understanding; avoid fragments that merely move complexity between methods.
- Keep parameter lists limited to the inputs the operation genuinely needs. Group values only when they form a meaningful concept; do not move inputs into mutable fields or invent parameter objects merely to reduce the parameter count.
- Avoid Boolean flags that select unrelated behaviors. Prefer clearly named operations or an existing domain concept when that makes the contract easier to understand.
- Apply high cohesion, separation of concerns, and the Single Responsibility Principle: group behavior and data that change for the same reason, and separate independently changing responsibilities. Organize files and namespaces around those boundaries.
- Judge method and class size by responsibility and cognitive load. Split a component when a coherent responsibility emerges, rather than enforcing arbitrary line limits or extracting until no further extraction is possible.

## Boundaries, dependencies, and contracts

- Minimize coupling and expose only the API needed by current consumers. Depend on a collaborator's documented contract rather than its representation or incidental implementation behavior.
- Encapsulate state, invariants, and behavior together. Let the object that owns a rule enforce it instead of duplicating that rule in callers that inspect and manipulate its internals.
- Apply Tell, Don't Ask and the Law of Demeter to behavior-rich objects: collaborate through meaningful operations and avoid navigating internal object graphs. Do not mechanically wrap ordinary data access or fluent APIs in forwarding methods.
- Apply the Principle of Least Astonishment: names, return values, side effects, failure behavior, and ownership should match the API's documented purpose and established conventions.
- Make required dependencies explicit through constructors or operation parameters. Avoid service locators, hidden I/O, and mutable global state that make an apparently valid object depend on undisclosed setup.
- Apply Dependency Inversion at meaningful boundaries: keep policy independent of volatile infrastructure details and use focused abstractions where they provide actual substitution, isolation, or testability. Do not create an interface for every class.
- Use Inversion of Control when construction or collaboration needs to be supplied externally. Manual dependency injection is sufficient when appropriate; IoC does not require introducing a container or framework.
- Apply the Open/Closed Principle where a current variation or extension point exists. Isolate the changing behavior behind a suitable mechanism without speculating about future variants or avoiding necessary corrections to existing code.
- Apply Interface Segregation: give each consumer a cohesive contract it can use without depending on unrelated operations. Avoid both oversized interfaces and arbitrary interface fragmentation.
- Prefer composition when inheritance would couple unrelated responsibilities. Use inheritance for a genuine substitutable relationship, and preserve the base contract, invariants, supported inputs, and failure behavior in derived implementations.

## Behavior and failure handling

- Keep queries free of unexpected observable mutation, and make commands' state changes explicit. Apply Command Query Separation where useful while preserving established fluent and atomic operations whose documented contracts combine a result with an action.
- Apply defensive programming and fail-fast checks at contract boundaries to prevent invalid object states and expose programming errors near their cause. Preserve optional-input semantics and avoid repeated checks whose preconditions are already established.
- Distinguish violated programming contracts from expected user-input failures. Use the existing validation/result workflow when failures must be collected or recovered from; do not introduce exceptions merely to drive ordinary control flow.
- Translate infrastructure or third-party exceptions at a boundary only when the caller needs a stable, meaningful abstraction. Preserve the original cause and useful diagnostics; avoid blanket wrapping, swallowed failures, or success-shaped default values.
- Make the absence of a value explicit in the contract. Use the established optional, empty-collection, or result representation where appropriate; do not change a meaningful null into an empty value or introduce a Null Object solely to eliminate null checks.

## Reuse, patterns, and evolution

- Eliminate duplicated knowledge, invariants, and algorithms that should evolve together. Consolidate genuine duplication while keeping independently evolving concepts separate even when their current code looks similar.
- Prefer a suitable supported platform API, existing repository abstraction, established library, or documented design pattern over an ad hoc reinvention. Verify that its semantics and constraints fit the actual problem.
- Apply patterns to a concrete design need and implement the smallest complete form that solves it. Do not introduce factories, strategies, layers, interfaces, or extensibility solely to demonstrate a pattern or anticipate hypothetical requirements.
- Apply KISS and YAGNI while preserving correctness and expressiveness. Prefer the fewest necessary concepts and moving parts after the required behavior and meaningful tests are satisfied.
- Identify concrete code smells such as misleading names, mixed abstraction levels, feature envy, duplicated rules, excessive dependencies, and temporal coupling. Address their causes within the task's scope instead of polishing syntax around a weak design.
- Refactor continuously through cohesive, behavior-preserving steps. Use small local improvements for incidental cleanup; when refactoring is the task, fully resolve the identified design problems within scope and follow the repository's staged-refactoring agreement.
- Make code express what it does. Reserve comments for rationale, constraints, and non-obvious trade-offs, and keep required public API documentation governed by the documentation instructions.
