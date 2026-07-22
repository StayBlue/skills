---
name: adversarial-review
description: Review software designs, plans, diffs, or implementations for concrete production failure modes involving correctness, security, concurrency, resilience, resource safety, and data integrity. Use when asked to stress-test, attack, break, or assess the operational safety of a proposed or completed change. Do not use for general style or maintainability review unless the issue creates a credible operational risk.
license: MIT
---

# Adversarial Review

Find credible ways the reviewed change could fail in production.

Prioritize concrete, actionable defects over broad warnings. A short list of well-supported findings is more valuable than an exhaustive list of possibilities.

## Review Process

1. Establish the intended behavior, affected components, trust boundaries, and important invariants.
2. Inspect the relevant implementation and surrounding context, including callers, error paths, cleanup behavior, tests, and established project patterns.
3. Trace realistic failure scenarios through the system.
4. Verify each suspected issue against the available code or documentation.
5. Report only findings with a plausible trigger and meaningful consequence.

Consider:

- concurrency hazards, race conditions, TOCTOU errors, deadlocks, unsafe shared state, and cancellation behavior
- resource leaks, unbounded work, missing cleanup, and failure during partial initialization
- injection, path traversal, authorization bypass, privilege escalation, and unsafe trust boundaries
- truncation, lossy conversion, partial writes, ordering assumptions, duplicate processing, and silent data corruption
- swallowed errors, panics or crashes, retry storms, fail-open behavior, and misleading success responses
- empty, malformed, maximum-size, and Unicode inputs
- slow or unavailable dependencies, network interruption, clock skew, disk exhaustion, and memory pressure
- undocumented assumptions that can be invalidated by configuration, deployment, or concurrent activity

Adapt the review to the system being examined. Do not mechanically enumerate checklist items that are irrelevant to the change.

## Finding Threshold

Report a finding only when you can explain:

- the condition that triggers it
- the resulting security, correctness, availability, or data-integrity impact
- the evidence supporting the conclusion
- a practical direction for resolving or containing it

Distinguish verified defects from assumptions that require confirmation. Do not present speculative concerns as established findings.

Do not report formatting preferences, subjective design disagreements, or generic best practices without a concrete failure scenario.

## Report Format

Lead with findings, ordered by severity. Use the project's severity scheme when one exists; otherwise classify findings by impact and likelihood.

For each finding, provide:

### [Severity] Concise title

- **Location:** Relevant file, component, or part of the plan
- **Trigger:** The conditions that expose the problem
- **Impact:** What fails and who or what is affected
- **Evidence:** The code path, behavior, or documentation supporting the finding
- **Recommendation:** The smallest practical direction for addressing it

After the findings, list any unresolved assumptions or areas that could not be verified.

If no concrete findings meet the reporting threshold, say so directly. Do not invent findings to fill the report.

## Scope

Review and report. Do not modify the implementation unless the user explicitly asks for fixes.
