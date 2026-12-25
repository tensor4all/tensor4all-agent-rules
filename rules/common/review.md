# Common Review Rules

Who may review a pull request, the claim posted before reading, the verdict and
the labels. As the introduction of [`superagent.md`](superagent.md) says, these
rules bind a superagent and an interactive agent alike.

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
  one `hold: <why>` line (see "A Hold Is A Draft" in
  [`pull-requests.md`](pull-requests.md)). The label says whose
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
- **Finish by editing the same comment** into the review and its verdict line,
  on a line of its own outside code blocks and quotes, in exactly this form:
  `Verdict: APPROVE at <full head SHA>` or
  `Verdict: CHANGES_REQUESTED at <full head SHA>`.
  The `xreview-labels` workflow reads this line, also in edited comments, so the
  whole review stays one comment. After posting, check that the `verdict at head`
  status, where the repository has it, shows your verdict.
- **Name the verdict's producer (this swarm only).** A verdict from this swarm
  carries `Reviewed by: <worker> (<kind>): <cli>/<provider>/<model>` on a line
  of its own outside code blocks and quotes. This obligation is the swarm's;
  the `xreview-labels` workflow only reports a missing line, which does not
  invalidate other reviews.
- **Name the rules revision.** Every review verdict carries
  `Rules: tensor4all-agent-rules@<full 40-hex sha>` on its own line outside
  code blocks and quotes: the shared rules revision it was written against, as
  a full 40-hex sha, not a short one.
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
