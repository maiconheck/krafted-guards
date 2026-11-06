---
description: "Documentation standards for the Krafted Guards public API, README, and DocFX content"
applyTo: "src/Krafted/Krafted.Guards/**/*.cs,README.md,docfx_project/**/*.md,docfx_project/**/*.yml,docfx_project/docfx.json"
---

# Documentation standards

## Content quality

- Write documentation in clear, concise, professional English for .NET developers. Use precise and consistent terminology, natural wording, correct grammar, and complete sentences.
- Document the consumer-facing contract: purpose, appropriate use, constraints, and observable behavior. Do not merely restate identifiers or signatures, expose irrelevant implementation details, or make claims that the current code and tests do not support.
- Include every material detail needed to prevent ambiguity, but remove repetition and filler. When the documentation format and tooling allow it, keep detailed information in one canonical location and link to it instead of duplicating it; otherwise, repeat only what is necessary to keep each documented element self-contained.
- Inspect the current implementation and tests before documenting behavior. Keep XML comments, examples, the README, DocFX content, and package-facing descriptions consistent when a public contract changes.

## XML API documentation

- Document every publicly visible type and member with well-formed `///` XML comments. Every public API must have at least a meaningful `<summary>`.
- Write each summary as a concise, complete sentence ending with a period. Describe what the API does; do not repeat only its name or signature.
- Add one `<param>` for every parameter and one `<typeparam>` for every generic type parameter. Describe each parameter's role, constraints, optionality, and default behavior when relevant instead of restating its type or name.
- Use `<returns>` for every non-void method. Use `<value>` when a property's value or contract needs explanation.
- Add an `<exception>` for every exception deliberately thrown as part of the public contract, and state the exact condition that causes it. Never use empty or placeholder exception descriptions.
- Use `<paramref>` and `<typeparamref>` when referring to parameters and type parameters in prose. Use `<see cref="..."/>` for code elements, `<see href="..."/>` for external resources, and `<c>` or `<code>` only for code that has no more specific semantic tag.
- Use `<remarks>` for important supplemental behavior, constraints, or usage guidance that does not belong in the summary. Use `<example>`, `<para>`, `<list>`, and `<seealso>` only when they materially improve understanding.
- Use `<inheritdoc/>` when an inherited or implemented contract is unchanged. Do not copy inherited documentation and allow the copies to diverge.
- For partial types, avoid redundant or conflicting type-level comments because the compiler combines documentation from all declarations. Keep the authoritative type description on one declaration. For a partial member, place the authoritative documentation on its implementing declaration.
- For guard methods, document the invalid condition and null semantics explicitly. Accurately describe the deliberate exception types and triggers, custom-message behavior, captured argument expression, and fluent return value whenever they apply.
- Do not edit generated documentation or generated source files such as `Texts.Designer.cs`. Update the source or generator input instead.

## README and DocFX content

- Keep the README as a concise entry point that communicates the library's value, installation, quick start, core capabilities, and links to deeper documentation. Put detailed conceptual and API guidance in DocFX.
- Treat the root `README.md` as the canonical source for `docfx_project/index.md`, which must remain a verbatim copy. Whenever `README.md` changes, replicate the same changes in `docfx_project/index.md` and verify that both files remain identical.
- Lead with concrete user value and demonstrate it with code. Keep persuasive copy factual and verifiable; avoid hype, vague claims, and unsupported comparisons.
- Make content easy to scan with sentence-case headings, short paragraphs, focused lists, and tables only when they improve comprehension.
- Use realistic, concise examples that reflect common .NET scenarios and the current Krafted Guards API. Avoid placeholder domains such as Foo and Bar, obsolete usage, unnecessary boilerplate, and examples that conceal important behavior.
- Add a language identifier to every fenced code block. Keep snippets syntactically valid, internally consistent, and limited to the code needed to demonstrate the behavior.
- Keep the root README compatible with both GitHub and NuGet.org. Prefer portable, CommonMark-supported Markdown over raw HTML, and use absolute HTTPS URLs from NuGet.org-supported domains for images that must render on the package page.
- In DocFX content, use relative source-file links or cross-references for local content so DocFX can validate targets. Use descriptive link text and secure URLs for external resources.
- When adding, renaming, moving, or removing a DocFX page, update the applicable `toc.yml` and `docfx.json` entries in the same change.
- Do not edit generated API YAML or generated site output. Change the C# XML comments, conceptual Markdown, TOC, or DocFX configuration that produces it.
- After documentation changes, build the DocFX site and resolve warnings caused by the change, including broken links, unresolved cross-references, and invalid TOC entries.
