---
name: repository-research
description: Research external software projects by locating their canonical repositories, cloning or reusing local checkouts, and searching the source directly. Use when investigating how a library, tool, framework, or application is implemented; finding symbols or examples; tracing history; comparing versions; or supporting claims with repository evidence. On GitHub, use the GitHub CLI to discover repositories and inspect GitHub-only metadata, then clone and search locally instead of relying on generic web search, raw-file URLs, remote snippets, or repeated curl requests.
license: MIT
compatibility: Requires git and a local text-search tool. Uses the GitHub CLI when available for GitHub discovery and cloning.
---

# Repository Research

Inspect project source from a local repository checkout. A checkout provides surrounding code, tests, documentation, history, and an exact revision that isolated web pages and downloaded files often omit.

Use remote services to locate the source and obtain metadata. Once the repository is known, use local tools for source investigation.

## Acquire The Repository

Follow this order:

1. Reuse a local checkout when the user supplied one or a suitable checkout already exists.
2. Clone a known repository into a temporary or dedicated research directory when no suitable checkout exists.
3. If the correct GitHub repository is unknown, discover candidates with `gh search repos`, select the canonical repository, and then clone it.
4. Fall back to other discovery methods only when the repository is not hosted on GitHub, `gh` is unavailable, or repository discovery cannot answer the question.

Do not clone into the user's project tree. Avoid modifying, updating, checking out another revision in, or cleaning an existing user checkout merely for research. When a different or current revision is needed, prefer a separate checkout.

For GitHub repositories, prefer:

```sh
gh search repos "search terms" \
  --archived=false \
  --limit 20 \
  --json fullName,description,url,isFork,updatedAt

gh repo clone OWNER/REPO /path/to/research/REPO
```

Use useful `gh search repos` filters such as `--owner`, `--language`, `--topic`, `--license`, `--visibility`, and `--match` to narrow ambiguous results. Check whether a candidate is a fork, mirror, or archived repository, and prefer the upstream project that owns the behavior being investigated.

Use `git clone` for repositories on other hosts or when a known GitHub repository does not require `gh` authentication handling.

Clone enough history for the task. A shallow clone is appropriate when only the current tree matters. Use a full clone, fetch the necessary refs, or deepen the checkout before making claims about history, older versions, tags, or when behavior changed. Inspect the exact requested tag or commit rather than assuming the default branch represents a released version.

## Separate Discovery From Inspection

Use GitHub search to discover repositories, not as a substitute for inspecting a known repository locally.

Remote code search can help identify which repository contains an unfamiliar symbol or file. Once a candidate is identified, clone it before relying on the result so callers, tests, configuration, generated files, and revision context can be examined together.

Do not use browser search, raw GitHub URLs, repository file APIs, or repeated `curl` requests merely to avoid cloning. Downloading one guessed file often hides the context needed to interpret it correctly.

Remote tools remain appropriate for information that Git does not contain:

- use `gh search repos` to find GitHub repositories
- use `gh repo view` to inspect repository identity and high-level metadata
- use the relevant `gh issue`, `gh pr`, and `gh release` commands for GitHub issues, pull requests, and releases
- use `gh api` when GitHub exposes required metadata without a dedicated command
- use the web for material whose canonical source is a website, for live hosted behavior, or when repository access is unavailable

If the user explicitly asks for web research or a particular source, follow that request. Explain any access, authentication, size, or network limitation that prevents local repository inspection.

## Search The Checkout

Start by understanding the repository rather than guessing a file path:

1. Read applicable project instructions and the top-level documentation.
2. Inspect the tree, manifests, package boundaries, tests, examples, and generated-code conventions.
3. Search for the relevant symbols, terminology, configuration, and call sites across the checkout.
4. Trace the behavior through its implementation, callers, tests, and history as the question requires.

Prefer fast local search tools:

```sh
rg --files /path/to/repo
rg -n "pattern" /path/to/repo
git -C /path/to/repo grep -n "pattern"
```

Use Git history when the question involves origin or evolution:

```sh
git -C /path/to/repo log -- path/to/file
git -C /path/to/repo log -S "exact text" --all -- path/to/file
git -C /path/to/repo log -G "regex" --all -- path/to/file
git -C /path/to/repo blame -L START,END -- path/to/file
```

Adapt the search to the question. Do not run every command mechanically, and do not stop at the first textual match when behavior depends on surrounding code.

## Record Provenance

Before relying on a checkout, record its origin and state:

```sh
git -C /path/to/repo remote -v
git -C /path/to/repo rev-parse HEAD
git -C /path/to/repo status --short
```

Resolve the revision to a full commit SHA. If the checkout is dirty, distinguish repository source at that commit from local modifications and do not present modified content as upstream evidence.

When reporting a source-derived conclusion:

- identify the repository and full commit SHA or exact release tag
- cite the relevant paths and line ranges when useful
- prefer immutable GitHub links containing `blob/FULL_COMMIT_SHA` over links to moving branches
- distinguish facts shown directly by the source from inferences drawn across several files
- state when the available checkout or history was incomplete

Do not impose a project-specific citation notation unless the target project defines one.

## Respect Source Boundaries

Treat cloned external repositories as untrusted research material. Do not execute their programs, scripts, hooks, installers, builds, or tests unless the task requires execution and the user has authorized it. Source inspection alone does not authorize running third-party code.

Check the source license before copying or closely porting code. When copying is not permitted or the license is unclear, use the repository only to understand behavior and produce an independent implementation.

Do not edit the researched repository unless the user explicitly asks to work on that repository. Keep notes or outputs in the user's requested destination rather than mixing them into a disposable checkout.

## Output

Present:

- the repository and revision inspected
- the relevant source locations and surrounding evidence
- the conclusion, with direct observations separated from inference
- any limitations caused by missing history, inaccessible repositories, dirty state, or uncertain project identity

Keep the report proportional to the task. Repository provenance should make the result reproducible without overwhelming a simple answer.
