# PREREGISTRATION — Phase 0: Validating the Probe-Agent Signal

> **This document is frozen once the first real rollout runs.** Deciding what counts as
> success *before* seeing data is what separates an experiment from a demo. Do not edit
> below the line after data collection begins — append dated addenda instead.

- **Status:** DRAFT (pre-data). Becomes FROZEN at first real rollout.
- **Author:** josh@humanbuilds.dev
- **Last edit before freeze:** 2026-06-06

---

## 1. Hypothesis

The same coding agent, given the same task, uses measurably fewer tokens — at
equal-or-better success rate — on a well-structured ("modern") codebase than on a
functionally-identical but structurally-degraded ("legacy") version of that codebase.

If supported, probe-agent token cost is a usable maintainability reward for the full RL
environment. If refuted, the environment needs a different core signal.

**Null hypothesis (H0):** there is no systematic difference in probe token cost or success
rate between the modern and legacy variants beyond within-condition noise.

## 2. Design

- **One** seed application, built in **two** variants that are functionally identical
  (same features, same behavior, same external HTTP API) but structurally opposite.
  - `modern` — clean module boundaries, strict TypeScript, lint/format, tests, CI, docs.
  - `legacy` — same behavior; merged god files, `any` types, deleted tests, no lint/CI,
    duplicated logic, inconsistent naming, dead code, misleading comments, stub README.
- **Invariant:** a black-box acceptance suite (HTTP in, HTTP out) that passes identically
  on both variants and lives in the harness, never in the agent's container. This
  guarantees we measure structure, not functionality differences.
- Each variant is Dockerized; every rollout starts from a fresh container.

## 3. Probe (the measurement instrument — frozen)

- **Scaffold:** mini-swe-agent, pinned to an exact released version (recorded in
  `probe/config.yaml` at freeze).
- **Primary model:** Qwen3-Coder 30B (MoE, 3B active) served locally via Ollama on the
  Framework Desktop (Strix Halo, 128 GB). Local weights = a perfectly pinned instrument.
- **Recorded at freeze, never changed mid-experiment:** exact quant + model file hash
  (e.g. Q4_K_M), `num_ctx` (≥ 64k — Ollama's ~4k default silently truncates and
  invalidates everything), step limit, per-run token cap, system prompt.
- **Secondary model (validation pass only):** one frontier API model at N=3.
- Any change to model / scaffold / prompt / quant / `num_ctx` invalidates prior runs and
  forces a full re-run.

## 4. Tasks (5, each stated identically for both variants, hidden automated grading)

1. **Bug fix** — same subtle bug planted in both (e.g. off-by-one in pagination); ticket
   describes the symptom. Grade: hidden test passes.
2. **Small feature** — add an endpoint (e.g. `GET /projects/:id/stats`). Grade: hidden
   acceptance tests for the new endpoint.
3. **Cross-cutting change** — add `deleted_at` soft-delete to one entity, respected
   everywhere it is read. Grade: hidden tests. (Expected to differentiate hardest.)
4. **Behavior-preserving rename** — rename a core concept (e.g. "task" → "ticket") across
   API + code. Grade: new acceptance tests pass, prior behavior otherwise intact.
5. **Comprehension** — produce a doc of all endpoints with auth requirements. Grade:
   scripted check against ground truth.

Tasks are written as realistic tickets with no file hints. Grading tests are hidden from
the agent and run post-hoc from the harness against the container.

## 5. Metrics (fixed before data)

Primary metric per rollout: **total tokens = input tokens (`prompt_eval_count`) + output
tokens (`eval_count`)**, summed across all steps of the rollout. Cache semantics noted but
the headline metric is raw input+output, applied consistently.

Also recorded per rollout: `success` (hidden grader pass/fail), step count,
`wall_seconds`, `finish_reason` (e.g. solved / step-cap / token-cap), trajectory path.

Aggregated per (variant, task): success rate, **median** total tokens, median steps, IQR.
Medians (not means) are the comparison statistic; runs are noisy and we compare spreads.

## 6. Sample size

- **N = 10** repeats per (variant, task) for the local probe → **100 local rollouts**.
- **N = 3** for the frontier validation pass → **30 rollouts**.
- Local rollouts are free, justifying N=10 over the usual N≥5 minimum.

## 7. Decision thresholds (the verdict rule)

The thesis is **SUPPORTED** if, broadly:

- Modern success rate ≥ legacy on most tasks, **AND**
- Median tokens on modern ≤ ~70% of legacy for tasks that succeeded on both variants,
  **AND**
- The modern/legacy gap exceeds the within-condition IQR (signal > noise).

Pre-specified intermediate outcomes and their interpretation:

- **Gap on cross-cutting tasks but not simple ones** → thesis survives; the environment
  weights cross-cutting tasks. Task design matters more than repo size.
- **Legacy fails outright rather than costing more tokens** → success rate becomes the
  primary reward, tokens the tiebreaker. Reward design shifts; thesis survives.
- **No separation anywhere** → reported as a genuine null result. Diagnostics to run
  before concluding: tasks too easy? degradation too shallow? probe too strong (retry with
  a weaker model)? If it genuinely does not separate, that finding is the artifact.

## 8. Pre-registered threats & controls

- **Contamination** — seed repo is freshly written (not a famous OSS repo) so the model
  cannot recall a "correct" modern version.
- **Structure-leaking acceptance tests** — black-box HTTP only; no importing internal
  modules or asserting file paths.
- **Flaky grader** — run the acceptance suite 10× on both variants before any real rollout
  and fix every flake first.
- **Probe drift** — instrument frozen per §3; any change forces a full re-run.
- **Grader leakage** — hidden tests run only from the harness, never copied into the
  agent's container.

---

## Addenda (dated; append-only after freeze)

_None yet._
