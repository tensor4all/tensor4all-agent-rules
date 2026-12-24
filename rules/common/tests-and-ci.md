# Common Tests And CI Rules

## Tests

- Tests follow implementation ownership: private details are tested in the
  crate/package that owns them.
- Small reference tests may materialize dense data. Long or scalable regression
  tests use comparisons that fail quickly if an accidental dense path appears.
- Approximate numerical tests report useful residuals (max absolute error,
  relative norm error).
- Do not relax tolerances, skip failing coverage, or remove checks without a
  clear reason.

## Local And Hosted Validation

- Ordinary local development and focused edit-test loops use non-release builds
  with incremental compilation enabled. Keep local checks proportional to the
  changed surface; do not require rebuilding and running the whole workspace
  before each PR.
- Local PR preparation runs formatting and focused tests for changed code,
  relevant documentation checks for documentation-only changes, and focused
  CI-helper checks for CI-only changes. Unknown paths fall back to the
  conservative code-change policy.
- Hosted CI owns comprehensive workspace tests, coverage enforcement, feature
  and backend matrices, documentation builds, hardware-dependent tests, and
  clean builds with incremental compilation disabled.
- Use release mode locally only when optimization semantics matter: benchmarks,
  performance claims, release-only failures, unsafe or optimization-sensitive
  behavior, or explicit maintainer request.
- Repository-local policy may require stricter local validation for a specific
  project or change class; the override must explain why hosted CI alone is
  insufficient.
- Default build profiles do not carry full debug information. Keep default
  local and release profiles lean; provide an opt-in profile or documented
  one-command override for debugger sessions. Line-table-only debug info
  usually suffices for backtraces. Comprehensive CI profiles strip symbols.
- When hosted CI owns a gate's measurement (coverage is canonical), the local
  pre-PR gate may be attestation-based: an explicit flag or statement that the
  changed code was reviewed for that property. The check must fail when the
  attestation is absent; silence is not attestation.
- Build directories accumulate stale artifacts from dependency and feature
  churn that no setting prevents. Repositories document a pruning mechanism
  (age-based sweep or periodic full clean); agents propose a cleanup when a
  build directory is clearly dominated by artifacts no current build uses.

## CI Total Time Budget

- The default push and pull-request pipeline is declared to stay fast. It carries one
  total wall-clock budget for the whole pipeline instead of per-test or per-job caps,
  and exceeding it fails a required gate that names the slowest jobs. Do not raise the
  budget, and do not add an individual job timeout in its place, to make a slow
  addition fit.
- Tests that need more than the default budget run from a scheduled nightly or weekly
  workflow with its own bound. Mark them as heavy in the test source and keep them
  selectable as a group, so the scheduled workflow does not need editing for every new
  heavy test.
- Example, benchmark, and other compile-only targets stay in the default pipeline only
  while they are cheap. When they stop being cheap, a compile-only job keeps them
  building on every change, and the scheduled workflow builds them.
- When a change makes an existing test far slower — a correctness fix that now keeps
  more pivots, larger ranks, or more sweeps, for example — the same change moves that
  test to the scheduled workflow or makes it fast again. A suite that quietly grows
  from minutes to an hour is a regression even while it stays green.
- A scheduled failure is invisible to pull-request authors, so the scheduled workflow
  files or updates an issue under a dedicated label for maintainers.

## Benchmarks

- Release-mode benchmarks for performance claims.
- Pin thread counts and backend configuration when comparing CPU or backend
  behavior.
- Use value-dependent `black_box` inputs and outputs; black-boxing only a
  shape, length, or rank hides wrong-but-shaped results.
- Keep setup cost separate from the measured operation, or state that setup is
  intentionally included.
- Charts with a log axis show minor ticks on that axis, so readers can tell
  small differences apart.
