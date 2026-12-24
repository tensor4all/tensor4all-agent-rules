# Common Workflow Rules

## Proportionate Workflow

- Work directly by default. Subagents, panels, and independent AI reviews
  require an explicit user request; different model families are not a
  mandatory gate.
- Read applicable rules once and revisit affected sections when scope changes.
  Do not reload unchanged policy files before every small edit.
- Routine fixes need a focused test and a self-review of the final diff, not a
  separate design approval. Record a short design for changes to public
  contracts, architecture, or safety-critical boundaries.
- A correction within the agreed design does not restart design approval or a
  full review. Recheck the affected behavior; reopen decisions only when scope
  or semantics change.
- If work stalls, reassess and report blockers instead of adding infrastructure
  or repeating failed delegation/review cycles.
- None of this waives required CI, human approvals, numerical correctness,
  memory safety, or data preservation.

## AI-Ready Issue Burn

Repositories that permit autonomous AI issue implementation must use a
maintainer-controlled `ai-ready` label with the description `Human-reviewed
issue authorized for autonomous AI implementation` and color `7057FF`. The
label records a human readiness decision; agents must not infer readiness from
an issue's apparent detail or apply the label during ordinary issue intake.

Maintainers may apply `ai-ready` only after human review confirms all of the
following:

- Intended and current behavior, implementation scope, and non-goals are
  explicit.
- Acceptance criteria and focused regression or verification coverage are
  precise enough for implementation without a new design decision.
- Affected packages, public APIs, dependencies, backends, devices, dtypes,
  feature flags, numerical and AD behavior, documentation, language bindings,
  cross-repository impact, and design records are identified or explicitly not
  applicable.
- Every required public-API, dependency, architecture, backend, numerical,
  provenance, compatibility, product, roadmap, and landing-order decision has
  already been accepted.
- Relevant reproduction details, source locations, references, and provenance
  constraints are present.

An AI agent may autonomously implement an open issue only while it carries the
`ai-ready` label. The issue and its linked accepted specifications are the scope
boundary. The label authorizes implementation, focused validation, and
preparation of a reviewable pull request; it does not authorize merge,
publication, release, external communication, destructive operations, scope
expansion, or bypassing human review and required CI.

If implementation exposes missing or contradictory requirements, requires a
new decision, or would expand the accepted boundary, the agent must stop the
issue burn and request maintainer clarification. A maintainer must remove
`ai-ready` until the issue is ready again.

## Work Logs And Design Records

- Keep a lightweight work log for nontrivial multi-phase changes, non-obvious
  design choices, or performance experiments. Small fixes and AI assistance
  alone do not require one; a commit or PR explanation suffices.
- Record the chosen approach and why, important alternatives, verification
  conclusions, and remaining constraints or unverified areas. Do not list
  commands run (Cargo or otherwise), files read, agent activity, or the
  chronology of edits and reviews. Mention failed attempts only when they
  explain a decision or remaining limitation.
- Keep one record per change theme. Update it when decisions, conclusions, or
  constraints change, not after every correction. Historical work logs need
  not be rewritten to match this format.
- Link detailed evidence or existing reproduction instructions only when
  needed; retain special settings essential to reproduce a result. Do not
  duplicate execution histories elsewhere to satisfy the work-log policy.
  Required validation and performance evidence remain unchanged.
- Link the work log from the PR rather than repeating it. Preserve the record
  independently of squash or non-squash merge; this policy does not choose a
  merge method. Read a linked record when reviewing the choices it explains.
- When a PR establishes or changes durable design intent, update the relevant
  `docs/design/` document in the same PR. Work logs hold session-level
  rationale; design docs hold decisions future work must follow.
- Explain a rejected finding briefly with source evidence. Add a comment or
  regression test only when a real non-obvious invariant warrants it; do not
  modify correct code to close an inaccurate report.
- Before adding an audit or repository rule, inventory nearby rules and merge,
  tighten, or relocate overlaps. Prefer one sharper general rule over many
  narrow bullets.

## Final Integration Review

For multi-phase work, the main agent checks the integrated result against the
agreed requirements before declaring completion: identify the candidate state,
relevant tests, unresolved findings, and unavailable hardware; check affected
architecture, lifecycle, numerical, performance, and documentation boundaries.
Do not create fixed reviewer roles or duplicate task-level evidence.

Review the inner loops of every changed numerical path. Look for
per-element branches, dynamic calls, allocation and coordinate decoding.
Deferring or skipping benchmarks never waives this structural check.

Multi-agent or cross-model audits are optional and only on explicit request.
Human approval and required CI remain separate requirements. Correctness
defects and required measurements without valid evidence still block
completion.

After a correction, review the delta and rerun affected checks. Unaffected
evidence need not be regenerated because the commit changed; record why it
still applies.
