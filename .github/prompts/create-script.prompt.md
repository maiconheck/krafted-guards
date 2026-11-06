# Create a script

Create the script required by the current task. Establish its intended outcome, operating system, shell/version, inputs, outputs, target paths, failure behavior, and required privileges from the available context. Ask a focused question if a material requirement cannot be resolved.

1. Inspect existing automation and the [repository instructions](../copilot-instructions.md). Select the correct destination, meaningful English name, and language conventions.
2. Verify each proposed command, API, parameter, expression, path assumption, quoting rule, side effect, and privilege requirement against current official documentation. Correct inherited obsolete, incomplete, unsafe, or unsupported usage and explain material corrections.
3. Apply **KISS (Keep It Simple, Stupid)**: prefer supported native capabilities and established tools over custom plumbing. Use cohesive functions and explicit inputs; avoid deprecated APIs, undocumented hacks, and unsupported workarounds.
4. Resolve and validate operation targets. Prevent unresolved variables, wildcards, ambiguous paths, or untrusted input from broadening a destructive operation or becoming executable shell source. Apply the **Principle of Least Privilege (PoLP)** and identify any required elevation.
5. Preserve the selected shell's syntax and execution context, including working-directory and relative-path assumptions. Check native-command exit codes and relevant shell error behavior; stop or recover deliberately from partial failures.
6. Keep secrets out of source and logs. Use the platform's appropriate secret/input/environment mechanism, with shell-correct quoting, and preserve workflow security and quality gates when the script is called by GitHub Actions.
7. In PowerShell, keep a readable command on one line. For longer commands, use natural syntactic line breaks or splatting rather than backtick continuation. Follow the script's supported PowerShell version and use explicit error handling where default behavior would continue after a failure.
8. Review repeat-execution behavior, cleanup, external dependencies, prerequisites, and the handling of incomplete output. Before delivery, review the complete generated script against the request and applicable rules, validate syntax, and run the safest relevant checks; obtain authorization for destructive, irreversible, or externally visible effects outside the request's existing authorization.

Write the script into the requested repository file. Keep code, comments, help, and names in English under the repository convention. Document purpose, usage, prerequisites, parameters, outputs, side effects, and non-obvious safety constraints without narrating every statement in comments.

If a required operation cannot be implemented with supported, sufficiently verified capabilities, stop that part and explain the blocker rather than supplying an invented or unsafe executable substitute.

Finish with the file location and a concise explanation of the commands' material effects, prerequisites, privileges, validation performed, and remaining limits. Do not repeat the entire file in chat unless requested or claim execution safety beyond the established context and evidence.
