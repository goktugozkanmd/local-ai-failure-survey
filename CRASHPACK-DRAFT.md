# Crashpack 0.2 — Portable Agent Crash Record (DRAFT)

Status: draft for internal review. Extends an internal `crash-case-0.1.0` case schema into an interchange format any tool (crash labs, replayd, harness CI) can import/export.

## Design goals
1. **Portable**: one self-contained JSON file (or `.crashpack` = zip of JSON + artifacts) that fully describes a failure.
2. **Honest provenance**: every record states whether it is source-reported or independently reproduced. No claim inflation.
3. **Taxonomy-ready**: every record carries a `failure_class` from the open taxonomy so corpora can be aggregated.
4. **Replay-oriented**: optional `trace` section carries the minimal event log needed to re-drive the failure.

## Changes vs crash-case-0.1.0
| Field | Change |
|---|---|
| `schema_version` | `"0.2.0"` |
| `failure_class` | NEW, required. One of: `MEM`, `HW`, `LOAD`, `INFER`, `HANG`, `TOOL`, `ORCH`, `OTHER` |
| `failure_layer` | NEW, required. `runtime` (inference engine) or `agent` (orchestration layer) |
| `taxonomy_version` | NEW, required. e.g. `"local-ai-failure-taxonomy-0.1"` |
| `trace` | NEW, optional. `{format: "jsonl-events-v1", path, sha256, redacted: bool}` — event log for replay |
| `classification` | NEW, optional. `{method: "manual|model-assisted|automated", confidence: "high|low", classified_at}` — how the class was assigned |
| everything else | unchanged from 0.1.0 (case_id, status, source, environment, observed, expected, reproducer, artifacts, source_reported, independently_reproduced) |

## Taxonomy 0.1 (two layers, eight classes)
**Runtime layer** (inference engines: ollama, llama.cpp, vLLM, koboldcpp, gpt4all…)
- `MEM` — memory/resource exhaustion: OOM, VRAM exhaustion, leaks
- `HW` — backend/driver faults: CUDA/ROCm/Metal/Vulkan errors, GPU segfaults
- `LOAD` — model load/format failures: GGUF parsing, quantization, tokenizer, unsupported arch
- `INFER` — inference-time asserts & numeric faults: sampler asserts, NaN, corrupt output then abort
- `HANG` — concurrency/lifecycle hangs: deadlock, frozen server, zombie process

**Agent layer** (orchestrators: crewAI, autogen, langgraph, smolagents, goose, codex-cli…)
- `TOOL` — tool-call/protocol failures: call never completes, malformed function JSON, MCP schema mismatch
- `ORCH` — orchestration/control-flow failures: infinite loops, repeated-action stalls, state/context corruption, multi-agent coordination breakdown
- `OTHER` — reserved; a record classified OTHER twice by independent reviewers is dropped from corpora

Classes are exclusive by *proximate* failure: classify where the failure surfaced, not the root cause (root cause goes in `status: root-caused` narrative). A HANG caused by MEM is `HANG` until root-caused, then re-classified `MEM` with a `reclassified_from` note.

## Interop
- `<tool> export --format crashpack <case-id>` / `<tool> ingest file.crashpack`
- replayd: a crashpack `trace` maps to a replayd session record; adapter is ~1 page of code (PoC target).
- Versioning: additive-only within 0.x; breaking changes bump minor and ship a converter.

## Open questions (for v0.3)
- Redaction contract for traces containing user prompts (default: `redacted: true`, hashes only).
- Multi-failure records (crash cascade) — single class or ordered class chain?
- Signature/attestation for "independently reproduced" claims.
