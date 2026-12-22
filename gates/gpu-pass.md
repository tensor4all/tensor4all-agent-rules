# GPU Pass Predicate

One predicate for `tensor4all/tenferro-rs` and `tensor4all/tenferro-sci-rs`. A
change to it is made here, not in either repository.

A head passes the GPU gate when all of the following hold.

## Test set

`scripts/ci/local_gpu_gate.py run` of the repository exits 0, from a clean
worktree that stays at one commit for the whole run. Every step must pass; a
step that did not run is a failure.

- `tenferro-rs`: the CUDA and PJRT test archives, the CUDA tutorial build, the
  CUDA and PJRT host lanes, the CUDA device lane, the CUDA tutorial and the PJRT
  device lane.
- `tenferro-sci-rs`: the `--include-ignored` tests of every crate in
  `scripts/ci/gpu_crates.txt` with `cuda`, and every on-device case in the
  script's `EXPECTED_DEVICE_CASES` executed.

## Runner class

An NVIDIA A100, in a Slurm allocation. The evidence names the GPU model.

## Head

The exact PR head SHA that was tested. A push voids the pass; an older head's
status does not cover a new head.

## Publisher

Only the GitHub App `agent-swarm-shinaoka[bot]` (App ID 6107529) publishes a
pass, with its own installation token, for a lead whose step carries the owner's
authorization.

The pass is the commit status `gpu-validated-locally` on the head, with the
Slurm job id and the host name in its `description`, for example
`job 13719 primerose: local GPU gate passed`. A status without them, or from
another identity, is not evidence.

## Permissions

The App needs `Commit statuses: write`, `Actions: write` (to dispatch the relay
workflow) and `Pull requests: write` (for the evidence comment). It needs no
collaborator role. A publisher must not require one: an App is not a
collaborator, and its `role_name` is empty.
