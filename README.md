# codebase-evals

An RL-environment research project testing whether **a coding agent's token cost is a usable proxy for codebase maintainability**.

> **Central hypothesis:** the same coding agent, given the same task, uses measurably fewer tokens — at equal-or-better success rate — on a well-structured codebase than on a degraded version of that codebase. If true, "probe-agent token cost" is a usable maintainability reward signal. If false, the environment needs a different core signal.

This repo holds **Phase 0**: a small, rigorous experiment to prove or disprove that thesis before building the full RL environment.

## Why this matters

An RL environment is, stripped of jargon: (1) a starting state (a repo in a container), (2) a task, (3) a way for an agent to act (a shell), and (4) a grader that emits a reward. The open question for a *codebase-modernization* environment is what to reward. This project tests the candidate reward — probe-agent token cost — under controlled conditions.

## The experiment in one paragraph

Build **one** small TypeScript app in **two** functionally-identical versions — a clean "modern" variant and a hand-degraded "legacy" variant. Freeze a coding-agent "probe" (a pinned [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) scaffold driving a local model). Run the same 5 tasks against both variants, N≥10 repeats each, in fresh containers. Grade each rollout with hidden black-box acceptance tests. Compare median token cost and success rate between variants. The gap (or its absence) is the result.

## Decision criteria (set before any runs — see `PREREGISTRATION.md`)

The thesis is **supported** if, broadly:

- Modern success rate ≥ legacy on most tasks, **and**
- Median tokens on modern ≤ ~70% of legacy for tasks that succeeded on both, **and**
- The modern/legacy gap exceeds the within-condition IQR (signal > noise).

A clean null result ("token cost does not proxy maintainability for these agents, here is the data") is also a publishable outcome.

## Repository layout

This `main` branch holds the **research record**. The seed codebase itself lives on dedicated branches.

| Path | Purpose |
| --- | --- |
| `README.md` | This file. |
| `PREREGISTRATION.md` | Frozen hypothesis, metrics, thresholds, N, probe config. Committed before the first real rollout; never edited after runs start (amend with dated addenda only). |
| `DECISIONS.md` | Running decision log: every nontrivial choice, its alternatives, and rationale. |
| `modern` branch | The clean, well-structured seed repo (Step 1a). |
| `legacy` branch (later) | The hand-degraded variant (Step 1b). |
| `probe/` (later) | Pinned probe config: model, quant + file hash, `num_ctx`, scaffold version. |
| `harness/` (later) | The Python rollout driver and hidden acceptance suite. |

## Status

Phase 0, just started. Roadmap follows the [phase-0 guide](https://github.com/SWE-agent/mini-swe-agent):

- [ ] Modern + legacy repo variants, identical acceptance-suite behavior, both dockerized
- [ ] 5 tasks with hidden automated grading
- [ ] Pinned probe config committed (model, quant + hash, `num_ctx`, scaffold version)
- [x] `PREREGISTRATION.md` committed before first real rollout
- [ ] 100 local rollouts + 30 frontier-validation rollouts logged to `results.jsonl`
- [ ] Analysis: per-task success/token medians, clear support/refute/partial verdict
- [ ] Writeup with annotated trajectories

## References

- [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) — the ~100-line frozen probe scaffold
- [verifiers](https://github.com/PrimeIntellect-ai/verifiers) — harness target for Phase 1
- [SWE-bench](https://www.swebench.com/) — hidden FAIL_TO_PASS / PASS_TO_PASS grading pattern
- [SlopCodeBench](https://arxiv.org/pdf/2603.24755) — closest published prior work
