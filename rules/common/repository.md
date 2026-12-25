# Common Repository Rules

## Source Of Truth

- Source code, public docs, generated API references, and repository-local
  `REPOSITORY_RULES.md` have different roles. Do not duplicate detailed
  implementation facts across them.
- Keep project `AGENTS.md` short: orient the agent, tell it to read the shared
  rules with exactly this command, list repository-specific overrides:
  `gh api repos/tensor4all/tensor4all-agent-rules/contents/rules/index.md -H 'Accept: application/vnd.github.raw'`.
  Name a local clone of `tensor4all-agent-rules` next to the work only for work
  without network access, and state that if the command fails the agent stops
  and says so, with no silent fallback to another source.
- Repository-local rules override shared rules when more specific. Shared rules
  capture durable cross-project policy.

## Proportionate Workflow

Moved to [`workflow.md`](workflow.md#proportionate-workflow).

## Public Surface

Moved to [`design.md`](design.md#public-surface).

## Layering

Moved to [`design.md`](design.md#layering).

## Build Profiles

- **Every repository that runs CI defines `[profile.ci]` and its workflows use it** (`cargo test --profile ci`,
  `cargo nextest --cargo-profile ci`, or the equivalent). The stack is release-mode first: `tensor4all-rs` inherits
  `release` with `incremental = false` and `strip = "symbols"`; `tenferro-rs` inherits `test` with the same two
  settings. A repository without the profile builds its CI in the dev profile, where Rust keeps **debug info on by
  default**.
- **Why this is not style.** In the dev profile `faer_ffi` takes over an hour to compile with debug info, and the build's
  memory is real: a worker building inside a herdr pane on a shared host grew that unit to 25.9 GiB, which is what made
  `systemd-oomd` pick it as a victim and kill the session. Two workers died that way in one night.
- **When a profile inherits `release`, decide about `debug-assertions` explicitly** rather than letting it inherit. Those
  assertions are behaviour, not debug info: turning them off changes what the tests catch, and if a suite depends on them
  that has to be a decision with a test behind it.
- **Local workarounds are not the fix.** `CARGO_PROFILE_DEV_DEBUG=0` on a command line is the escape hatch when debug info
  is wanted in the other direction; it is not a substitute for the repository's profile, because every script that forgets
  it pays the hour again.
- Run `scripts/check_build_profiles.py` in the advisor checkout to see the current state across the organisation; it
  reports both "no profile" and "profile defined but no workflow uses it".

## Publication And Release Safety

Moved to [`release.md`](release.md#publication-and-release-safety).

## Dependency And Boundary Discipline

Moved to [`design.md`](design.md#dependency-and-boundary-discipline).

## Non-Goals

- Each repository records what it deliberately does not do in `NON-GOALS.md`
  at its root: scope it leaves to another crate or repository, designs it chose
  against, and features it declines. Link the file from `AGENTS.md`.
- One entry per decision: the non-goal in one sentence, the reason, where the
  work belongs instead (if anywhere), and the issue, PR, or maintainer
  statement that decided it. Keep entries short; longer rationale lives in
  `docs/design/` and is linked.
- Read the file before proposing a feature, a refactor, or a review finding.
  A proposal or finding that contradicts an entry is not implemented and not
  filed as a defect: cite the entry and drop it.
- Adding, narrowing, or reversing an entry is a maintainer decision. Agents may
  propose a change with new evidence in an issue or PR comment, but never edit
  the file or implement a reversed item without explicit maintainer approval.
- When a maintainer approves closing an issue as won't-fix or out of scope,
  add the entry in the same step so the decision is not reopened later.
- If the code already does something an entry rules out, report the conflict
  to the maintainer; do not delete the code or the entry on your own.

## Invariant Markers

- One canonical marker, `// INVARIANT: <why this is valid, bounded, or
  intentional>`, records non-obvious invariants kept for performance or by
  design: rank-bounded quadratic loops, checked-by-construction arithmetic,
  ownership-required copies, semantic zero-fill, constant-bounded scans, and
  similar audit false-positive hotspots. Keep `// SAFETY:` for unsafe blocks.
- State the invariant concretely enough to re-verify: name the validation site,
  the bound, or the owning contract, not just intent.
- `#[allow(...)]` for repository-mandated lints needs an adjacent
  `// INVARIANT:` line. Allowlist and ratchet-baseline entries in audit tooling
  need a rationale string; an entry without one is a defect.
- Audit tooling and prompts, human or AI, must not flag a site governed by an
  `// INVARIANT:` marker as a violation. Check whether the stated invariant
  still holds and report only when it does not.
- Reject unsupported findings with source evidence. Add a marker or test only
  when the invariant needs clarification or regression protection; an incorrect
  review report alone requires no code change.

## API Evolution

Moved to [`design.md`](design.md#api-evolution).

## AI-Ready Issue Burn

Moved to [`workflow.md`](workflow.md#ai-ready-issue-burn).

## Output-Update Naming Principle

Moved to [`design.md`](design.md#output-update-naming-principle).

## File Organization

Moved to [`design.md`](design.md#file-organization).

## Work Logs And Design Records

Moved to [`workflow.md`](workflow.md#work-logs-and-design-records).

## Final Integration Review

Moved to [`workflow.md`](workflow.md#final-integration-review).
