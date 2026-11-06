---
description: "Clean Code, software design principles, and context-driven patterns for C# code"
applyTo: "**/*.cs"
---

# Software design standards

## Clarity and cohesive responsibilities

- Choose precise, intention-revealing names for types, members, parameters, variables, and files. Use consistent domain vocabulary and make units, roles, and meaningful distinctions explicit.
- Make code express what it does. Reserve explanatory comments for rationale, constraints, and non-obvious behavior or trade-offs. Follow the applicable documentation and unit-test instructions for required documentation and comments.
- Keep each function focused on one well-defined operation at a consistent level of abstraction. When it mixes distinct responsibilities or separately meaningful tasks, extract those tasks into cohesive helper methods with intention-revealing names. Each helper must express a specific task that callers can understand from its name and contract without inspecting its body. An orchestration method may call several helpers while fulfilling one higher-level operation.
- Do not extract methods solely to reduce line count, or split a cohesive algorithm at arbitrary points, or introduce helpers with generic names that conceal their purpose.
- When related methods repeatedly receive the same cohesive group of parameters, encapsulate that group in a well-named parameter type and pass it explicitly to those methods. Reuse an existing suitable type where available. Apply the same approach to a single method when the parameters form a cohesive concept and grouping them clarifies the contract or centralizes related validation. Do not bundle unrelated values merely to reduce parameter count.
- Do not move inputs that vary per call into mutable instance or static fields merely to reduce the number of method parameters.
- Avoid Boolean flags that select which operation a method performs. Prefer clearly named operations or an existing domain concept when that makes the contract easier to understand.
- Apply **high cohesion**, **separation of concerns**, and the **Single Responsibility Principle**: group behavior and data that change for the same reason, and separate independently changing responsibilities. Organize files and namespaces around those boundaries.
- Judge method and class size by responsibility and cognitive load. Split a component when a coherent responsibility emerges, rather than enforcing arbitrary line limits or extracting until no further extraction is possible.

## Boundaries, dependencies, and contracts

- Minimize coupling and expose only the API needed by current consumers. Use other components through their documented APIs and rely on the behavior those APIs guarantee. Do not depend on internal data structures, undocumented ordering, or other implementation details that can change while the API contract remains valid.
- Encapsulate state, invariants, and behavior together. Let the object that owns a rule enforce it instead of duplicating that rule in callers that inspect and manipulate its internals.
- Apply **Tell, Don't Ask** and the **Law of Demeter** to behavior-rich objects: collaborate through meaningful operations and avoid navigating internal object graphs. Do not add forwarding methods merely to reduce the number of dots in ordinary DTO property access or fluent method chains.
- Apply the **Principle of Least Astonishment**: names, return values, side effects, failure behavior, and ownership should match the API's documented purpose and established conventions.
- Make required **dependencies explicit** through constructors or operation parameters. Avoid service locators, hidden I/O, and mutable global state that make an apparently valid object depend on undisclosed setup.
- Apply **Dependency Inversion** at meaningful boundaries: keep policy independent of volatile infrastructure details and use focused abstractions where production code needs isolation or interchangeable implementations.
- Introduce interfaces only when code requires isolation from volatile dependencies or interchangeable implementations. Do not consider test doubles when deciding whether to introduce an interface.
- Define interface members from the operations their consumers need. Do not include members merely because they are public on the implementing class.
- Use **Inversion of Control (IoC)** when selecting, constructing, or configuring concrete collaborators falls outside a component's responsibility. Supply those collaborators externally to avoid coupling the component to those decisions.
- Apply the **Open/Closed Principle** where current requirements justify a variation point. Isolate the varying behavior so new variants can be added without modifying stable consuming code. Do not introduce extension mechanisms for hypothetical requirements or use the principle to avoid necessary corrections to existing code.
- Apply **Interface Segregation**: give each consumer a cohesive contract it can use without depending on unrelated operations. Avoid both oversized interfaces and arbitrary interface fragmentation.
- Favor **composition over inheritance**. Use inheritance for a genuine substitutable relationship, and preserve the base contract, invariants, supported inputs, and failure behavior in derived implementations.

## Behavior and failure handling

- Apply **Command Query Separation**: queries return information without changing observable state; commands change state without returning a value. Preserve documented exceptions for fluent APIs and atomic operations that also return a result.
- Apply **defensive programming** and **fail-fast**: validate preconditions at contract boundaries and reject violations immediately.
- Preserve the contract's behavior for optional inputs.
- Do not repeat checks for conditions already guaranteed at that point.
- Handle expected user-input failures through the application's existing validation workflow. Do not use exceptions for ordinary control flow.
- Translate infrastructure or third-party exceptions at a boundary only when the caller needs a stable, meaningful abstraction. Preserve the original cause and useful diagnostics; avoid blanket wrapping, swallowed failures, or success-shaped default values.
- Make the absence of a value explicit in the contract and use the established representation. Preserve meaningful distinctions between null, empty values, and failures.
- Use **Null Object** when consumers need the same valid, neutral behavior for an absent collaborator. Do not use it to conceal missing required data or failures.

## Reuse, patterns, and evolution

- Apply **DRY**: eliminate duplicated knowledge, invariants, and algorithms that should evolve together. Consolidate genuine duplication while keeping independently evolving concepts separate even when their current code looks similar.
- Prefer a suitable supported platform API, existing repository abstraction, established library, or documented design pattern over an ad hoc reinvention. Verify that its semantics and constraints fit the actual problem.
- Apply patterns to a concrete design need and implement the smallest complete form that solves it. Do not introduce factories, strategies, layers, interfaces, or extensibility solely to demonstrate a pattern or anticipate hypothetical requirements.
- Apply **KISS** and **YAGNI** while preserving correctness and expressiveness. Prefer the fewest necessary concepts and moving parts after the required behavior and meaningful tests are satisfied.
- Investigate code smells such as misleading names, mixed abstraction levels, feature envy, duplicated rules, excessive dependencies, and temporal coupling. When a design problem is confirmed, address its underlying causes within the task's scope rather than merely polishing syntax.
- Refactor continuously through cohesive, behavior-preserving steps. Use small local improvements for incidental cleanup; when refactoring is the task, fully resolve the identified design problems within scope and follow the repository's staged-refactoring agreement.

