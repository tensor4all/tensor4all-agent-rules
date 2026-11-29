# Rust Numerical Rules

## Correctness

- Numerical algorithms need tests for representative values, edge cases, layout
  variants, dtype variants, and error branches.
- AD rules need oracle or finite-difference coverage before being treated as
  supported mainline behavior.
- Check decompositions with reconstruction or residual tests when possible, not
  only output shapes or sorted spectra.

## Error Handling

- Public Rust library APIs prefer crate-local typed errors over unstructured
  `anyhow::Result` unless the repository explicitly allows it.
- Error messages preserve enough context for C API layers and language bindings
  to report useful diagnostics.

## FFI And Bindings

- Keep Rust, C API, and language-binding contracts synchronized.
- Do not expose low-level Rust internals through FFI to avoid adding the right
  high-level API.
- Flat-buffer order, ownership, device residency, and error semantics are
  explicit at FFI boundaries.

## Typed Errors

- Public validation APIs return crate error types, never `String` or `&str`.
- Conversions preserve the `source()` chain across crate boundaries; converting
  a typed error to `String` is permitted only for display/logging, vendor/FFI
  arguments, final serialization, or an explicit message-only external
  protocol boundary.
- Equivalent operation paths (e.g. eager and traced/symbolic) report the same
  validation kind and payload for the same known input; the detection phase
  (graph build, compile, execution) is a separate orthogonal axis, not a
  different error kind.
- Classify failures by kind, not opaque text: validation facts use a shared
  typed vocabulary for shape, rank, axis, dtype, configuration, and invalid
  arguments; unsupported operations and dtypes use an `Unsupported` category
  with a typed local source when one exists; numeric domain failures
  (singularity, non-convergence, division by zero) use a numerical-failure
  category retaining the owning crate's typed source; backend/kernel errors use
  a source-preserving wrapper; file/stream/serialization failures use an I/O
  category retaining their source; invalid runtime state uses a runtime-state
  category; impossible internal invariants remain `Internal`. None of these are
  catch-alls for known input validation.
- When a documented alternative API, explicit conversion, feature, or
  supported-value set provides one reliable remediation, append it as
  `<what failed>; <what to do>`. Do not invent a remedy when no universal next
  action exists.
- Error enums use `thiserror` (or the repository's established derive) with
  `#[source]` preservation and structured fields. Prefer typed local sources
  over string payloads for recurring cases.
## Precision Contracts

- **A type or API that promises a precision must deliver it, and a silent fallback to a lower-precision path is a contract violation, not a
  documentation item.** If `Df64`, `f128`, a compensated sum or a high-accuracy routine cannot compute a case in its own arithmetic, then **either
  implement that case or do not expose the entry point** — do not hand the caller the `f64` answer and a doc note.
- **The failure this rule exists for** (`tenferro-sci-rs#43`, 2026-11-29): `owens_t` and `voigt_profile` took a `Df64` argument and fell back to the
  `f64` kernel whenever `lo == 0`, i.e. for the general case. The values were accurate to ~1e-16, so nothing looked wrong — but a caller who chose
  `Df64` was silently given `f64`.
- **Validate the general case, not the path that happens to be exact.** The same PR's mpmath comparison reached 1e-30 only for the closed forms, which
  is exactly the subset that never took the fallback. **A validation that exercises the accurate branch proves the accurate branch and nothing else.**
- **State the error the code actually achieves, next to the routine**, and assert it in a test: a bound of "4 epsilon" in a test is a claim a reader
  can check; "high precision" in prose is not.
- **Accuracy defects are defects.** Near-singular branches that lose three digits, a finite result returned as `inf`, or an overflow boundary in the
  wrong place are bugs to fix, **not limitations to document** — document only what remains impossible because the *input* has already lost the
  information (an underflow in the caller's own arithmetic, say).
