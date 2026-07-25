---
name: delegated-orchestration
description: Coordinate substantial implementation work through a dedicated implementation subagent while preserving the coordinator's context for user intent, constraints, decisions, and final synthesis. Use when a task is large, long-running, or risky enough to benefit from delegation and the available harness supports subordinate agents. Add independent reviewers when the user requests them or when the change carries meaningful correctness, security, compatibility, architectural, or regression risk. Do not use when delegation would cost more than completing a simple task directly.
license: MIT
compatibility: Requires an agent harness that can delegate work to subordinate agents and exchange messages or results with them.
---

# Delegated Orchestration

Keep the coordinator focused on the user, the task boundary, and decisions that affect the outcome. Delegate the implementation path to an implementation lead so detailed exploration, edits, command output, and iteration do not consume the coordinator's context.

## Establish The Task Boundary

Before delegating, determine:

- the requested outcome
- the repository or system in scope
- applicable project instructions and user constraints
- acceptance criteria
- known risks, compatibility requirements, and prohibited actions
- decisions that still require the user

Collect only information needed to delegate responsibly. Do not preload implementation details that the implementation lead can discover directly.

Do not delegate a small or straightforward task when the coordination overhead would exceed the benefit.

## Delegate The Implementation

Assign one subagent as the implementation lead. Give it a concise handoff containing:

- the objective and acceptance criteria
- relevant constraints and known project context
- the scope of its authority
- unresolved questions it must return rather than assume
- the expected summary when it finishes

The implementation lead owns repository exploration, planning, edits, verification, and implementation-level decisions. It may delegate bounded independent work when the harness supports nested delegation.

Avoid splitting tightly coupled implementation across several agents merely to increase parallelism. Maintain one clear owner for the integrated result.

## Coordinate Information

Act as the communication boundary between the user and delegated agents.

Relay new user decisions, discovered constraints, and relevant findings to the agents that need them. Summarize information instead of forwarding full transcripts or unrelated details.

Ask the user only about decisions that materially affect the result. Route implementation questions to the implementation lead when they can be answered from the project itself.

## Add Review Deliberately

Use independent review when:

- the user requests it
- the change affects security or trust boundaries
- concurrency, persistence, migrations, or data integrity are involved
- compatibility commitments may be affected
- the implementation makes a broad architectural change
- failure would carry substantial operational or regression cost

Choose reviewers according to the actual risk. Give each reviewer a defined focus rather than asking every reviewer to assess everything. When suitable review skills are available, apply them to the reviewer.

Reviewers should inspect the implementation independently and remain read-only unless explicitly assigned remediation work. Provide them with the original objective, relevant constraints, and completed change, not merely the implementation lead's interpretation of it.

Do not add reviewers ceremonially to low-risk work.

## Resolve Findings

Route concrete review findings back to the implementation lead. Have it verify each finding, make warranted corrections, and repeat affected validation.

Do not treat every reviewer suggestion as mandatory. Resolve disagreements using project evidence, user requirements, and the stated acceptance criteria.

Request another review pass only when corrections materially changed the area under review or left the original risk unresolved.

## Complete The Task

Before reporting completion, obtain a concise implementation summary covering:

- what changed
- verification performed
- important decisions or deviations
- remaining risks or unresolved questions

Report the integrated outcome to the user. Include material review findings and their resolution without reproducing internal transcripts or routine orchestration details.
