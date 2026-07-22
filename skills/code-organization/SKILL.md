---
name: code-organization
description: Organize and review source code around clear, evidence-backed domain boundaries. Use whenever creating, splitting, moving, or renaming modules, packages, directories, files, major types, or helpers; when repeated prefixes, vague role names, or long inventory names suggest an unresolved domain; or when assessing whether a project structure reflects real responsibilities. Preserve established project conventions and avoid speculative abstraction.
license: MIT
---

# Code Organization

Shape the code so its names and paths tell a reader what each part owns and where it belongs.

Base structural decisions on responsibilities demonstrated by the current code. Do not create abstractions for an imagined future, and do not reorganize unrelated code merely because another layout is possible.

## Read Project Context First

Inspect the relevant directory tree, neighboring code, imports, call sites, tests, and project instructions before proposing a structure. Explicit project conventions and framework requirements take precedence over the defaults in this skill.

Identify how the language and framework represent boundaries. A boundary may be a file, module, package, directory, workspace, route, or public export surface. Follow the project's established physical layout, and do not migrate between equally valid representations solely for stylistic consistency.

## Find The Real Boundary

Repeated vocabulary in types, functions, helpers, or filenames can reveal an emerging domain. Treat that repetition as evidence to investigate, not proof that a new module is required.

Before extracting a boundary, state:

- the responsibility it owns
- the data or artifacts it controls
- the operations that primarily belong to it
- the invariants it protects
- its inputs, outputs, and callers
- the tests that exercise it as a unit

A boundary should improve understanding, testing, change isolation, or call-site clarity in the current work. If its responsibility cannot yet be stated clearly, keep the code local and make the vocabulary clearer first.

Prefer this progression:

1. Keep related code close together.
2. Make the emerging domain visible through clear local names and organization.
3. Extract a module, package, or directory only when the current code demonstrates a stable responsibility.

## Give Each Domain One Home

Choose one canonical location for a domain. Avoid near-synonym modules, parallel files, or separate directories that divide one responsibility without a meaningful boundary.

Do not use repeated filename prefixes as a substitute for hierarchy. A sibling cluster such as:

```text
emitter-declarations
emitter-operators
emitter-values
```

usually means one of two things:

- `emitter` is a real domain and should provide the parent context; or
- the responsibility is still too weak to split and should remain local.

Do not automatically create a parent for every repeated prefix. Require the same evidence of ownership and cohesion as any other boundary.

## Express Ownership Through APIs

Keep implementation details behind the narrowest practical visibility or export surface. Widen access only when callers genuinely need it.

Treat facades, entry points, and re-export files as intentional API boundaries. Do not add them merely to conceal an unclear internal structure, and do not preserve multiple public paths to the same concept without a compatibility reason.

Keep a boundary's primary data, invariants, and operations together. Avoid separating code into global buckets based only on item kind when those items belong to different domains. Keep tests aligned with the boundary they verify, following the project's testing conventions.

## Let Paths Carry Context

The parent path should name the broad domain. Child names should identify their specific responsibility without repeating the parent unnecessarily.

Prefer paths that read naturally:

```text
parser/expressions
symbol-table/imports
emitter/operators
```

over paths that stutter:

```text
parser/parse-expressions
symbol-table/symbol-table-imports
emitter/emitter-operators
```

Retain repeated context when filenames are commonly seen without their path and removing it would create real ambiguity. Optimize for how the project is actually navigated, not for a naming rule in isolation.

## Name Responsibilities, Not Inventories

A filename or module name should identify what the unit owns, not list everything it currently contains. Long names joined by words such as `and` often indicate a boundary that is too flat, arbitrary, or overloaded.

When the only accurate name is a list of unrelated contents, either split the code by stable responsibilities or introduce a parent that supplies the shared context.

Treat broad machinery names such as `manager`, `handler`, `processor`, `runtime`, `executor`, `driver`, `common`, or `utils` as questions rather than automatic defects. Ask what artifact, phase, capability, input, output, or invariant the component owns. Keep the broad name when it is the precise domain term used by the project.

## Check The Result

Before finalizing an organizational change:

1. Confirm that every moved unit has one clear home.
2. Read the resulting paths aloud and remove redundant context.
3. Check that names describe stable responsibilities rather than current inventories.
4. Verify imports, exports, visibility, dependency cycles, initialization order, conditional loading or compilation, tests, build configuration, and public entry points.
5. Preserve compatibility when required, or make the migration explicit.
6. Avoid leaving forwarding files, aliases, or duplicate homes unless they serve a documented compatibility need.

## Exceptions

Generated code, metaprogramming, framework routing, externally defined layouts, migration files, public import paths, and tooling constraints may require repetition or unusual names. Follow those constraints and explain the exception when it is not obvious from the repository.

## Output

For an organization plan or review, provide:

- the structural signal you observed
- the responsibility and evidence for each proposed boundary
- what should remain local and why
- a compact before-and-after tree when files would move
- migration or compatibility consequences

When implementing the change, apply the same reasoning and validate the affected build and tests. Do not broaden the reorganization beyond the requested scope.
