---
name: elegance-review
description: Review software designs, plans, diffs, or implementations for unnecessary complexity, incoherence, performance costs, regression risk, unclear naming or documentation, and divergence from established codebase conventions. Use when asked to simplify, clean up, assess maintainability, reduce bloat, or check whether a change fits the surrounding system. Do not use as a substitute for dedicated security or production-failure analysis.
license: MIT
---

# Elegance Review

Determine whether the reviewed change is the simplest coherent solution that fits the surrounding system.

Prefer evidence from the codebase over personal taste. The goal is not minimal code at any cost; it is to reduce unnecessary complexity while preserving behavior, clarity, performance, and appropriate safeguards.

## Review Process

1. Establish the intended behavior and the scope of the change.
2. Inspect neighboring code, callers, tests, documentation, and established project patterns.
3. Identify complexity or inconsistency introduced without a corresponding benefit.
4. Check whether the change performs unnecessary work or broadens regression risk.
5. Evaluate whether names, comments, documentation, and abstractions communicate the current design clearly.
6. Recommend the smallest practical improvement that preserves required behavior and coverage.

Consider:

- abstractions with no current use beyond a simpler direct implementation
- duplicated logic, redundant wrappers, dead code, and unnecessary indirection
- changes that bypass or conflict with established module boundaries and conventions
- work performed repeatedly, eagerly, or on a hot path without need
- overly broad changes whose scope could be reduced
- tests that duplicate existing coverage without protecting distinct behavior
- names that repeat context already supplied by their module or type
- comments that restate the code, narrate history, or have become stale
- workarounds whose rationale requires a paragraph-length comment
- documentation that obscures contracts and usage with unnecessary narrative

Treat public API documentation, safety rationale, non-obvious invariants, and explanations of important tradeoffs as valuable. Do not remove context merely to make the code shorter.

Call out a workaround when its rationale requires a paragraph-length comment. Treat the need for that explanation as evidence that the implementation is carrying avoidable complexity, and explain in the review why the underlying design should be reconsidered. A long comment may explain unavoidable domain complexity, but it should not be used to rationalize avoidable implementation complexity.

Adapt the review to the project. A pattern is not a defect just because another style would also work.

## Finding Threshold

Report a finding only when you can explain:

- what is unnecessarily complex, inconsistent, costly, or unclear
- the concrete maintenance, performance, comprehension, or regression cost
- the codebase evidence supporting the assessment
- a simpler or more coherent alternative

Do not report formatter or linter territory, subjective stylistic preferences, speculative micro-optimizations, or rewrites that merely exchange one reasonable pattern for another.

## Report Format

Lead with findings, ordered by impact. Keep the report focused; omit ceremonial praise and general summaries that do not help decide what to change.

For each finding, provide:

### Concise title

- **Location:** Relevant file, component, or part of the plan
- **Concern:** What is unnecessarily complex, inconsistent, costly, or unclear
- **Cost:** Why it matters in this codebase
- **Evidence:** The surrounding pattern, behavior, measurement, or documentation supporting the finding
- **Recommendation:** The smallest practical simplification or correction

After the findings, list any unresolved assumptions or areas that could not be verified.

If no material findings meet the reporting threshold, say so directly. Do not invent findings to fill the report.

## Scope

Review and report. Do not modify the implementation unless the user explicitly asks for changes.
