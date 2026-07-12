# Local AI doesn't crash. It hangs.

**An empirical failure taxonomy from 848 public bug reports across the local AI stack.**

*Göktuğ Özkan, MD — internist building evals ([MedFailBench](https://github.com/goktugozkanmd/medical-ai-failure-atlas)). July 2026.*

---

I harvested 848 public failure reports from ten of the most active local-AI repositories — five inference runtimes (ollama, llama.cpp, vLLM, koboldcpp, gpt4all) and five agent frameworks (crewAI, autogen, langgraph, smolagents, the codex CLI) — and classified every one of them into an empirical failure taxonomy. Here is the first-pass result, with all its caveats attached.

## The headline number

After excluding 259 non-failure reports (feature requests, questions, setup problems), 589 genuine failure reports remained. The largest class, at 29.5%, is not segfaults, not out-of-memory, not driver errors.

It's hangs. Deadlocks, frozen servers, processes that stop responding and never die.

And when I restrict to the high-confidence subset — records where the title left no room for doubt — the hang share *rises* to 39%. This isn't classification noise. The local AI stack's dominant failure mode produces no stack trace, no core dump, no exit code. It just... stops.

## The distribution

| Failure class | share of 589 reports |
|---|---|
| Hangs (deadlock, freeze, unresponsive) | 29.5% |
| Backend/driver faults (CUDA, ROCm, Metal, Vulkan) | 23.8% |
| Agent orchestration failures (infinite loops, stalls, state corruption) | 12.7% |
| Tool-call/protocol failures (calls that never return, malformed JSON) | 10.5% |
| Inference-time asserts and numeric faults | 10.4% |
| Model load/format failures | 7.0% |
| Memory exhaustion | 6.1% |

Two things jump out beyond the hang number.

**First: the agent layer fails differently.** Nearly a quarter of all failure reports (23.3%) come from the orchestration layer — agents looping forever, repeating the same action, breaking the tool-call contract. These failures are invisible to every debugging tool built for the runtime layer. There is no crash to dump. The process is healthy; the *behavior* is dead.

**Second: seven classes were enough.** Every one of the 589 reports fit a two-layer, seven-class taxonomy (definitions in [`TAXONOMY.md`](TAXONOMY.md)). Nothing demanded an eighth class. That suggests the failure space of local AI is smaller and more structured than the chaos of individual bug reports makes it look — which is good news for anyone trying to build regression tooling.

## Honest limits

This is a first pass, and I'd rather undersell it: classification used titles and labels, not full issue bodies; 45% of records carry a low-confidence flag pending a body-level second pass; the search keywords (crash, segfault, hang, freeze, stuck, infinite loop) shape the proportions, so treat the percentages as indicative, not population estimates; and none of these reports have been independently reproduced — they are source-reported, and the dataset says so on every record.

Why does an internist care about agent crashes? Because I spend my eval work watching medical AI fail in structured ways ([MedFailBench](https://github.com/goktugozkanmd/medical-ai-failure-atlas)), and the lesson transfers: failures are only useful when they're classified, counted, and reproducible. This survey applies the same discipline to the infrastructure layer.

## Why this matters

Every regression tool I know of for this stack is crash-oriented: it waits for a process to die and collects the corpse. But the data says the two biggest problems are a process that won't die (hangs) and a process that dies invisibly at the behavioral level (agent loops). If your test harness only catches exits, you're structurally blind to roughly half of what actually goes wrong.

That's the gap the [`crashpack` draft format](CRASHPACK-DRAFT.md) targets: a portable failure record that treats "it hung" and "it looped forever" as first-class citizens next to "it segfaulted" — with provenance (source-reported vs independently reproduced) built into the schema rather than bolted on.

## In this repo

| File | Contents |
|---|---|
| [`dataset.json`](dataset.json) | 848 records: url, title, state, createdAt, labels, failure class, confidence |
| [`TAXONOMY.md`](TAXONOMY.md) | class definitions, full results tables, method, biases |
| [`CRASHPACK-DRAFT.md`](CRASHPACK-DRAFT.md) | draft 0.2 of a portable failure-record format |

If you maintain an agent framework or a replay/regression tool and this taxonomy fits (or doesn't fit) your failure data, open an issue — I want to hear about it.

## Next steps

1. Body-level second pass on the 379 low-confidence records.
2. Inter-rater check on a 100-record sample before any publication-grade claim.
3. Promote the strongest 20–30 records to fully-specified reproducible cases.

---
*848 issues retrieved 2026-07-13 from public GitHub via keyword search. Data license: CC BY 4.0 (records are pointers to public issues plus classification labels; no issue bodies are redistributed).*
