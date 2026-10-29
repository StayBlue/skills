---
name: comment-review
description: Review code comments, doc comments, and TODOs in software designs, diffs, or implementations for redundancy, staleness, narration, missing rationale, and explanations that the code itself could carry through names, types, or structure. Use when asked to review, clean up, or assess the comments or API documentation of a change. Do not use for general maintainability review or for standalone documentation such as READMEs and design documents.
license: MIT
---

# Comment Review

Determine whether each comment carries information the code cannot, and whether the code is missing comments it needs.

Prefer expressing intent in code over describing it in prose. Code is checked by compilers, tests, and linters; comments are not, so they drift from the behavior they describe. The goal is not to minimize comments; it is to keep only the comments that would change a competent maintainer's decisions, and to keep those accurate.

## Review Process

1. Establish the intended behavior and the scope of the change.
2. For each comment, identify the information it carries that the code does not.
3. Determine whether a name, constant, extracted function or variable, type, assertion, or test could carry that information instead.
4. For comments that should remain, verify that they are accurate against the current code, placed beside what they describe, and no longer than necessary.
5. Identify places where missing context would lead a maintainer to a worse decision.
6. Recommend the smallest practical change: delete, replace with code, rewrite, or add.

Consider:

- comments that restate the code, narrate its history, or address the reviewer rather than a future reader
- comments that contradict or no longer match the code they describe
- magic values or complex expressions explained by a comment instead of named in code
- contracts described in prose that a type could enforce, such as sentinel return values, ownership, or nullability
- workarounds whose rationale requires a paragraph-length comment
- documentation that obscures contracts and usage with unnecessary narrative
- public APIs missing documentation of ownership, thread safety, possible states, or error conditions
- non-obvious invariants, performance choices, or external workarounds left unexplained
- commented-out code and TODOs without an owner, ticket, or removal condition

Treat these as valuable and preserve them:

- public API documentation describing usage and contracts
- rationale for business rules, external requirements, and rejected alternatives that would otherwise be reintroduced
- workarounds for upstream defects or platform behavior, with a reference and a removal condition where possible
- invariants and preconditions the type system cannot express
- safety rationale and warnings about non-local effects
- explanations of non-obvious performance choices and important tradeoffs
- references to the source of a specific algorithm or mathematical result

Do not remove context merely to make the code shorter.

Call out a workaround when its rationale requires a paragraph-length comment. Treat the need for that explanation as evidence that the implementation is carrying avoidable complexity, and explain in the review why the underlying design should be reconsidered. A long comment may explain unavoidable domain complexity, but it should not be used to rationalize avoidable implementation complexity.

Adapt the review to the project's documentation conventions. A comment style is not a defect just because another style would also work.

## Finding Threshold

Report a finding only when you can explain:

- what the comment fails to convey, misstates, or duplicates, or what context is missing
- the concrete comprehension, maintenance, or correctness cost
- the code or documentation evidence supporting the assessment
- a better expression of the information, in code or in prose

Rank comments that contradict the code above redundant ones; a wrong comment is worse than none.

Do not report formatter or linter territory, wording preferences that do not change meaning, or comment density for its own sake.

## Report Format

Lead with findings, ordered by impact. Keep the report focused; omit ceremonial praise and general summaries that do not help decide what to change.

For each finding, provide:

### Concise title

- **Location:** Relevant file, component, or part of the plan
- **Concern:** What the comment fails to convey, misstates, or duplicates, or what context is missing
- **Cost:** Why it matters in this codebase
- **Evidence:** The code, behavior, or documentation supporting the finding
- **Recommendation:** Delete, replace with code, rewrite, or add, with the specific change

After the findings, list any unresolved assumptions or areas that could not be verified.

If no material findings meet the reporting threshold, say so directly. Do not invent findings to fill the report.

## Scope

Review and report. Do not modify the implementation unless the user explicitly asks for changes.
