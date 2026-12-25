# Tensor4all Agent Rules

Shared rules for AI agents and human contributors across Tensor4all
repositories.

Project repositories keep their own `AGENTS.md` small and point here for durable
cross-repository rules. Repository-specific rules belong in each project's
`REPOSITORY_RULES.md` or equivalent.

## Usage From Project Repositories

Read [`rules/index.md`](rules/index.md) first with exactly this command:

```sh
gh api repos/tensor4all/tensor4all-agent-rules/contents/rules/index.md -H 'Accept: application/vnd.github.raw'
```

Then load only the rule files the task needs. Without network access, read the
same file from a local clone of `tensor4all-agent-rules` next to the work
(`../tensor4all-agent-rules/rules/index.md`). If the command fails, stop and say
so; do not silently fall back to another source.

## Layout

```text
rules/
  index.md
  common/
  docker/
  rust/
  julia/
skills/
  benchmark-campaign/
  dependency-release-chain/
  tensor4all-rules/
  tensor4all-rules-audit/
```

Skills are thin trigger and workflow layers; the rule files are the source of
truth.

## Guides

- [`docs/agent-fleet`](docs/agent-fleet/README.md): how to run many coding
  agents on several machines from one orchestrator session.
