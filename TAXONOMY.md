# Local AI Failure Taxonomy 0.1 — Preliminary Survey Results

Status: preliminary, model-assisted first pass. Numbers below are honest about their limits; see Method and Biases before quoting.

## What this is

An empirical, two-layer taxonomy of local AI stack failures, grounded in 848 public GitHub issues harvested on 2026-07-13 from 10 repositories: five inference runtimes (ollama, llama.cpp, vLLM, koboldcpp, gpt4all) and five agent-layer projects (crewAI, autogen, langgraph, smolagents, openai/codex CLI).

## Taxonomy (two layers, seven failure classes)

**Runtime layer** — where inference executes:
| Class | Definition |
|---|---|
| MEM | memory/resource exhaustion: OOM, VRAM exhaustion, leaks |
| HW | backend/driver faults: CUDA/ROCm/Metal/Vulkan errors, GPU segfaults |
| LOAD | model load/format failures: GGUF parsing, quantization, tokenizer, unsupported arch |
| INFER | inference-time asserts and numeric faults: sampler asserts, NaN, corrupt output then abort |
| HANG | concurrency/lifecycle hangs: deadlock, frozen server, unresponsive process |

**Agent layer** — where orchestration executes:
| Class | Definition |
|---|---|
| TOOL | tool-call/protocol failures: call never completes, malformed function JSON, MCP schema mismatch |
| ORCH | orchestration/control-flow failures: infinite loops, repeated-action stalls, state/context corruption |

Classification rule: classify by *proximate* failure surface, not root cause. Reclassification happens at `root-caused` status.

## Results (first pass)

848 issues → 259 excluded as non-failure reports (feature requests, questions, setup problems) → **589 genuine failure reports**, all of which fit the seven classes (no eighth class was needed).

| Class | n | % of failures | high-confidence n |
|---|---|---|---|
| HANG | 174 | 29.5% | 135 |
| HW | 140 | 23.8% | 85 |
| ORCH | 75 | 12.7% | 41 |
| TOOL | 62 | 10.5% | 36 |
| INFER | 61 | 10.4% | 12 |
| LOAD | 41 | 7.0% | 16 |
| MEM | 36 | 6.1% | 22 |

Layer split: runtime 452 (76.7%), agent 137 (23.3%). Agent-layer projects contribute failures almost exclusively in TOOL/ORCH; runtimes almost exclusively in the five runtime classes — the two layers fail in qualitatively different ways.

## Preliminary observations

1. **The local AI stack doesn't crash loudly — it hangs silently.** HANG is the largest class (29.5%), and its share *rises* to 39% in the high-confidence subset. Crash-dump-oriented tooling structurally misses the biggest class.
2. **Agent-layer failures are a different species.** Infinite loops, repeated-action stalls, and tool-protocol breaks (23.3% combined) produce no stack trace and no exit code. They are invisible to runtime-focused debugging.
3. **Seven classes were sufficient.** No failure report required a class outside the taxonomy; OTHER absorbed only non-failure noise.

## Method and biases (read before citing)

- **Selection bias from search keywords.** Issues were found via keyword search (crash, segfault, hang, freeze, stuck, "infinite loop"). The keyword mix affects class proportions — HANG-adjacent keywords were searched in both repo groups. Relative proportions are indicative, not population estimates.
- **Title/label-based first pass.** Classification used issue titles + labels, not full bodies. 379/848 records are marked low-confidence. A body-level second pass is the next step.
- **Model-assisted classification.** First-pass labels were assigned with LLM assistance and spot-checked; per-record confidence is recorded in the dataset (`classification.method: model-assisted`).
- **No independent reproduction.** All records are `source-reported` under the case standard. None of these counts claim reproduction.
- **Snapshot.** Retrieved 2026-07-13; issue states change.

## Data

`dataset.json` — 848 records: url, title, state, createdAt, labels, class, confidence.

## Next steps

1. Body-level second pass on the 379 low-confidence records.
2. Promote the strongest 20-30 records to full `crash-case-0.1.0` cases (source-reported).
3. Crashpack 0.2 (`CRASHPACK-DRAFT.md`) carries `failure_class`/`failure_layer` so any corpus can aggregate against this taxonomy.
4. Inter-rater check: second independent classification of a 100-record sample to measure agreement before any publication-grade claim.
