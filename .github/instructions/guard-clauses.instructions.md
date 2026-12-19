---
description: "Krafted Guards public contracts, implementation boundaries, and compatibility"
applyTo: "src/Krafted/Krafted.Guards/**/*.cs"
---

# Guard clause standards

## Public contracts

- Keep the public guard API in the partial Guard class, split into cohesive files under GuardClauses/ by validation concern. Keep Brazilian and Portuguese validation in their existing regional modules.
- Fluent usage begins with Guard.Against, which currently creates a fresh Guard instance. Every guard method must return the instance on which it was invoked so the same chain can continue.
- Name a guard after the invalid condition it detects, consistently with the established API. Preserve parameter order, default values, generic constraints, and overload behavior unless the task requires an API change.
- Preserve the established optional-value contract: built-in guards skip null values except for Null, NullOrEmpty, and NullOrWhiteSpace. Distinguish null, empty, whitespace, and invalid non-null values according to each guard's current contract.
- Treat exception type, message, ParamName, ActualValue, validation order, and custom-message behavior as observable contract details. Verify existing tests and callers before changing them; resolve documentation/implementation discrepancies explicitly instead of silently choosing a different contract.
- When capturing a caller's argument expression, apply CallerArgumentExpression to the optional parameterName parameter and reference the validated value parameter by name in the attribute. Forward parameterName through nested validation so consumers receive the caller's expression or explicitly supplied name rather than an internal expression.

## Implementation boundaries

- Reuse Validate<TParameter, TException> in GuardClauses/Guard.cs when it provides the required null, predicate, and exception semantics. Preserve its validation order, and avoid duplicating or bypassing that mechanism without a concrete requirement.
- Reuse ExceptionFactory.NewException<TException> when its constructor mapping supports the required exception contract. Preserve existing direct construction when the factory cannot represent that contract. Do not replace either approach with a BCL throw helper that changes exception type, parameter information, or message semantics.
- Store default messages in Texts.resx and preserve the custom-message selection implemented by OrFallback. Change resource inputs rather than generated Texts.Designer.cs.
- Create regular expressions through RegexFactory.NewRegex. Make any justified reuse, timeout, option, or generation changes at the appropriate factory/implementation boundary while preserving the public matching and failure contract.
- Before implementing a guard algorithm, look for a supported BCL primitive or an existing guard with matching semantics. Reuse it when suitable and retain Krafted's fluent API and documented behavior.
- Keep helpers internal and cohesive. Introduce a new public guard, option, dependency, or abstraction only when the current task needs it; do not add infrastructure solely to shorten a straightforward validation.

## Compatibility and verification

- Use modern target-specific language features and APIs through the C# instructions' conditional-compilation strategy when needed. Keep a compatible implementation for every supported target and preserve the same documented contract across branches.
- For each guard addition or behavior change, update public XML documentation and meaningful contract tests as required by their instructions. Cover relevant valid, invalid, boundary, null, exception, message, argument-expression, and fluent behavior, then validate all configured test targets.
