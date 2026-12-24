# Common Performance Evidence Rules

## Hardware Facts And Measured Coefficients

This section applies to CPU cost-model and dispatch parameters added or changed
by a patch. Existing repository-local overrides, numerical contracts, runtime
ISA checks, complexity limits, and measurement protocols remain unchanged.

- **Detectable fact** (e.g. per-core L2 bytes):
  - Prefer an existing runtime query with the right cache or topology scope,
    called outside the hot loop.
  - Document missing-data behavior and why the fallback value is safe.
  - Keep detected hardware capacity separate from a chosen working-set
    threshold or utilization fraction; a fixed policy cutoff is a chosen
    constant, not a runtime-detected hardware fact.
- **Measured coefficient** (e.g. ns/run, ns/element, dispatch cost):
  - Name the coefficient and state its units, applicability, and what cost it
    covers.
  - Link the definition to one durable evidence record so measurement details
    live in one place.
  - The linked record identifies the measured CPU, frequency and boost
    conditions, threads or cores and placement, workload, dtype, and layout,
    source and harness revisions, and the derivation.
  - Mark unknown fields explicitly in legacy records rather than inventing them
    or requiring retroactive re-measurement; stricter requirements for new
    measurements stay in force (see
    [Performance-Gated Experiment Protocol](#performance-gated-experiment-protocol)
    and [`../benchmark/index.md`](../benchmark/index.md)).
- **Derived value or heuristic** (e.g. payback factor, threshold multiplier):
  - State its formula or rationale, inputs, and applicability.
  - Distinguish a borrowed, provisional, or fallback value from a measurement
    on that host or host class.
- **Tables, accessors, and change scope:**
  - Reuse an existing provider-local table, accessor, or named constant that
    can later select per host rather than adding a new one when it is enough;
    leave a simple scalar alone when sufficient.
  - Add host-specific rows only for demonstrated decision improvements.
  - A behavior-preserving refactor keeps existing defaults and dispatch
    decisions and may document or link evidence for an existing value without
    introducing a new type, table, or experiment; an actual tuning change
    follows the
    [Performance-Gated Experiment Protocol](#performance-gated-experiment-protocol).

## Optimising Against Proprietary Software

A vendor library (MKL, cuBLAS, cuTENSOR, a closed BLAS) is a yardstick, not a
source. When a change is measured against one:

- **Allowed:** timing the vendor through its public API under the same
  conditions as our code (the campaign's vendor arms); reading its public
  documentation for what an API does and what its parameters mean; stating a
  hypothesis about how it reaches a number ("it probably pads the leading
  dimension") and testing that hypothesis on *our* code; reading published
  papers and reference implementations whose licence is compatible (reference
  LAPACK is BSD-3) and citing them in the module header.
- **Not allowed:** disassembling, decompiling or tracing the vendor binary;
  sampling a profiler into its internals to learn its structure; reading its
  source where one exists (leaked, under NDA, or as a licensed component);
  carrying over constants, thresholds or orderings that were learned from it
  rather than measured on our code; translating a reference implementation's
  code without its licence notice, even when the licence would permit it.
- **Record the provenance** in the change's worklog and ledger row: which
  papers the algorithm comes from, that the vendor was timed through its public
  API only, and that no vendor or (if so) no LAPACK code was consulted. A design
  choice should trace to a measured breakdown of *our* code, not to what the
  vendor is believed to do.

## Performance-Gated Experiment Protocol

Human/process protocol; intentionally not routed to the diff-scoped review bot.

- Candidates found by static/source audit alone pass a
  need-before-implementation gate before code changes: first measure the path's
  share of an end-to-end or issue-predeclared representative workload. Below
  the predeclared threshold, record the measurement or argument in the issue
  and close or defer without implementation. A helper microbenchmark is useful
  once need is established but proves only effect, not that the optimization is
  worth its semantic, aliasing, cache, or maintenance risk.
- Before running a candidate, record baseline commit, candidate commit,
  benchmark source, build profile, hardware and affinity, provider/thread
  settings, complete case list, comparison statistic, acceptance threshold,
  repetition policy, and host-noise observables and thresholds. Candidate
  results must not influence these choices.
- Run the complete baseline/candidate suite as one paired experiment. Never
  selectively retry, omit, replace, or promote favorable cases.
- If a predeclared host-noise or validity gate fails, the entire paired
  experiment is `INCONCLUSIVE`; reconsideration requires a complete paired
  rerun under the same protocol.
- Summarize the decision, primary result, validity, and remaining limitations
  in the work log. Retain every measured case, confidence interval, validity
  observation, regression, and reproduction-critical setting in the experiment
  results, linked from the work log; do not copy the full results or command
  history into it. A negative or inconclusive primary result is evidence; do
  not rewrite it as success because secondary cases improved.
- Promote only when the predeclared primary gate and all required
  non-regression/correctness gates pass. No relaxed thresholds, redefined
  primary metric, or post-hoc exclusions after seeing the candidate.
