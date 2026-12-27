# Tensor4all Agent Rules Index

## The Implementation Outranks The Documentation

The code, its tests, and the CI configuration define current behavior. When a
document, design note, guide, code comment, or bundled skill says something the
code no longer does, the code wins. Read the stale sentence as a defect to report
and fix, never as an instruction to restore what it describes.

Agents are pulled toward whatever a document asserts, so a confident paragraph
about a removed mechanism does more damage than a missing paragraph. Before you
act on any statement about behavior, confirm it against the implementation. If the
two disagree, do not edit code to satisfy the prose.

Read only the files relevant to the task: common rules first, then the
applicable workflow and language rules.

## Common

- [`common/repository.md`](common/repository.md): source of truth,
  repository-local overrides, build profiles, non-goals (`NON-GOALS.md`),
  invariant markers.
- [`common/design.md`](common/design.md): API surface, layering, dependency
  boundaries, API evolution, output-update naming, file organization.
- [`common/workflow.md`](common/workflow.md): proportionate workflow, the
  `ai-ready` label and issue burn, work logs, final integration review.
- [`common/release.md`](common/release.md): publication and release safety.
- [`common/assignment.md`](common/assignment.md): who may work on an issue —
  claiming by assignment, never taking another person's issue, re-checking the
  assignees and the open pull requests before opening a PR, and making the check
  mechanical.
- [`common/superagent.md`](common/superagent.md): patrolling and merging
  agents — dispatch only `ai-ready` (never `human-approve-required`),
  `merge:maintainer` = hands off, GPU gate status publisher
  with its per-repository authorization, publisher predicate, job-id/host
  evidence at the validated head SHA, re-read state before consequential
  actions.
- [`common/pull-requests.md`](common/pull-requests.md): `Model:` line in every
  PR, `## Verification` PR body gate (`pr-verification.yml`), hold = draft, PRs
  opened ready (drafts only for external waits).
- [`common/review.md`](common/review.md): whole-diff review by a provider absent
  from every `Model:` line (`xreview:done`) before merge, `xreview:` labels, one
  review per head: post the claim `Review in progress at <full head SHA>` before
  reading the diff, then edit it into the review and its verdict line, ending
  with the `Rules:` line (swarm verdicts also carry `Reviewed by:`).
- [`common/performance.md`](common/performance.md): performance checklist,
  parallel scaling, cache ownership, complexity budget.
- [`common/performance-evidence.md`](common/performance-evidence.md): hardware
  facts and measured coefficients, comparing with proprietary software,
  performance-gated experiment protocol.
- [`common/docs-and-tests.md`](common/docs-and-tests.md): documentation audits,
  doc-example policy (no `ignore`/`no_run`), public `Result` error-doc gate.
- [`common/tests-and-ci.md`](common/tests-and-ci.md): tests, benchmarks and their
  charts, local vs hosted validation, CI time budget.
- [`common/provenance.md`](common/provenance.md): recording third-party
  references in source, copyright for ports and translations, scientific
  credit and citation policy, permission-gated upstream bug feedback, mandatory
  AI/model disclosure on GitHub Issues and provenance for automated posts.
- [`common/agent-consumers.md`](common/agent-consumers.md): serving downstream
  users and coding agents: bundled usage skills, remedy clauses in errors,
  package-index metadata gates, verified llms.txt indexes.

## Docker

- [`docker/index.md`](docker/index.md): host file ownership, runtime UID/GID,
  writable paths, bind mounts, cleanup, and permission regression checks.
- [`docker/rootless.md`](docker/rootless.md): rootless setup, UID/GID mapping,
  daemon selection, storage, and resource limits.

## Benchmark

- [`benchmark/index.md`](benchmark/index.md): running and publishing a measurement - binding
  yourself off the measured cores, pins resolved from git, checked versus timed cells, and what a
  table may compare.

## Rust

- [`rust/index.md`](rust/index.md): entry point; MSRV policy, dependency identity
  and single-version check, unsafe boundary, unit-test organization, debug/enum
  hygiene.
- [`rust/performance.md`](rust/performance.md): allocation, slicing,
  uninitialized/scratch acquisition, compiler and cache work, build profiles.
- [`rust/kernels.md`](rust/kernels.md): linalg, run-time SIMD dispatch, GPU
  kernels, CPU parallelism (audited against the tensor4all-meta placement rules).
- [`rust/numerical.md`](rust/numerical.md): numerical correctness, AD
  validation, typed-error classification.
- [`rust/build-artifacts.md`](rust/build-artifacts.md): where Cargo and compiler
  caches put build outputs; sweeping stale `target/` trees safely.

## Julia

- [`julia/index.md`](julia/index.md): entry point.
- [`julia/performance.md`](julia/performance.md): allocation, type stability,
  tensor-network performance.
- [`julia/numerical.md`](julia/numerical.md): numerical validation and bindings.

## Loading Policy

- Before creating or editing GitHub Issues or Issue comments, load
  `common/provenance.md` and include its required authorship disclosure.

- Before opening, reviewing, holding, or merging a pull request, load
  `common/superagent.md`, `common/pull-requests.md`, and `common/review.md`.

- If the output of a rule file was cut, read the rest of the file before going
  on.

- Do not bulk-load the repository by default.
- Load common rules for any cross-repository implementation work.
- Load Docker rules for images, Compose services, or containerized build,
  test, and QA runners that share files with the host.
- Load agent-consumers rules for docs sites, packaging or release metadata,
  error messages, usage skills, or README quickstarts of a user-facing library.
- Load Rust rules for Rust crates, C API layers, backend code, or Rust docs.
- Load Julia rules for Julia packages, wrappers, examples, or docs.
- When project-local rules conflict with shared rules, follow the more specific
  project-local rule and document the reason when it affects a PR.
