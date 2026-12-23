# Common Design Rules

## Public Surface

- Keep public APIs deliberate and small. Do not expose implementation details
  because another module or package needs them.
- Public APIs are contracts: before adding or keeping a public item, ask whether
  downstream users should rely on it.
- Existing public APIs that violate current policy are migration targets, not
  patterns to copy.

## Layering

- Fix behavior at the owning abstraction. No compatibility shims, duplicated
  logic, or downstream reach-through into lower layers.
- Use repository-local helpers and established abstractions before adding new
  ones.
- If a behavior does not fit the current abstraction, refine the abstraction
  instead of patching around it.

## Dependency And Boundary Discipline

- Declare shared dependencies once at the workspace or package policy layer
  when the ecosystem supports it.
- Keep FFI, language bindings, generated docs, and tutorial code synchronized
  with the implementation they expose.
- No hidden device, backend, or dense-layout conversions across API boundaries.
  Make conversion boundaries explicit in names, docs, or code.

## API Evolution

- When a bug or requirement exposes an API design mismatch, fix the canonical
  contract, not a parallel escape hatch.
- No `try_*` compatibility escapes beside a panicking canonical API, and no
  deprecated panicking shims unless a maintainer explicitly requires a
  compatibility window (document the window and its end date).
- Prefer removing or renaming a public item over a shim under the old name;
  early-development repositories remove obsolete APIs directly.

## Output-Update Naming Principle

- Mutation semantics must be visible in the name: unsuffixed returns an owned
  result, `_mut`-style mutates in place, `_into`-style writes into a
  caller-provided output.
- An `_into`-style overwrite must not read the previous output value.
- Accumulation and destructive in-place update get their own explicit
  vocabulary. Concrete suffixes are per-repository and documented in
  repository-local rules.

## File Organization

- Keep source files small and focused, but never split solely to reduce line
  count. ~1000 lines is a soft review trigger, not a limit; one coherent
  concern may stay larger until a clear behavior, abstraction, feature, or
  ownership boundary exists.
- A split must make the code easier to reason about: parsing, plan
  computation, execution, dispatch, public API, operation families, backend
  glue, validation, cache ownership. No `part1`/`part2` splits and no tiny
  files that scatter one concept across many modules.
- Line count decides where to inspect first; responsibility, change frequency,
  public/private boundaries, and human navigation decide whether and how to
  split.
