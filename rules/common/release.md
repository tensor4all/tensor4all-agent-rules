# Common Release Rules

## Publication And Release Safety

Registry publication is irreversible. For every publishing repository:

- Maintain a canonical, versioned publication DAG for all publishable
  packages, derived from the package dependency graph (topological order over
  cross-package normal/build dependencies). A package publishes only after
  every dependency exists on the registry at the target version.
- A publishable package must not carry a **versioned** dev-dependency on a
  package that publishes later: versioned requirements registry-resolve during
  packaging even without verification. Path-only (unversioned) dev-dependencies
  are safe for cross-layer tests because dev-dependencies are stripped from
  published manifests; a declared dev version must still match the workspace
  version.
- The publishable-package graph must not contain a publication cycle over
  versioned edges (unversioned path dev-edges cannot create one).
- An agent may publish. It prepares and validates first, and the maintainer's
  approval is required **per release**, given in the conversation for that
  release: "finish this PR", "wrap up the work" or a general release request is
  not approval to publish. When approval is not explicit, stop and report rather
  than infer it.
- **New packages are the case that needs care.** Never publish a package that is
  not already on the registry without the maintainer's approval naming that
  package; when one release contains several new packages, ask for each and
  record the approvals. An approval is stale once the package exists but the
  target version does not.
- Publishing with the maintainer at the keyboard is still allowed, and often
  preferable for a first release of a new package. A guarded handoff script is
  the way to hand publication over without retyping commands: mode 0700,
  `bash -n` clean, non-append, restart-safe, TTY required, re-runs the fail-closed
  preflight, then asks for one exact lowercase confirmation immediately before
  invoking the publish helper with the execute flag. Pin the helper and canonical
  workflow with checksums computed at generation and re-verified at run time.
  Write the script outside the release worktree when untracked files abort the
  release. Whether the agent executes or hands over is the maintainer's call;
  either way no check may be bypassed.
- Rust repositories run the shared single-version identity check in release
  preflight; see
  [`../rust/index.md`](../rust/index.md#dependency-identity-and-single-version-check).
  It is independent of registry freshness and does not replace existing stricter
  checks.
- Release-time revalidation is change-aware: classify the diff between the
  previous release and the tag (helper/workflow-only, publication-metadata
  only, semantic manifest, or source/ambiguous) and run only the lane the
  strongest change demands. Source or ambiguous changes run full validation.
- Before skipping a rerun on the strength of prior CI, verify every required
  check run for the exact release commit (per-repository canonical query, e.g.
  GitHub check-runs with `--paginate`): commit matches,
  `status == "completed"`, `conclusion == "success"`. Anything else fails
  closed and reruns the applicable tier.
