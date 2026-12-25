---
name: tensor4all-rules
description: Use when working in Tensor4all repositories, in any Rust crate, or in related Julia tensor projects and you need current shared agent rules for repository workflow, performance, numerical correctness, docs, tests, benchmarks, GPU kernels, language bindings, or build-artifact and worktree/disk cleanup. Fetch/read the latest rules first, and load only the rule files relevant to the task.
---

# Tensor4all Rules

Thin trigger for the shared Tensor4all agent rules; the rules live outside the
skill body so they can be updated and loaded progressively.

## Load Rules

1. Read `rules/index.md` first with exactly this command:
   `gh api repos/tensor4all/tensor4all-agent-rules/contents/rules/index.md -H 'Accept: application/vnd.github.raw'`
   Then load only the rule files the task needs. The Rust rules apply to any
   Rust crate, not only to Tensor4all repositories.
2. Without network access, read the same file from a local clone of
   `tensor4all-agent-rules` next to the work
   (`../tensor4all-agent-rules/rules/index.md`).
3. If the command fails, stop and say so; do not silently fall back to another
   source.

## Apply Rules

- Project-local `AGENTS.md`, `REPOSITORY_RULES.md`, and equivalents are more
  specific overrides. On conflict, follow the local instruction and note the
  conflict if it affects the result.
- Do not bulk-load all rule files unless the task is to audit or update the
  shared rules.
