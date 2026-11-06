# Review a script

Perform a complete, read-only review of the current target script. Do not edit or execute it as part of the review. Reassess the current content from the evidence rather than reusing a previous verdict.

Establish the intended outcome, operating system, shell/version, execution directory, inputs, target environment, and privileges from the script, callers, request, and [repository instructions](../copilot-instructions.md). Ask about a material unresolved detail before issuing an execution verdict.

For every relevant statement and command:

1. Verify current support, syntax, parameters, quoting, paths, shell semantics, execution context, side effects, and required privileges against official documentation.
2. Confirm resolved targets and scope, especially for destructive operations. Check that variables, wildcards, ambiguous paths, and untrusted values cannot broaden a target or inject executable code.
3. Check shell error behavior, native-command exit codes, partial failure, repeat execution, output completeness, cleanup, and external dependencies.
4. Review secret handling, the **Principle of Least Privilege (PoLP)**, elevation, and environmental assumptions. Identify actions whose consequences are not disclosed by the help or comments.
5. Check PowerShell continuation and quoting where applicable, including whitespace after a backtick. A valid existing backtick is a maintainability concern, not by itself proof that execution is unsafe.
6. Check workflow invocation, shell selection, secret inputs, action-dependency policy, and security/quality controls when the script is used by GitHub Actions.
7. Determine whether the whole script supports the stated outcome in the established context. Identify unsupported/deprecated APIs, custom plumbing with a suitable native alternative, and undocumented workarounds.

Use only non-executing syntax/static checks that are available and safe for the environment. Do not execute reviewed commands merely to establish that they work.

Report findings first, ordered by severity, with location, material effect, evidence, and recommended correction. Separate confirmed defects, maintainability suggestions, and unresolved verification limits.

Finish with one verdict: **Safe to execute**, **Not safe to execute**, or **Cannot be fully verified**. A safe verdict requires sufficient evidence for the specified context and must state prerequisites, privileges, and limits; static review alone cannot prove unobserved environment conditions. Briefly explain material command effects before a user relies on the verdict, and report exactly which checks were performed.
