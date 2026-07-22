---
name: backward-compatibility-policy
description: Establish or reassess a backward compatibility policy collaboratively when a project has no clear policy, its instructions do not resolve the compatibility question at hand, or current evidence suggests the policy's assumptions no longer fit the project's direction. Use before deciding whether APIs, behavior, configuration, plugins, stored data, schemas, migrations, deprecations, fallback paths, compatibility shims, or mixed-version operation must be preserved. Inspect the project, identify unresolved or outdated guarantees, recommend a policy based on evidence, and work with the user to finalize it rather than silently inventing or discarding commitments.
license: MIT
---

# Backward Compatibility Policy

Help the user make compatibility expectations explicit before implementation choices establish them accidentally.

Treat backward compatibility as a project and product decision, not a universal engineering default. Supply evidence, consequences, and a concrete recommendation; leave value judgments about supported users, acceptable breakage, and retained data to the user.

## Determine Whether A Policy Gap Exists

Read the project's instructions, release documentation, deployment assumptions, supported-version statements, migration guidance, and other relevant context.

A policy is clear enough only when it resolves the compatibility surface affected by the current work. A project may have a general policy while leaving stored data, plugins, configuration, protocols, or mixed-version deployment unspecified.

If the existing policy clearly resolves the situation and its assumptions still match the project, follow it. Do not reopen an established decision merely because another policy would also be reasonable.

Surface a policy gap when instructions are absent, conflicting, tied to an earlier project phase, or too general to determine what the current change must preserve. Do not let a compatibility shim, destructive migration, silent fallback, or breaking change become the de facto policy without discussion.

## Investigate Before Asking

Inspect enough of the project to establish:

- its lifecycle stage and current audience
- whether consumers are internal, external, or maintained together
- whether independently deployed versions must interoperate
- which persisted state exists, how valuable it is, and whether it can be recreated
- the release, versioning, deprecation, and migration practices already in use
- the cost of supporting old and new behavior simultaneously
- any contractual, ecosystem, operational, or safety commitments

Identify only the compatibility surfaces that actually matter to the project, such as:

- public APIs, libraries, protocols, commands, and user-visible behavior
- configuration files, environment variables, serialized formats, and generated artifacts
- database schemas, stored data, caches, and local development state
- plugins, extensions, integrations, and downstream consumers
- rolling deployments, clients and servers on different versions, and downgrade behavior

Do not replace repository inspection with a generic questionnaire. Ask the user only about consequential facts or preferences that cannot be discovered.

## Reassess When Project Direction Changes

An existing policy remains authoritative until the user changes it, but its underlying assumptions can become stale. While working, notice concrete evidence that the project has crossed a boundary the policy depends upon, such as:

- local or pre-production use becoming public or production use
- controlled consumers becoming external or independently maintained
- disposable state becoming valuable or difficult to recreate
- coordinated upgrades becoming independent, rolling, or mixed-version deployments
- experimental interfaces becoming documented, published, or relied upon downstream
- new release promises, ecosystem obligations, contracts, or safety requirements

Do not raise a policy review based only on hypothetical future growth. Identify the existing assumption, cite present evidence that it has changed, and explain which compatibility surfaces or guarantees are affected.

When a material shift is detected:

1. State the assumption made by the current policy.
2. Describe the project change that no longer fits that assumption.
3. Explain the practical risk of leaving the policy unchanged.
4. Recommend a specific revision and its tradeoffs.
5. Define a transition boundary, such as a release, schema version, date, or current known state.
6. Ask the user to confirm how existing commitments and states should be handled.

Do not silently apply the proposed policy or disregard the current one. If active work would make an irreversible, destructive, or externally breaking choice under a policy that appears outdated, settle the mismatch with the user first. Otherwise, continue to respect the current policy while clearly flagging the recommended review.

Treat a policy revision as prospective unless the user explicitly decides otherwise. A new policy does not erase promises already made to users or consumers. Distinguish the baseline covered by the revised guarantee from older versions, data, and interfaces, and specify any deprecation, migration, or communication needed at the transition.

## Recommend Before Asking For A Decision

Lead with the evidence and a recommended policy direction. Explain why it fits the project and what cost or risk it accepts.

Use these as decision guidance, not fixed rules:

- A controlled pre-production project whose consumers upgrade together often benefits from one canonical current-state implementation instead of speculative compatibility layers.
- A public interface or independently maintained consumer usually needs versioning, deprecation, a migration path, or an explicit breaking release.
- Valuable persisted data may need stronger protection than behavior or API compatibility.
- Components deployed independently may require an overlap window even when their source changes together.
- Requiring schema migrations does not necessarily require preserving old data. Decide migration mechanics and data-retention guarantees separately.
- When breakage is acceptable, clear diagnostics, recovery steps, and appropriate notice are usually more useful than silent fallback behavior.
- When the evidence is incomplete and the consequence is difficult to reverse, obtain the user's decision before choosing the destructive or externally breaking path.

Frame collaboration concretely:

1. Summarize the relevant project facts.
2. State the recommended policy and its rationale.
3. Identify the few decisions that remain open.
4. Explain the practical tradeoff of each choice.
5. Ask the user to confirm or correct the recommendation.

Avoid presenting a large neutral menu when the project evidence supports a recommendation. The user should make the policy decision with informed advice, not do all of the analysis unaided.

If active implementation depends on the unresolved policy, settle the decision before proceeding. Do not modify project instructions or declare the policy final until the user has agreed to it or explicitly delegated that decision.

## Decide Per Compatibility Surface

Classify each relevant surface independently. A useful policy makes clear whether it:

- must remain compatible
- may evolve through versioning, deprecation, or migration
- may break with notice or explicit recovery instructions
- receives no compatibility guarantee during the current project phase

For every protected or breakable surface, resolve the operational consequences:

- Which old states or versions must continue to work?
- For how long or across which releases?
- Is automatic migration required, or is a manual recovery step acceptable?
- Must existing data be preserved, or may it be recreated?
- Are adapters, fallback paths, or dual behavior required, permitted, or discouraged?
- What diagnostics and communication accompany an unsupported state?
- Who may authorize an exception?

Do not infer one answer for all surfaces. A project can require database migrations while allowing local data loss, preserve a public API while changing plugin internals, or support upgrades without supporting downgrades.

## Draft The Policy

Once the decisions are agreed, write concise operational rules in the project's existing voice. Prefer explicit statements that tell a contributor what to do over broad aspirations such as "preserve compatibility where possible."

Cover the relevant parts of this structure:

```markdown
## Backward Compatibility Policy

- [Current project phase, audience, and policy scope.]
- [Surfaces whose compatibility is guaranteed.]
- [Surfaces that may break and the conditions for doing so.]
- [Versioning, deprecation, and migration requirements.]
- [Data-preservation and reset or recovery requirements.]
- [Policy for shims, fallback paths, and dual behavior.]
- [Required diagnostics, notice, and recovery instructions.]
- [Exception authority and the event that should trigger policy review.]
```

Include only applicable rules. Keep unresolved assumptions outside the proposed policy so uncertainty is visible rather than encoded as vague language.

When compatibility is explicitly not guaranteed, prefer one canonical codepath, fail-fast diagnostics, and explicit recovery over unrequested bridges or silent fallbacks. When compatibility is guaranteed, treat the necessary migration or version boundary as intentional architecture rather than incidental workaround code.

Make phase-dependent policies say when they must be revisited, such as a public release, external adoption, production data retention, or introduction of independently deployed versions.

## Check That The Policy Decides Real Cases

Test the draft against a few changes relevant to the project, such as:

- removing or renaming an API or configuration field
- changing a persisted schema or serialized format
- changing a plugin or integration contract
- deploying a new server alongside an older client
- encountering state written by a previous version

For each case, the policy should determine what remains supported, whether migration or notice is required, how unsupported states fail, and what recovery is acceptable. Refine the policy if those answers remain ambiguous.

## Output

During policy discovery, provide:

- **Observed context:** Facts that affect compatibility expectations
- **Policy mismatch:** The existing assumption and contrary project evidence, when reassessing a policy
- **Recommendation:** The proposed posture and why it fits
- **Transition boundary:** When a revised policy begins and how existing commitments are handled, when updating a policy
- **Decisions needed:** Only the unresolved choices requiring user judgment
- **Proposed policy:** The concise policy text after those choices are settled

When asked to update project instructions, change only the relevant policy section and preserve the surrounding document's scope and style.
