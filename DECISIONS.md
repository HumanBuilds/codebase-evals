# DECISIONS — Phase 0 design log

Every nontrivial choice gets one entry: **what** was decided, **alternatives** considered,
and **why**. This becomes the "design rationale" section of the writeup and the prep for
explaining tradeoffs later. Append-only; supersede rather than delete.

Format: `### YYYY-MM-DD — <decision>` followed by **Decision / Alternatives / Why**.

---

### 2026-06-06 — Probe = mini-swe-agent, not Claude Code

- **Decision:** use mini-swe-agent (pinned to an exact version) as the frozen probe scaffold.
- **Alternatives:** Claude Code headless (`claude -p --output-format json`); a bespoke scaffold.
- **Why:** mini-swe-agent is ~100 lines, one tool (bash), purely linear history, no context
  compaction or auto-update — a *frozen instrument*. It still scores >74% on SWE-bench Verified.
  Claude Code is a better product but auto-updates and its internal scaffold shifts, which would
  silently change the measurement instrument. Claude Code headless is kept as a candidate
  *second* probe later (it reports per-run token/cost JSON).

### 2026-06-06 — Primary probe model = Qwen3-Coder 30B (MoE), local via Ollama

- **Decision:** Qwen3-Coder 30B (MoE, 3B active) served locally on the Framework Desktop (Strix
  Halo, ~215 GB/s) through Ollama.
- **Alternatives:** Devstral Small 2 24B (local); a frontier API model as the primary.
- **Why:** local weights never silently update → a perfectly pinned instrument, unlike API models.
  Rollouts are free, so N can go to 10. MoE flies on this bandwidth (~85–100 t/s) while dense 70B
  crawls. The model is strong enough to succeed on the modern repo yet weak enough to stay
  structure-sensitive. A frontier API model is reserved for one validation pass (N=3) so a positive
  result can be shown to generalize beyond one model's weakness.

### 2026-06-06 — `num_ctx` ≥ 64k, fixed in probe config

- **Decision:** set Ollama `num_ctx` to ≥ 64k and verify with a long-trajectory test before the grid.
- **Alternatives:** leave the default; serve via llama.cpp/vLLM instead.
- **Why:** Ollama's ~4k default silently truncates long agent trajectories — the probe goes amnesiac
  and the data is garbage. `num_ctx` is part of the instrument and is frozen with the rest of the config.

### 2026-06-06 — Quant + model file hash recorded as part of the instrument

- **Decision:** record the exact quant (e.g. Q4_K_M) and model file hash in `probe/config.yaml`.
- **Alternatives:** record only the model name/tag.
- **Why:** Q4_K_M vs Q8 is a *different probe*. Pinning the hash makes the instrument reproducible.

### 2026-06-06 — Black-box acceptance suite, held in the harness

- **Decision:** the invariant acceptance suite is HTTP-only (spin up, hit endpoints, assert
  responses) and lives in the harness, outside both repo variants.
- **Alternatives:** in-repo tests; tests that import internal modules.
- **Why:** structure-coupled tests (importing internals, asserting file paths) would secretly depend
  on the thing we are varying. Black-box-only guarantees we measure structure, not behavior
  differences. Keeping it out of the container also prevents the agent from seeing the grader.

### 2026-06-06 — N = 10 local, N = 3 frontier; compare medians

- **Decision:** 10 repeats per (variant, task) locally (100 rollouts) + 3 for the frontier pass
  (30 rollouts); compare medians with IQR.
- **Alternatives:** N=5 (the usual floor); compare means.
- **Why:** agent runs vary ~2× run-to-run, so single runs prove nothing. Free local rollouts let us
  afford N=10. Medians + IQR resist the heavy-tailed token distribution that means would distort.

### 2026-06-06 — Cap-hit rollouts count as failures, with tokens recorded

- **Decision:** a rollout that hits the step or token cap is scored as a failure, but its tokens are
  still logged.
- **Alternatives:** discard capped runs.
- **Why:** "the agent drowned in the legacy repo" *is* signal. Discarding capped runs would throw
  away the most informative legacy failures.

### 2026-06-06 — Degradations chosen as hypotheses about agent-specific difficulty

- **Decision:** the legacy variant degrades along specific axes — god files, `any` types, deleted
  tests, removed lint/CI, duplicated logic, inconsistent naming, dead code, misleading comments,
  stub README.
- **Alternatives:** a single crude degradation (e.g. just merge files); a programmatic degrader (deferred to Phase 3).
- **Why:** each degradation is a testable hypothesis about what makes code hard *for agents
  specifically*: huge files eat the context window, missing types remove cheap verification, absent
  tests remove feedback loops, bad naming defeats grep. Phase 0 data will reveal which degradations
  actually move the metric — itself an interesting finding. The programmatic degrader is out of scope
  for Phase 0.

### 2026-06-06 — Repository structure: research record on `main`, seed code on branches

- **Decision:** `main` carries the research record (`README.md`, `PREREGISTRATION.md`,
  `DECISIONS.md`, later `probe/` and `harness/`). The seed codebase lives on a `modern` branch and,
  later, a `legacy` branch — neither carrying the prereg/decisions docs.
- **Alternatives:** keep everything on one branch; separate repos per variant.
- **Why:** the agent's container is built from a variant branch; keeping the prereg, decision log,
  and (especially) any grader hints off those branches avoids contaminating the agent's view of the
  codebase while keeping the full research trail in one repo.
