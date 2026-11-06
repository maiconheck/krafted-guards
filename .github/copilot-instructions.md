# Copilot instructions for Krafted Guards

## Project purpose

- Krafted Guards is a focused .NET guard clause library with a fluent API for argument validation and precondition enforcement.
- Preserve the NuGet package ID and namespace `Krafted.Guards`.
- Keep the library focused on guard clauses. Do not reintroduce the packages removed during the repository restructuring.

## Repository map

- `src/Krafted/Krafted.Guards/` contains the production library.
- `src/Krafted/Krafted.UnitTest/` contains the xUnit test suite.
- `src/Krafted/Krafted.slnx` is the solution entry point.
- `src/Krafted/Directory.Packages.props` centrally manages NuGet package versions.
- `docfx_project/` contains the DocFX documentation source.
- `setup/code-coverage-report.ps1` generates the local coverage report.
- The root `.editorconfig` is authoritative for deterministic code style and analyzer configuration.
- The root `global.json` defines SDK selection and roll-forward behavior.

## Working agreement

- Before proposing or implementing a repository change, inspect the relevant implementation, tests, call sites, and configuration. Use the current repository state—not assumptions or stale context—as the source of truth for existing behavior and conventions.
- Resolve a material ambiguity from repository evidence when possible. Otherwise, ask a focused question before making a decision that changes behavior, public API, compatibility, architecture, or scope.
- For simple, local, low-risk changes, proceed directly after establishing the scope. For complex, cross-cutting, or risky changes, present a concise plan before implementation. Unless the user selects Plan mode or explicitly requests a persistent plan, keep the plan in the chat and do not create planning files.
- Preserve public API compatibility unless the requested change requires a breaking change.
- Follow the root `.editorconfig` and the applicable standards under `.github/instructions/`: [software design](instructions/software-design.instructions.md) for Clean Code, principles, and patterns; [C#](instructions/csharp.instructions.md) for modern C#/.NET and multi-targeting; [performance](instructions/performance.instructions.md) for efficiency and evidence-based optimization; [guard clauses](instructions/guard-clauses.instructions.md) for Krafted API and implementation conventions; [unit tests](instructions/unit-tests.instructions.md) for testing; and [documentation](instructions/documentation.instructions.md) for XML comments, README, and DocFX.
- For each concrete problem, first determine whether the applicable guidance, existing codebase, a supported platform API, documented design pattern or principle, specialized library, or other proven engineering solution already addresses it. Use the option that best fits the current requirements and repository constraints instead of inventing an ad hoc implementation.
- Apply KISS and YAGNI: choose the simplest design that fully satisfies current requirements, and avoid abstractions, features, or extensibility justified only by hypothetical future needs.
- Do not invent commands, paths, APIs, configuration values, or conclusions. Validate current technical guidance and commands against official documentation. If validation is unavailable, state the limitation.
- Use English for all repository content and engineering artifacts you create or modify, regardless of the language used in the conversation.
- Any new production code, or any change to existing production code that affects observable behavior, must be covered by meaningful automated tests. Add or update tests as necessary.

## Change scope and refactoring

- Match the scope and depth of changes to what the task requires.
- When refactoring is not the primary objective, keep code changes focused while leaving directly affected code cleaner through small, safe, behavior-preserving improvements.
- When refactoring is the primary objective, fully address the identified design problems within the defined scope, including substantial structural changes when warranted. Surface additional opportunities outside that scope separately.
- Execute broad refactoring iteratively and incrementally through cohesive stages that can be reviewed, validated, and committed independently. Each stage must leave the repository buildable, with the validation appropriate to that stage passing. After each stage, summarize the changes and pause for approval before continuing.

## Compatibility and dependencies

- `Krafted.Guards` targets `net8.0` and `net10.0`.
- `Krafted.UnitTest` targets `net8.0`, `net9.0`, and `net10.0`. Always run `dotnet test` without `--framework`, including when running a filtered test subset, so every configured target framework is exercised.
- NuGet dependency versions are centrally managed in `src/Krafted/Directory.Packages.props`. Project-level `PackageReference` items must omit `Version` metadata.
- Keep `Krafted.Guards` free of runtime package dependencies unless a dependency is clearly justified after evaluating its benefit, compatibility, maintenance, binary footprint, and transitive impact.
- All code must compile for every target framework configured by its project, and `Krafted.Guards` must provide consistent behavior across its supported targets.

## Build and test workflow

Run the standard build and test workflow in order from the repository root:

```powershell
dotnet clean "./src/Krafted/Krafted.slnx" --configuration Release
dotnet restore "./src/Krafted/Krafted.slnx"
dotnet build "./src/Krafted/Krafted.slnx" --configuration Release --no-restore
dotnet test "./src/Krafted/Krafted.slnx" --configuration Release --no-build
```

- While iterating, run the narrowest relevant verification. Before declaring a change complete, run the complete applicable workflow above. Report each check that was executed and whether it passed or failed, and identify any applicable check that was not run.
- Use `setup/code-coverage-report.ps1` for local coverage collection and ReportGenerator report generation.
- Do not lower coverage thresholds, add coverage exclusions, suppress analyzer diagnostics, or weaken CI quality gates merely to make validation pass. Fix the underlying issue, or present a technically justified exception for approval.

## Scripts and GitHub Actions

- For script and workflow changes, verify the selected shell, command/action syntax, options, paths, execution context, side effects, and required privileges against current official documentation. Correct inherited obsolete, unsafe, or unsupported usage and explain material corrections; identify anything that remains unverified.
- Resolve and validate targets before destructive operations. Prevent unresolved variables, wildcards, or ambiguous paths from broadening the target. Use only the required privileges and permissions, and state when elevation is necessary.
- Preserve the workflow's explicitly selected shell and use that shell's quoting and environment-variable syntax. Keep PowerShell, Bash, and cmd.exe commands distinct.
- Never hardcode or log secrets, or interpolate secrets or untrusted context values into generated shell source. In GitHub Actions, pass them through appropriate action inputs or intermediate environment variables and quote their use for the selected shell.
- Pin third-party GitHub Actions to verified full-length commit SHAs unless the repository adopts a verified workflow dependency lockfile. Retain a useful version comment and preserve the established policy for GitHub-owned actions. Do not weaken workflow security controls to make a run pass.
