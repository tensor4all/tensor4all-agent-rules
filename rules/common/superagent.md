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

Moved to [`pull-requests.md`](pull-requests.md#every-pr-names-its-model).

## PR Verification Section Gate

Moved to [`pull-requests.md`](pull-requests.md#pr-verification-section-gate).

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

Moved to [`review.md`](review.md#review-by-a-different-provider-is-required-to-merge).

## One Review Per Head: The Review Comment Is The Claim

Moved to [`review.md`](review.md#one-review-per-head-the-review-comment-is-the-claim).

## `merge:maintainer` Means Hands Off

- A person with write access or better to the repository may take a pull
  request's review and merge on themselves by adding `merge:maintainer`. This is
  the fast path that does not wait for a superagent's queue.
- A superagent does not review, merge, close, rebase or push to a PR that
  carries `merge:maintainer`, and does not remove the label. It skips the PR,
  even when the PR also carries `xreview:requested`.
- The label does not waive the review rule in [`review.md`](review.md): the maintainer still gets a
  review from a different provider than every `Model:` line and adds
  `xreview:done` before merging.
- Only a person with write access adds or removes the label. If a superagent
  sees it added by an account without write access, it reports this and still
  stays off the PR.

## A Hold Is A Draft

Moved to [`pull-requests.md`](pull-requests.md#a-hold-is-a-draft).

### Open Every PR Ready For Review

Moved to [`pull-requests.md`](pull-requests.md#open-every-pr-ready-for-review).

## Re-read Before Consequential Actions

- Immediately before merging, closing, reopening, or handing over a PR, re-read
  its state, head SHA, draft flag, labels, and comments newer than the last
  review, and the state of any PR you are about to call a duplicate.
- Do not merge while a review claim is live (see "One Review Per Head" in
  [`review.md`](review.md)),
  or while a review or an unanswered steering comment is newer than
  the last review (strided-rs#451 and tensor4all-rs#1223 merged 30-51 s before
  a finding was posted).
- Do not act on an event or a snapshot from an earlier tick
  (tensor4all-rs#1230 was closed as a duplicate of a PR that had been closed
  15 minutes earlier).
