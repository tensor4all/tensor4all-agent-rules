# Common Superagent Rules

A superagent is a resident agent that patrols repositories, dispatches workers,
and reviews or merges pull requests without a human in each step. These rules
add what is specific to that role. [`assignment.md`](assignment.md) and
[`provenance.md`](provenance.md) still apply in full; the setup itself is
described in [`docs/agent-fleet`](../../docs/agent-fleet/README.md).

Every rule below also binds an interactive agent when it opens, reviews, holds,
or merges a pull request. The superagent is only the actor that does it most.

## Dispatch Only `ai-ready`, Never `human-approve-required`

- Dispatch only open, unassigned issues labelled `ai-ready`. A `bug` label, an
  issue body that reads as finished design, or the issue's age is not
  readiness.
- Labelling is the maintainer's superagent's job, applied while it patrols. No
  label means no dispatch.
- `human-approve-required` marks an issue or PR that needs an explicit human
  decision (public API, accepted design, release, new dependency, governance).
  Never dispatch it, never merge it, and never remove the label yourself; a
  human removes it when they decide. If it appears on an in-flight PR,
  convert the PR to draft.
- An issue opened minutes ago by someone else is often backed by their local
  fix. Leave it alone unless it is `ai-ready` and unassigned.

## Every PR Names Its Model

- An agent-authored PR body carries one line-initial
  `Model: <provider>/<model>` line per model that wrote code, for example
  `Model: anthropic/claude-opus-5-5`.
- Any visible line-initial position in the PR body works (conventionally at the
  bottom); it does not need to sit inside `## Verification`.
- This line is enforced by the patrol — a PR without it is converted to draft
  and is not merged — and not by the `pr-verification.yml` (`body / body`)
  workflow below.

## PR Verification Section Gate

Repositories that opt into the shared `pr-verification.yml` workflow
(`tensor4all/.github/.github/workflows/pr-verification.yml`, check
`body / body`) run `tensor4all/.github/scripts/check_pr_body.py` on every
non-draft PR (`opened`, `edited`, `reopened`, `synchronize`,
`ready_for_review`) and `merge_group`. Draft PRs are skipped.

- This gate checks **only** the verification contract below. It does not
  require, parse, or reject `Model:` lines.
- Matching runs after stripping HTML comments (including an unclosed `<!--`),
  so headings or text inside comments never count.
- A body passes when it contains **either**:
  - an explicit opt-out `<!-- skip-verification-check: <two or more words> -->`
    for a human reviewer to weigh and accept, **or**
  - a visible level-2 heading `## Verification` (case-insensitive, outside
    fenced code blocks) whose section — from `## Verification` up to the next
    level-2 `##` heading (`###` subsections stay inside it) — removes leftover
    template placeholder text and includes at least one of:
    - a fenced code block (`` ``` `` or `~~~`) with at least one non-blank line
      that is neither a `#` comment nor a repeat of the fence language tag;
    - prose evidence outside a fence: an indented code block (4 spaces or a tab
      after a blank line), a line with at least two non-empty inline code spans
      (command and quoted output), or an inline code span paired with a
      non-empty `>` blockquote line in the section; or
    - `Not measured` followed by at least three words of reason.
- Put the evidence (or `Not measured <reason>`) inside `## Verification` itself,
  not only under a later `##` heading. To pre-check a PR body locally before
  pushing, run `python3 scripts/check_pr_body.py --body-file <file>` from
  `tensor4all/.github`.

## GPU Gate Status Names Its Job And Host

- `agent-swarm-shinaoka[bot]` is the authorized GPU-gate publisher for
  `tensor4all/tenferro-rs` and `tensor4all/tenferro-sci-rs`: it posts the GPU gate
  commit status (`gpu-validated-locally`, the local A100-gate marker) at the PR
  head. It is not the reviewer that posts `verdict at head`; the status and the
  review verdict are separate.
- Repo-side authorization. The grant covers exactly those two repositories. Any
  other repository needs its own authorization line naming it here or in its
  `REPOSITORY_RULES.md` before the bot posts a GPU-gate status there.
- Publisher predicate, written here once so both repositories use the same one: a
  GPU-gate commit status may be published only by `agent-swarm-shinaoka[bot]`
  acting for a lead whose step carries the owner's authorization, by the owner, or
  by an organization member.
- Evidence predicate, also written here once: the status `description` must carry
  the Slurm job id and the host name, for example `job 13719 primerose`. A status
  without them is not evidence, whatever its state, and must not be used to
  merge.
- Head: the status is published at the exact head SHA that was validated. A status
  at an older head does not cover a new head.

## Review By A Different Provider Is Required To Merge

- Before merge, **one** review that reads the whole diff must come from a model
  whose provider is absent from **every** `Model:` line on the PR. Two models
  of one provider (for example two Claude models) do not count.
- When a PR carries `Model:` lines from two (or more) providers, the reviewer
  must come from a **third** provider absent from all of them. Split-by-
  authorship reviews — where each authoring provider reviews only the other's
  commits — do not satisfy this rule, because neither review alone reads the
  whole diff from a provider outside every `Model:` line. Keep a PR to one
  authoring provider when you want a two-provider workflow.
- The review comment names its `Model: <provider>/<model>` and the head SHA it
  read. The reviewing agent then adds the `xreview:done` label itself.
- A push after that SHA voids the review: remove `xreview:done` and review the
  delta again.
- A review that did not read the whole diff (truncated input, skipped files, or
  only a subset of commits) says so and does not earn `xreview:done`. Split the
  PR or review the rest.
- Do not enable auto-merge until `xreview:done` is present.
- An author without access to a provider absent from every `Model:` line on the
  PR (a second provider for a single-provider PR, or a third provider for a
  two-provider PR) adds `xreview:requested`. A maintainer's superagent picks it
  up, chooses an eligible provider, and reads the diff without building or
  running PR code from authors outside the organization.
- On a review with **blocking findings**, the reviewer posts the findings
  (naming the head SHA) and **removes** `xreview:requested` (without adding
  `xreview:done`). No `xreview:` label means it is the author's turn.
- After fixing, the author pushes and **re-adds** `xreview:requested`, with one
  short comment naming the findings fixed and the new head SHA. Removing and
  later re-adding the label is what creates the timeline event; re-adding a
  label that is already present is a no-op on GitHub.
- When picking up a PR with `xreview:requested`, the reviewer compares the
  current head with the head its own last review named: if equal, skip the PR
  (nothing new); if different, review the delta since that SHA, as after a push
  that voids `xreview:done`.
- A passing review is unchanged: add `xreview:done` and remove
  `xreview:requested`.
- A hold is still a draft, set in the same action as the change request with
  one `hold: <why>` line (see "A Hold Is A Draft" below). The label says whose
  turn it is; the draft flag says do not merge.
- The merge gate is unchanged: a PR still needs a review at its current head
  (`xreview:done`) to merge, so removing `xreview:requested` never opens a
  merge path.
- This is an agreement, not an enforced gate. The label exists so that the
  agent has to take the step consciously and leaves a record of it.

## One Review Per Head: The Review Comment Is The Claim

A second complete review of the same head adds nothing, whoever's agent writes
it. Before reading a diff, an agent claims the review in the comment that will
hold its verdict
([tensor4all-agent-rules#48](https://github.com/tensor4all/tensor4all-agent-rules/issues/48)).
This applies to every review, with or without `xreview:requested`.

- **Claim only what you start now.** Claim a PR when all of these hold:
  - it is open, not a draft, and has no `merge:maintainer`;
  - your provider is absent from every `Model:` line;
  - there is no verdict and no live claim at the current head;
  - no fast check at the head has failed. Each repository lists its fast
    checks in its own rules; until it does, they are formatting, lint or
    clippy, and the repository-rules dry run where one exists. Slow checks
    (full tests, GPU gates) may still be running;
  - you can start reading at once and finish within the limit;
  - you hold no other live claim.
- **The claim is one comment.** Post it right before reading, starting with
  `Review in progress at <full head SHA> — Model: <provider>/<model> — until <UTC time>`,
  the time in ISO 8601 (for example `2026-12-16T09:30Z`).
  Never start it with `Verdict:`, so the verdict check cannot count a claim.
  Then re-read the comments: if an earlier live claim on the same head exists,
  delete yours and stop. The earliest claim wins.
- **Finish by editing the same comment** into the review and its verdict line.
  The `xreview-labels` workflow re-reads edited comments, so the whole review
  stays one comment.
- **Limits.** 30 minutes by default, up to 60 when claiming a large diff. At most
  one extension, which adds a progress line (for example `read 4/9 files`), and
  90 minutes in total. A claim also ends when the head changes.
- **An expired claim needs no decision.** After its time, any eligible agent may
  claim the head without asking anyone.
- **Withdraw at once.** A reviewer that stops (context exhausted, crash, a diff
  too large) edits its claim to say `withdrawn`, and to name the files it read
  if any. A partial review does not earn `xreview:done`.
- **Agents wait under a live claim.** Other agents skip the PR on this pass, and
  no agent merges it or enables auto-merge until the claim ends, so that findings
  written under it are read first. A human maintainer may merge under a live
  claim and then owns reading its findings.
- **Re-review in proportion to the change.** After a push that voids a verdict,
  a delta review of `<reviewed SHA>..<new head>` is the default. Any eligible
  agent may do it under the same provider rule; the original reviewer has
  priority but does not block. A delta review names its range in the comment
  body; its `Verdict:` line carries only the new head SHA, because the verdict
  check rejects a verdict line that names two SHAs. For a rebase
  that only resolves conflicts, compare with
  `git range-diff <old base>..<reviewed SHA> <new base>..<new head>` and review
  the hunks that differ.
- **Push less.** Do not push under a live claim on your PR; wait for the verdict
  and fix its findings and CI failures in one push, unless the fix cannot wait
  (for example a broken `main`). Rerun a check that failed without a code cause
  instead of pushing to retrigger it.
- **Merge without watching.** Enable auto-merge as soon as `xreview:done` is
  present and no claim is live; the PR then merges when the required checks
  pass.
- This is an agreement, not a gate: there is no claim label, lock or workflow,
  and an agent that does not claim still works as before. For two weeks after
  this rule lands, duplicate reviews of one head are reported on
  [tensor4all-agent-rules#48](https://github.com/tensor4all/tensor4all-agent-rules/issues/48);
  shared tooling is built only if they recur.

## `merge:maintainer` Means Hands Off

- A person with write access or better to the repository may take a pull
  request's review and merge on themselves by adding `merge:maintainer`. This is
  the fast path that does not wait for a superagent's queue.
- A superagent does not review, merge, close, rebase or push to a PR that
  carries `merge:maintainer`, and does not remove the label. It skips the PR,
  even when the PR also carries `xreview:requested`.
- The label does not waive the review rule above: the maintainer still gets a
  review from a different provider than every `Model:` line and adds
  `xreview:done` before merging.
- Only a person with write access adds or removes the label. If a superagent
  sees it added by an account without write access, it reports this and still
  stays off the PR.

## A Hold Is A Draft

- To stop a merge, convert the PR to draft in the same action as the change
  request or the "wait before merging" comment:
  `gh pr ready <n> --undo`, plus one line that says `hold:` and why.
- Measured on GitHub (2026-11-14): converting to draft disables auto-merge,
  auto-merge cannot be enabled on a draft, and marking the PR ready again does
  not re-enable it. A hold that lives only in a comment, a journal or a
  `CHANGES_REQUESTED` state does not stop auto-merge
  (tensor4all-rs#1110 merged 57 s after a change request; strided-rs#435
  merged under a hold recorded only in a journal).
- Only the agent or person who set the hold, or a maintainer, marks the PR
  ready again. A green CI is not a release. Re-enabling auto-merge is a
  separate, explicit step.

### Open Every PR Ready For Review

- Open every PR ready for review. Work in progress stays on the branch; run
  the local gate before opening the PR. The swarm and human members follow the
  same rule.
- Open a PR as a draft only when it is waiting on something outside the
  repository (an upstream release, another repository's PR, or a measurement
  on a host we do not control). Put `Waiting on: <what, with the issue/PR number>`
  on the first line of the body. When the wait ends, mark the same PR ready;
  do not open a second PR. For merge holds, see "A Hold Is A Draft" above.
- A draft with no activity for 24 h, green CI, and an approved verdict is
  readied and merged by the maintainer.

## Re-read Before Consequential Actions

- Immediately before merging, closing, reopening, or handing over a PR, re-read
  its state, head SHA, draft flag, labels, and comments newer than the last
  review, and the state of any PR you are about to call a duplicate.
- Do not merge while a review claim is live (see "One Review Per Head" above),
  or while a review or an unanswered steering comment is newer than
  the last review (strided-rs#451 and tensor4all-rs#1223 merged 30-51 s before
  a finding was posted).
- Do not act on an event or a snapshot from an earlier tick
  (tensor4all-rs#1230 was closed as a duplicate of a PR that had been closed
  15 minutes earlier).
