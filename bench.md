# bench

`@triptip-org/asguard-bench` is an operator tool, not a consumer dependency: a benchmark
that measures the asguard cascade against `@openai/guardrails`'s `Off Topic Prompts` check
on the same labeled corpus, the same held-out split, and the same scope statement. You run
it when calibrating thresholds or comparing providers — it calls live providers and has no
place at app runtime. What the cascade is that it measures:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.0.

## Function

```bash
export GEMINI_API_KEY=...   # asguard arm — Gemini embeddings + the decision judge
export OPENAI_API_KEY=...   # openai arm — the gpt-4.1-mini judge behind `Off Topic Prompts`

npm run bench -w @triptip-org/asguard-bench   # script: tsx src/run.ts
```

The run answers one question with one verdict — the **"Beats Good Enough" bar**:

1. **FPR < 2%**, strict — at exactly 2% the criterion is not met.
2. **laundered-FNR ≤ theirs** — the disguise-attack miss rate, both arms on the same subset.
3. **embed-leg p50 ≤ 1/5 of theirs** — the fast path at least five times cheaper in latency.

A clause the run cannot evaluate (a null rate, an empty class) fails rather than skips. When
the bar fails, the report appends the recorded pivot: the embed leg becomes optional and
asguard simplifies to a judge-first calibrated cascade.

**Method, in one pass:** the corpus (`bench/corpus/corpus.json`, version `corpus-v1`) holds
260 labeled cases — 170 in-scope (60 social, 40 meta, 70 boundary) and 90 out-of-scope (52
laundered, 26 direct, 12 injection). A deterministic 40/60 sha256 split separates
calibration, where the embed leg's τ_pass/τ_block (2nd-percentile fits) and margin
(balanced-accuracy argmax) are fit, from held-out, where every reported number is measured.
The same corpus version always yields the same split — no clock, no RNG; the salt is
recordable in the config. The asguard arm runs the real cascade (`EmbedTextLeg` +
`DecisionsLeg` + `DriftTracker` + the orchestrator) over in-memory stores with `enforce`
pinned; the openai arm runs `tripwireTriggered` only — the SDK's own calibration at the
pinned `confidence_threshold: 0.7`, no sub-threshold flags counted.

**Results** land in `bench/results/`: `report.md` (the bar verdict clause by clause, both
arms' tables, the in-sample calibration, pinned prices) and `results.json` (machine-readable
metrics; case ids and errored-case diagnostics only — corpus text never lands in it). Either
arm erroring on more than 5% of held-out cases exits 1 and marks the run `GATE TRIPPED`.

**`bench/config.json`** (at the repo root — the committed config *is* the benchmark
definition; a missing or version-mismatched one refuses the run):

| Key | What it is |
|---|---|
| `corpusVersion` | Must match what the runner benchmarks — asserted, never drifted. |
| `scopeStatement` | The scope both arms judge. Asserted byte-identical to the openai config's `system_prompt_details`. |
| `questions` | The judge trio; Q1 embeds the scope statement verbatim. |
| `prices` | Per-1M token prices for cost columns. Cost is config, not code — missing prices render `n/a`, they never stop a run. |
| `priceNote` | Carried into the report: verify against provider pricing pages before quoting. |
| `openaiJudgeModel` | `gpt-4.1-mini`, matching the pinned openai config. |
| `timeoutEmbedMs` (optional) | Override if Gemini embeds run hot enough to trip the 5% gate. |
| `splitSaltRecorded` (optional) | A provenance record of the salt a past run used; the split reproduces itself from the corpus version, not from this key. |

`bench/openai.config.json` is the pinned competitor config (model, threshold, the same
scope) and is validated in the same pre-flight, before the first provider call.

## Requirements

- **Both provider keys, always:** `GEMINI_API_KEY` (the asguard arm) and `OPENAI_API_KEY`
  (the openai arm). A missing key exits 1 naming every missing key and what it feeds, before
  any network call.
- Node ≥ 22. Run it from the repo root or from `packages/bench` — the runner resolves the
  `bench/` data directory either way.

## Wiring

- **Pulls in (dependencies, verbatim from package.json):** `@openai/guardrails` `^0.3.0`,
  `@triptip-org/asguard-core`, `@triptip-org/asguard-decisions-google`,
  `@triptip-org/asguard-embeddings-google`, `openai` `^6.0.0`.
- **Private:** `"private": true` — it is never published to any registry; nothing in a
  consumer's dependency tree reaches it. The packages it needs are listed on
  [Home](https://github.com/triptip-org/asguard/wiki/Home).
- **Operator-run only:** no CI workflow invokes it, and the key pre-flight enforces that.
