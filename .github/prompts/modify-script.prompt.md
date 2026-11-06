# Modify a script

Modify the current target script according to the latest requirements, corrections, and clarifications in the request. Resolve the exact file and intended change from the available context; ask a focused question if a material ambiguity remains.

1. Read the entire current script, relevant callers/workflows, and [repository instructions](../copilot-instructions.md). Work from the latest file, preserving unrelated user changes and behavior.
2. Identify affected statements and the change's actual scope. Reassess unchanged statements whose safety or behavior is affected by the modification.
3. Validate every new or changed command, API, option, expression, quoting rule, path assumption, execution context, side effect, and privilege requirement against current official documentation.
4. Correct obsolete, incomplete, unsupported, or unsafe usage rather than preserving it solely because it was supplied. Explain material corrections and surface necessary changes outside the authorized scope.
5. Apply **KISS (Keep It Simple, Stupid)** by preferring supported native capabilities over custom plumbing. Keep shell syntax consistent, resolve destructive targets, apply the **Principle of Least Privilege (PoLP)**, and prevent secrets or untrusted input from becoming executable shell source or appearing in logs.
6. In PowerShell, keep readable commands on one line; use natural line breaks or splatting for longer commands instead of backtick continuation. Preserve unrelated formatting, and do not reformat untouched commands solely to apply this preference.
7. Check shell error behavior, native-command exit codes, partial failures, repeat execution, and cleanup affected by the change. Update relevant English help and comments when inputs, behavior, prerequisites, privileges, or outputs change.
8. Inspect the final diff for unintended changes. Before delivery, review each changed statement and the complete resulting script against the request and applicable rules, validate syntax, and run the safest relevant checks. Respect existing authorization and resolve any newly destructive, irreversible, or externally visible effects before executing them.

If a required change cannot be implemented with supported and sufficiently verified capabilities, explain the blocker instead of supplying an unsafe or invented executable substitute.

Finish with the changed file, exact behavioral changes and material command effects, official validation, checks actually performed, required privileges, and remaining limits. Do not repeat the entire script unless requested or claim it is safe or functional beyond the evidence obtained.
