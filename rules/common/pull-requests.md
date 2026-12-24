# Common Pull Request Rules

How an agent opens and holds a pull request. As the introduction of
[`superagent.md`](superagent.md) says, these rules bind a superagent and an
interactive agent alike.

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
