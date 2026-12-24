# Common Docs And Tests Rules

## Documentation Audits

- For user-facing documentation, architecture, public API, or onboarding
  changes, prefer a source-blind documentation audit when practical: give a
  reviewer or cheap/non-frontier agent only the rendered or compiled
  documentation artifact (no source files or repository links) and ask it to
  explain the architecture, usage path, unknowns, and documentation gaps.
- Improve the docs or record follow-up issues from the findings before treating
  the documentation as complete. After updating user-facing docs, note briefly
  to the user or maintainer when this protocol is worth running.
- Stronger variant, when the question is whether the docs suffice to *use* the
  project: a source-blind build test. The doc-only agent writes a minimal
  integration from the compiled docs alone, and that code is compile-checked
  against the real project. An explain-only audit can pass while a doer is
  still blocked (missing trait or function signatures, how to construct core
  objects).

## Documentation Is Subordinate To The Implementation

- The implementation, its tests, and the CI configuration are the source of
  truth. A document that disagrees is stale by definition, however specific or
  authoritative it reads.
- Never change code to satisfy a stale document. In particular, do not restore a
  removed mechanism (an old dependency, a session style API, a feature flag, a
  backend, an adapter layer) because a design note still describes it.
- When you find a stale statement, fix it in the same change if it is in scope and
  name the code reference you used (`file:line`) in the commit or pull request so
  the correction is checkable. If it is out of scope, open an issue with that
  reference rather than leaving the prose in place.
- Treat these as high risk and verify them before acting: design documents marked
  required reading, architecture pages that assign ownership of a module, and any
  text stating which crate or package is the source of truth. Ownership drift in
  these pages silently misdirects the next change, including the next agent.
- If you cannot tell which side is current, read the tests and the CI jobs for
  that area. If they still disagree, ask before acting; do not assume the document
  is right.
- When you delete an implementation, delete or rewrite the documents that describe
  it in the same change. A removal that leaves the old description behind will be
  reverted by a later agent acting on that description.

## Examples

- User-facing examples verify behavior, not just compile.
- Shape-only, finite-only, non-empty, non-zero, or positive-rank assertions are
  weak smoke checks unless that property is the behavior being taught. Prefer
  known values, algebraic identities, reconstruction residuals, or meaningful
  structural invariants.
- Examples needing special hardware may be compile-checked separately; the docs
  must say what cannot run in ordinary CI.

## Tests

Moved to [`tests-and-ci.md`](tests-and-ci.md#tests).

## Local And Hosted Validation

Moved to [`tests-and-ci.md`](tests-and-ci.md#local-and-hosted-validation).

## CI Total Time Budget

Moved to [`tests-and-ci.md`](tests-and-ci.md#ci-total-time-budget).

## Benchmarks

Moved to [`tests-and-ci.md`](tests-and-ci.md#benchmarks).

## Doc Examples

- Every public type, trait, and function has minimal but sufficient usage
  examples in its doc comments (`/// # Examples`); `#[doc(hidden)]` items are
  exempt.
- Doc examples must NOT use `ignore` or `no_run`. Every example compiles AND
  runs as a doctest. Use `compile_fail` only for intentional compile errors. If
  an example cannot run as a doctest, refactor it until it can.
- An example demonstrates real usage. Path or assignment statements alone
  (`let _method = Type::method;`) pass the doctest gate without documenting
  anything and are not acceptable.
- When a canonical public API changes from infallible or panicking to
  `Result`-returning, update its examples, tutorials, and guides to propagate
  errors with `?` or handle the documented error explicitly. Do not preserve
  the old call shape with `unwrap()`/`expect()`. Tests may keep an intentional
  assertion boundary; an example may unwrap only a locally proven invariant
  whose proof is explicit.
- Non-trivial user-facing snippets have an executable source of truth: a
  checked example, test, or doctest rather than hand-copied Markdown code. A
  Markdown page that must contain a copied snippet gets an automated sync or
  extraction check that fails on drift. Crate READMEs with code fences need an
  executable sync mechanism (e.g. `#![doc = include_str!("../README.md")]`).
- Guide code demonstrating a workflow compiles in CI. When execution needs
  special hardware or external libraries, CI still compile-checks the example
  with the required features, and the guide documents the command that runs it
  on a configured machine.
- Examples calling backend operations bind the backend to a local variable and
  reuse it, not chain `Backend::new().op(...)` beyond a single trivial
  construction example.

## Public Result Error Documentation Gate

- Every public function, inherent method, and public-trait method returning
  `Result` documents a `# Errors` section naming the concrete variants or
  failure conditions the caller can observe; a generic "returns an error on
  failure" is insufficient.
- Documentation for traced or symbolic APIs describes validation deferred to
  compile or execution and identifies the applicable phase when that is part of
  the contract. Intentional panics use `# Panics`; deferred symbolic checks use
  `# Deferred errors`.
- `scripts/check-public-error-docs.py` audits the full Rust workspace and the
  Rust files changed by a PR and is a required CI gate. Keep it enabled without
  clippy or source-level allowlists; add the documentation at the API source.
