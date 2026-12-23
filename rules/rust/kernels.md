# Rust Kernel Rules

## Dense Layout And Linear Algebra

- Preserve repository-local dense layout semantics. Tensor4all Rust projects
  commonly use column-major dense buffers; check project rules before adding
  flat-buffer APIs or examples.
- No hidden row-major compatibility shims or silent row-major round-trips.
- Use the owning backend/linalg abstraction for GEMM, einsum, decompositions,
  and solves. Do not reimplement kernels in downstream layers.

Contractions, GEMM, decompositions and solves must use the owning abstraction
(`einsum_tensors`, `tcontract`, `tlinalg`, or the backend provider); never replace
them with a repository-local inner scalar-accumulate loop. Handwritten kernels
bypass the tuned path, threading/SIMD policy and the abstractions' numeric
contract. If a loop genuinely cannot be expressed through the abstraction, put
`// contraction-kernel-ok: <reason>` immediately above that loop and explain the
exception in the PR description.

- When integrating faer, BLAS, LAPACK, or CUDA libraries, keep packing and ABI
  copies at explicit boundaries and reuse scratch where possible.
- A work copy's leading dimension must not be a multiple of 1 KiB. A column
  stride of 4 KiB maps every entry of a row onto one L1 set, and an algorithm
  that touches rows (a bidiagonalization gathers and scatters one per step)
  runs a fifth slower at n = 512 than at 500 or 520; pad the copy by 64 bytes
  per column when the stride would be such a multiple (faer fork,
  `svd/mod.rs` `work_rows`, 2026-10-23: 18.6 -> 15.3 ms at eight threads).
  Benchmark shapes are powers of two, so the defect is invisible nowhere else.
- Rows of a column-major matrix are strided operands: vector kernels and
  reductions want a contiguous one, so gather a row into a contiguous buffer
  once, work there, and scatter once, rather than passing the strided view.

## SIMD Dispatch

A published binary (a crate build, a Python wheel, a Julia JLL) is compiled once
on a build host and runs on CPUs with other SIMD sets. The SIMD path is
therefore chosen at run time.

- A published build does not set `target-cpu=native`, a raised `target-cpu`, or
  a global `target-feature` (in `.cargo/config.toml`, `RUSTFLAGS` of release
  jobs, or a build script). Those tie the binary to the build host or drop the
  wide units on the baseline target.
- Every ISA level the code has kernels for (AVX2, AVX-512, NEON, SME, ...) is
  reachable from the default features, through run-time detection
  (`is_x86_feature_detected!`, `is_aarch64_feature_detected!`,
  `pulp::Arch::dispatch`) plus `#[target_feature(enable = ...)]` on the kernel.
  A level that only a non-default feature or a build flag can reach is a bug,
  and is filed as one. Example: colmat and t4a-gemm keep AVX-512 behind
  `x86-v4`, so tenferro, which uses their defaults, never runs it
  (tensor4all/colmat-rs#39).
- If a kernel level gives wrong results, fix that kernel. Do not keep it out of
  the default build to avoid the failure.
- A non-default feature may restrict dispatch (for example to cut binary size
  or for a benchmark), never be needed to enable it.
- Tests run each available level, not only the one the test host would pick,
  where the dispatch layer allows forcing a level.

## GPU Kernels

- Launch domains cover the output or update domain. No
  `CubeCount::new_single()` or equivalent single-thread fallbacks for
  tensor-sized work.
- Kernel bodies must not loop unbounded over tensor elements inside one logical
  worker.
- Runtime shape/stride metadata flows through backend bindings rather than
  being duplicated as large compile-time parameter sets unless the
  specialization is intentional.

## CPU Parallelism

The rules are the six of "Where placement is decided" in
[`tensor4all-meta/docs/design/core-boundary-and-execution-ownership.md`](https://github.com/tensor4all/tensor4all-meta/blob/main/docs/design/core-boundary-and-execution-ownership.md),
with "faer and spindle" and "What the token does not bound" in the same section.
Each rule names the check that enforces it (`cargo deny`, `cargo public-api`,
clippy `disallowed-methods`, compile-fail and property tests, the
`strided-exec` ledger). They are not restated here.

An audit of code that fans out on the CPU checks every rule of that section,
using the check the rule names, and quotes the rule with each finding. In a
repository not yet migrated to `strided_exec::Exec`, report each departure as a
migration gap with its location, not as a defect.

- A caller that hands faer a thread budget holds a team around its calls:
  `faer::team::with_team(width, |par| ...)`, once per session or region, and
  passes `par` to every faer call inside. The members spin while the team is
  held instead of being woken for each region, so an algorithm made of many
  short regions stays cheap (bidiagonalization at n = 512, eight threads:
  25.5 ms with the members woken per region against 19.2 ms with the team
  held). The library does not create the team itself; the policy owner
  (`CpuExecutionContext`, a benchmark harness) does.
- Inside the closure, run other parallel work on the same team rather than
  through a raw rayon iterator (`par_chunks_mut`, `par_iter`, `rayon::join`):
  the held members occupy their cores, and the raw iterator competes with
  them.
