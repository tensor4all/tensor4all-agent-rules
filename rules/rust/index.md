# Rust Rules Index

For Rust work, read [`../common/repository.md`](../common/repository.md),
[`../common/design.md`](../common/design.md),
[`../common/workflow.md`](../common/workflow.md),
[`../common/release.md`](../common/release.md),
[`../common/performance.md`](../common/performance.md),
[`../common/performance-evidence.md`](../common/performance-evidence.md),
[`performance.md`](performance.md), and [`kernels.md`](kernels.md). Also read [`numerical.md`](numerical.md)
when touching numerical algorithms, linear algebra, AD rules, oracle replay,
C API behavior, or language bindings. Read [`build-artifacts.md`](build-artifacts.md)
when cleaning `target/` trees, diagnosing disk usage from build outputs, setting
Cargo profile options that change artifact size, or working with a compiler
cache around Rust builds.

## Minimum Supported Rust Version

A tensor4all crate is a general-purpose library; its `rust-version` is a
promise to downstream users, not a record of the toolchain its authors use.

- Develop and run the ordinary CI jobs on the latest stable Rust, and declare
  as `rust-version` the lowest version the crate actually builds and tests on.
  Do not tie the MSRV to the latest stable or align it across crates for
  uniformity alone.
- Raise the MSRV only for a technical reason: a language or standard-library
  feature the code now uses, or a dependency whose own `rust-version` requires
  it. Name the reason in the PR and in the CHANGELOG entry.
- Every crate declares `rust-version` in `Cargo.toml` and has a CI job that
  builds and tests on exactly that version. A crate with no declared MSRV
  (for example a foundation crate such as `strided-rs`) picks one and adds
  that job.
- A crate that provides a tenferro adapter, or that tenferro depends on, keeps
  an MSRV no higher than tenferro-rs's whenever it can, so that a user of the
  stack is never forced past tenferro's own MSRV. A dependency that must go
  higher is raised with the user before it lands.

## Dependency Identity And Single-Version Check

Every managed Cargo package name reachable through active normal dependency edges in a
supported workspace configuration must resolve to one Cargo package ID, including
source identity: two versions, or the same version from two sources (crates.io
registry, git, path), are a split. Compatible SemVer ranges (`^X.Y.Z` / `X.Y`) can be
intentional and are not by themselves a defect; do not impose blanket exact pins
(`=X.Y.Z`). Keep registry freshness (whether a locked or pinned version lags
crates.io) separate from identity (whether more than one package ID resolves).

The shared check lives in `tensor4all/tensor4all-meta`: reusable workflow
`.github/workflows/single-version-check.yml`, local/in-job runner
`scripts/run-single-version-check.py`, and reviewed managed-crate inventory
`stack/owned.json`, pinned together by one full 40-character commit SHA (never a
branch or tag) with the matching inventory. See
`tensor4all-meta/docs/design/single-version-rollout.md` for invocation, waiver policy,
pin-upgrade and rollback. Consumers run it on dependency-affecting PRs (manifests,
locks, feature definitions, checker/config changes), on the default branch, and in
release preflight; retain any existing stricter repository check in parallel. A clean
upstream graph does not guarantee a clean final consumer graph, so check the consumer's
own resolved configuration.

In enforcing mode, exit `0` passes (clean or exactly matched by an active reviewed
waiver), exit `1` fails on a split (an unwaived split, expanded/shifted ID set, or
expired waiver), and exit `2` fails as inconclusive (resolution/input/lock/schema
error; never clean and never waived). A pre-existing split may be temporarily
grandfathered only by an explicitly reviewed waiver bound to repo, root,
configuration, managed name, exact version/source set, owner, reason, tracking URL,
expiry in UTC and deletion condition; never waive an extra ID, expired exception or
resolution error.

## Unsafe Code Boundary

`unsafe` is confined to FFI bindings and backend leaf code and near-absent from
algorithmic layers. Reviewers judge *where* it lives, not the raw count.

- Every `unsafe` block carries a `// SAFETY:` comment naming the validation
  site that proves it (checked precondition, caller-provided bound, or owning
  invariant). Keep unsafe next to its proof and test the boundary conditions of
  new unsafe branches.
- Graph, algorithm, and public API layers stay ~zero `unsafe`. Kernel or FFI
  calls belong behind the backend/FFI seam.
- Count production `unsafe` precisely (skip `// SAFETY:` comments, doc
  comments, string literals, tests, generated code), not with
  `grep -c unsafe`.

## Sharing Types With Non-`Sync` Fields

When a type needs to be `Sync` and a non-`Sync` field is used only through
exclusive access, consider [`std::sync::SyncView<T>`](https://doc.rust-lang.org/std/sync/struct.SyncView.html)
before adding a `Mutex` or writing an `unsafe impl Sync` solely to share the
enclosing type. For example, workers can read a plan's coefficients through
`&Plan` while only `&mut Plan` can access its non-`Sync` builder state.

- For non-`Sync` `T`, a shared borrow of `SyncView<T>` cannot access `T`.
  Keep appropriate synchronization when workers need concurrent access to
  that state. Wrapping a non-`Send` value does not make it `Send`.
- `SyncView` requires Rust 1.101. Respect the crate's MSRV. On older Rust,
  consider sharing a view of just the fields that workers need.

## Unit Test Organization

- Production source files hold production code. No inline `#[cfg(test)]` or
  `pub(crate) mod tests { ... }` blocks in normal modules unless the file is a
  genuinely tiny leaf module and the test is trivially small.
- Prefer `src/<module>/tests/*.rs` with only `#[cfg(test)] mod tests;` in the
  source file. Crate-root `tests/` is for integration tests. Do not `include!`
  test files into modules.
- Split larger extracted test suites by concern rather than one monolithic
  module, so `src/**` readers never scroll through large test blocks.
- When moving existing inline test modules out of `src/`, keep test names,
  assertions, and tolerances unchanged, and confirm the `cargo nextest list`
  count matches before and after.
- Tests follow implementation ownership: public facade crates prefer
  integration tests for user-visible behavior; private details are tested in
  the owning crate. If a crate sets `[lib] test = false`, do not add
  crate-local unit-test entrypoints; move a private helper needing direct unit
  tests into the owning internal crate.
- A fork of an upstream project keeps the upstream layout for files that came
  from upstream, inline test modules included. Only files the fork adds follow
  this rule; moving upstream tests widens the diff against upstream and makes
  every rebase harder.
- Project `AGENTS.md`, `REPOSITORY_RULES.md`, and repository templates point to
  this section rather than copying it or directing unit tests inline into
  source files.

## Debug And Enum Hygiene

- Public types implement `Debug`. Prefer `derive(Debug)` when cheap, useful,
  and not exposing unstable internals. Hand-write a summary for graph, runtime,
  cache, tensor, backend, or FFI wrapper types when derived output would
  materialize data, dump large buffers, leak representation details, or hinder
  future changes.
- Public enums that will grow use `#[non_exhaustive]` deliberately; document
  the policy per repository.
