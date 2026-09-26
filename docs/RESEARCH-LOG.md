# ASTP Research Log

A running record of decisions, changes, and findings, kept for the eventual paper. Newest entries are at the top. Each entry states what was decided or found and why.
Experimental numbers live in [EXPERIMENTS.md](EXPERIMENTS.md); this log records the reasoning.

Format: `### <date>, <title>` followed by Decision / Finding / Rationale.

---

### 2026-09-25, Status: extensive benchmark in progress
Status: the large-scale benchmark is now running. Most model completions have already been
generated; the current focus is scoring those completions. In parallel we are adding benchmark
results for additional frontier models: GPT-5.6-Sol, GPT-5.6-Luna, GPT-6-Sol, GPT-6-Luna, and
Claude 5.5.

### 2026-08-25, Candidate model capability gate
Gated a set of candidate 20-35B models (12 HumanEval + 12 GSM8K, transcript, threshold 40%):
- Qwen3 27B: HumanEval 12/12, GSM8K 12/12, overall 100%, PASS (strongest of the set).
- Gemma 3 27B: HumanEval 12/12, GSM8K 10/12, overall 92%, PASS (different family).
- Qwen3 35B: HumanEval 6/12, GSM8K 12/12, overall 75%, PASS but weaker on code than the 27B
 (bigger is not automatically better; empirical gating is what matters).
- GPT-OSS 20B: all runs errored server-side; unusable in this environment, and excluded.
Results-tier candidates: Qwen3 27B + Gemma 3 27B (both >90%, two families); Qwen3 35B available as a
third. For cross-family breadth a Qwen2.5-Coder-32B and a further-family model should be gated next.
Operational: run detached work in a persistent session (`screen`/`tmux`) rather than an SSH-attached
process, so a dropped connection cannot interrupt a long job.

### 2026-08-24, Model tiers and swarm one-at-a-time timing
Decision (tiers): the 14B tier is for fast, large-scale telemetry and development runs only, not final
results. Final results use capability-gated 20-35B models. Candidate results-tier models to gate:
Qwen2.5-32B-Instruct and Qwen2.5-Coder-32B (AWQ), Qwen3-32B and QwQ-32B (reasoning), Gemma 3 27B,
Mistral-Small-3-24B, and DeepSeek-R1-Distill-Qwen-32B. Each must clear scripts/capability_probe.sh
empirically before inclusion. Long-term goal: run the full suite on the strongest models.
Decision (swarm memory, large models): when the role models in a swarm pipeline won't co-reside in
VRAM, run them one at a time (load, run the stage, unload, load the next). Per-run `latency_s`
already measures inference only (the model is resident and serving during the request), so the
idealized "all agents co-resident" pipeline time is the SUM of the stage latencies, computable
post-hoc from stored data; the model-swap/reload time is separate overhead and is recorded apart so
actual wall-clock and idealized time are both reportable. This is possible because we already store,
per run: full completion text, native + reference token counts, time-to-first-token, per-token
timeline (which second each chunk was emitted), and total latency.

### 2026-08-24, Capable-model requirement, capability gate, and hybrid inline delivery
Decision (model floor): require receivers that actually perform. A model that fails most tasks
makes every condition look identical, so we set a minimum-capability gate (scripts/capability_probe.sh:
HumanEval+GSM8K probe, go/no-go at a threshold) and raise the model floor to recent, capable 14-32B
OSS models chosen because they clear the gate empirically, not because they are claimed to. Served
at a lower 32K window (faster, fits, covers most tasks; the rare longer task is trimmed and recorded).
Large 32B models use AWQ, run single-agent suites only, 1-2 loaded at a time.
Finding (14B validates the floor): Qwen2.5-14B-Instruct at 64K solved HumanEval 4/5 under BOTH
transcript and mctp (the one miss failed both conditions), a meaningful result, and mctp preserved
correctness at equal task success. The prior 7B scored ~0, which is why conditions were
indistinguishable.
Refinement (hybrid inline delivery): the mctp builder now inlines artifact content that FITS the
budget and references only overflow, instead of always referencing. This fixes the LongBench
extra-round penalty: on a 60K-budget run the document that fits is delivered inline (no retrieve
round, mctp latency ~= transcript), while a document that overflows is referenced and pulled. The
token win now comes only from excluding irrelevant nodes and deferring genuine overflow, not from
withholding needed context. (LongBench correctness on the largest 60K tasks was still 0/2 for the
14B; those are the hardest needle-in-haystack items and need easier long-context tasks and native/
judge scoring to read properly.)
Correction (SWE-bench, important): the earlier 7B "36x token win" on SWE-bench was an artifact, 
the weak model patched blind from file references without reading them (pulls=0), likely producing
wrong patches. With the 14B + inline delivery, mctp inlines the files it needs (avg 46,262 tok) and
is essentially equal to transcript (53,726 tok), not far smaller. This is the accurate result: SWE-bench's
snapshot is only the patch-touched files (all relevant), so ASTP has nothing to prune and correctly
degrades to ~transcript. ASTP's token advantage requires PRUNABLE context, which lives in the
in-house/multifile controls (deliberate noise) and would appear on SWE-bench only if the snapshot
included sibling/irrelevant repo files. Implication: to test ASTP selection on SWE-bench, enrich the
per-instance snapshot with additional repo files; otherwise report SWE-bench as an artifact/retrieval
and correctness test, not a selection test.

### 2026-08-24, 128K high-context validation (infrastructure validation, not a finding)
Setup: served Qwen2.5-7B-Instruct at max_model_len 131072 (YaRN factor 4) on 2x RTX 3090 (TP=2,
~23GB/card); ran 6 large tasks (LongBench 46-63K tokens, SWE-bench 51-56K) under transcript vs mctp
at a 120K window, concurrency 1-2.
Results (n=6, one model, one trial, 2 of 4 conditions):
- SWE-bench: mctp avg context 1,489 tok vs transcript 53,726 (~36x less); latency 4.0s vs 18.9s
 (~4.7x faster), mctp patched from file references without pulling full contents.
- LongBench: mctp packet 62 tok vs transcript 56,823, but mctp retrieves the whole document, so no
 effective token win and it is slightly SLOWER (35.3s vs 28.3s, extra round). Both scored 0/4.
Reading: this validates (a) a small model serves a genuine 128K window here, (b) the harness
streams/records correctly at scale with zero truncation, and (c) the reference/retrieval layer is a
large win for code. It is not a performance finding: correctness is unestablished (SWE-bench not
test-verified; LongBench 0/4 both ways), the sample is tiny, and prose is a wash-to-loss. Token
reduction without proven correctness is the regression the benchmark design explicitly warns
against, so these numbers stay in the log, not the README, until the full evaluation establishes
accuracy-at-cost across models/trials/judge/native scoring.
Operational: run sweeps detached (screen/tmux or nohup), an SSH drop killed the attached run at the
tail (the work had completed, but a longer run would lose progress beyond the last checkpoint).

### 2026-08-24, Core selector refined: distance- and budget-aware
Decision: refine the Core cold-start selector before the run so the mctp condition represents the
protocol well (with further refinement expected after seeing results). The selector now ranks
candidates by (type priority, hop distance), load-bearing state first, nearer nodes before
farther, and, when a `budget_tokens` cap is set, keeps the task plus the closest, most
load-bearing nodes and sheds distant peripheral ones (artifacts stay retrievable on demand). This
makes the packet tunable to the receiver's window: a tight budget yields a focused packet.
Wiring: the mctp condition passes `--max-context-tokens` as the selector budget, so mctp trims by
relevance (drop least-relevant nodes) while the transcript baseline trims by naive head+tail, the
intended asymmetry. Verified: at a 120-token budget on bug43 the packet kept the task and the two
load-bearing decisions and dropped artifacts/entities.
Overflow decision (how to handle transcript over-window): serve high-context suites with a
realistic window (target 32k on the large-model wave) and trim to it; transcript truncates
head+tail (realistic information loss, recorded via `context_truncated`), mctp trims intelligently
via the selector budget and rarely hits it. Truncation rate becomes a reported metric, the point
being that the raw transcript loses information at the window while the compact packet does not.
Scoring decision: SWE-bench uses both its native test-verified scoring and the judge ensemble; the
judge is shown the native pass/fail as context. Native scoring runs as a post-hoc pass (harness +
containers), like the judge pass.
Large-model serving: the large wave uses AWQ-quantized 27-35B models, 1-2 loaded at a time, to keep
both throughput and context window workable on 2x24GB.

### 2026-08-24, Pre-run refinements: context overflow, retrieve-on-demand, LongBench mctp
Finding (context overflow, measured): with an 8192 window, 60% of high-context transcript prompts
overflow, LongBench 176/294 (max 62,983 tokens), SWE-bench 279/459 (max 138,617). Left unhandled
these crash vLLM.
Fix: `tokenizers.truncate_to_tokens` (head+tail) + `--max-context-tokens`; `execute_run` trims the
context to the window and records `context_truncated` / `context_tokens_original`. Verified on the
host: overflowing transcripts (10.9k/11.8k/8.0k) were trimmed to ~6k and flagged, small mctp
packets passed through untouched, the truncation asymmetry is itself a recorded result.
Extractor assessment (answering "is the extractor good?"): mechanically sound for code repos
(files to artifact nodes + import edges), with two scope facts, (a) SWE-bench `files` are only the
patch-touched files (~2), so there is little irrelevant context for mctp to filter (it tests the
reference/retrieval layer, not selection); (b) OSS issues carry no decisions/supersession, so the
state-transfer story lives in the in-house + swarm suites, not the OSS repo suites. Two real bugs
found and fixed:
- LongBench mctp was degenerate: the packet held only the question, not the document, so it could
 never answer. Now the document is an artifact node (via source_from_repo), so mctp references it
 and retrieves on demand.
- Retrieve-on-demand never fired on OSS suites: their receiver instructions don't mention the
 RETRIEVE mechanism (only the in-house DEFAULT_QUESTION does). `execute_run` now appends the
 available reference ids and the RETRIEVE instruction whenever the packet has references. Verified:
 LongBench mctp now pulls the document (ret_tok~1441). (On prose, retrieving the whole document
 makes mctp comparable to transcript, which is the correct behavior, not a defect.)

### 2026-08-24, All benchmarks ready on the host; swarm arrangements; full dry run passed
Milestone: every suite is prepared on the GPU host and passes a dry run. Datasets on host, 
HumanEval 164, MBPP 500, GSM8K 1319, multifile 300 (synthetic), inhouse 10, LongBench 294,
RepoBench 500, SWE-bench 500 (459 with file snapshots from repo checkouts; ~2GB cache), swarm 40
(synthetic). A 1-2-task dry run of all nine suites under all four conditions ran with zero errors.
Design changes:
- Every context type (low/med/high) now runs all four conditions (transcript/summary/rag/mctp);
 low-context suites were transcript+mctp only.
- Swarm agent arrangements: a pipeline can run same-family (one model family across roles) or
 cross-family (different families per role), where accumulated inter-agent state matters most.
 `build_arrangements` derives them from the model list (7 across the two waves); `run_pipeline`
 assigns a model per stage. This is the "different arrangements + same/different family" dimension.
- Full program is now ~299k receiver runs (4 conditions everywhere + swarm arrangements).
Fixes: RepoBench's cross-file `context` field is a list, not a string, coerced in prep and guarded
in the extractor. SWE-bench `files` are the patch-touched files read at base_commit.

### 2026-08-24, Runner concurrency, synthetic-suite expansion, model policy, transparency
Built (ASTP-Bench):
- Runner concurrency: `--concurrency N` runs N jobs in flight via a thread pool so vLLM batches
 them; shared collectors (result-store shards, manifest, progress, tallies) are locked, and the
 graceful stop/window/resume logic drains in-flight runs cleanly. Added `--retries` (transient
 errors) and `--stop-ollama` (free the GPU at startup). Measured on real vLLM: 24 HumanEval runs
 took 81.8s at concurrency=1 vs 15.7s at concurrency=8, a 5.2x speedup, confirming batching now
 pays off. Record integrity verified (no duplicates/losses; resume clean).
- Synthetic suites expanded: `scripts/generate_synthetic.py` generates `multifile` (300) and
 `swarm` (40) from parametric templates with known ground truth; every task is marked
 `"synthetic": true`. The swarm adapter now builds pipelines from the generated data.
- Model matrix (`bench_plan.py`): a broader per-wave suite spanning families, small wave 5 models
 (qwen2.5-coder 7B/14B, llama3.1 8B, gemma2 9B, qwen3 8B*), large wave 4 models (gemma3 27B,
 qwen2.5 32B, qwen2.5-coder 32B, qwen3 32B*; 32B needs AWQ). Encoded the policy: single-agent
 suites run on >= 2 distinct models (so any ASTP effect is cross-model, not a single-model
 artifact); the multi-agent swarm is exempt. Full program is now ~239k receiver runs, all suites
 ready.
Transparency (ASTP): added `docs/MODEL-CARD.md` stating up front that the learned reranker (when
trained) is trained on SYNTHETIC episodes (the in-house + generated suites, labeled synthetic),
with OSS suites held out for evaluation only. Published before any model exists.

### 2026-08-23, Configured the batched inference server for this GPU environment
Finding: the batched inference server (vLLM) runs on this GPU environment after pinning it to
release 0.9.2 in a dedicated environment and applying two fixes: force the V0 execution engine
(`VLLM_USE_V1=0`, avoiding a memory-addressing path the environment does not support), pin
`transformers==4.52.4` (0.9.2 is incompatible with transformers 5.x), and guard vLLM's
unconditional `aimv2` config registration (a known 0.9.2 clash with transformers>=4.52). It then
served a 7B model healthy and the harness ran through it (streaming plus native token counts).
Scripted as `scripts/setup_vllm_wsl.sh` for reproducibility. The initial `No available memory for
cache blocks` was only GPU contention with another resident model; the GPU must be freed before a
batched run, since the two serving paths cannot coexist on these cards.
Datasets: HumanEval, MBPP, GSM8K, RepoBench (500), SWE-bench metadata (500), and LongBench (294,
loaded from data.zip since datasets v5 dropped its script loader) are fetched. Still pending:
SWE-bench `files` (per-instance repo checkouts).
Gap for the scale sweep: `run_benchmark` issues requests sequentially, so vLLM's continuous
batching gives no throughput gain over single-stream. Exploiting it needs a concurrency option (a
pool issuing many requests at once). To build before the large sweep; not needed for smoke tests.

### 2026-08-23, First real end-to-end runs on the GPU host (smoke test passed)
Finding: the full harness ran end to end against a real model on the GPU host. Setup: rsynced both
repos to the host, built a venv (tiktoken + datasets), fetched HumanEval/MBPP/GSM8K. Ran a
cross-category smoke test (one task from every suite) with `qwen2.5-coder:7b`, 40 runs recorded,
40 raw captures, 120 output files, aggregates + pricing generated. All nine categories executed;
objective scoring worked (unit tests, line-match, code-exec); the swarm multi-handoff recorded per
stage and mctp kept a smaller per-stage context (32 to 124 to 155 vs transcript 43 to 201 to 254); records
carry native token counts, tiktoken + the Qwen HF tokenizer, raw capture, and timing.
Blocker (throughput sweep): vLLM 0.27.1's V1 engine requires a memory-addressing path this GPU
environment does not provide (`RuntimeError: UVA is not available`), and V0 is removed in that
version. The smoke test therefore ran on the single-stream serving path (OpenAI-compatible),
pending resolution. Options for the batched sweep: (a) pin vLLM to a compatible release, (b) run
the server in a native-Linux/container environment, or (c) accept lower aggregate throughput on the
single-stream path. Single-stream throughput was ~1-2 s/run warm on the smoke suites. Resolved the
same day by option (a); see the entry titled "Configured the batched inference server".

### 2026-08-23, Model unloading, wave script, and a cross-category smoke test
Built (ASTP-Bench):
- Model lifecycle / unload-when-idle: `--window` now takes `--on-pause` / `--on-resume` shell
 hooks (WindowGate runs them when the window closes/opens), and `scripts/serve_vllm.sh` /
 `stop_vllm.sh` start/stop a vLLM server to free the GPU. `scripts/run_wave.sh` runs a wave that
 starts vLLM per model, runs the suites, and stops it before the next model, so only the model in
 use holds the GPU.
- `scripts/smoke.sh ... all`: a cross-category smoke test, one task from every suite (all
 conditions), exercising each adapter, the extractor, and the swarm pipeline. Verified offline:
 all nine categories run one task each with zero errors.
Rationale: each vLLM process serves one model for its lifetime, so unloading is a process-lifecycle
concern the harness now manages rather than assuming models stay resident.

### 2026-08-23, Per-model endpoints, telemetry socket + monitor, smoke run
Clarification: the runner varies context (the four conditions build different contexts from one
Source) and iterates models, but each vLLM process serves one model, so model switching is a
server concern, not something the runner "loads".
Built (ASTP-Bench):
- Per-model endpoints: `--models` accepts `model@url`, so a sweep can fan out across several vLLM
 servers (e.g. a small model per GPU) instead of assuming one endpoint serves all models.
- Live telemetry (`mctpbench/telemetry.py`): the runner serves a status snapshot on a localhost
 socket; `monitor.py` connects and renders a dashboard (progress bar, rate, ETA, pass/fail/error
 tallies, current run), watchable over an SSH tunnel. Best-effort, a bind failure or a dropped
 monitor never affects the sweep. Verified offline via a server↔client round-trip.
- `scripts/smoke.sh`: a fast first run (one small model, low-context suites, a few tasks each,
 transcript+mctp) to validate the end-to-end path before a full wave.
No model server contacted.

### 2026-08-23, Graceful pause/stop
Built: `StopController` (in `mctpbench/orchestrate.py`) for a clean pause, Ctrl-C/SIGTERM, or a
`results/progress/<suite>.stop` file created from another terminal, requests a stop that finishes
the current run, saves, and stops (a second Ctrl-C aborts). The stop-file is cleared once honored
so `--resume` continues. Verified offline: stop-file honored, cleared, and resume completes.

### 2026-08-23, Sweep orchestration, open-model tokenizers, and repo-suite data prep
Built (ASTP-Bench):
- Orchestration (`mctpbench/orchestrate.py` + `run_benchmark` flags): checkpoint/resume via an
 append-only manifest (interrupt/crash/`--max-hours` loses at most the in-flight run; `--resume`
 continues), a `--window HH:MM-HH:MM` clock gate (wraps midnight, e.g. off-hours only), a
 `--max-hours` budget, and progress with a rolling rate and ETA. Verified offline.
- Open-model tokenizers as reference counts: `tokenizers.reference_set()` now adds HF tokenizers
 (Qwen, Llama by default; `ASTP_HF_TOKENIZERS` / `ASTP_REF_TOKENIZERS` configurable) to the
 tiktoken encodings, so amounts are comparable across the families actually run, not only OpenAI's.
- Repo-suite data prep: `prepare_datasets.py` now materializes SWE-bench `files` per instance by
 checking out repo@base_commit and reading the patch-touched files, and maps RepoBench to our
 schema; both wired into `fetch_datasets.sh`. The patch file-path parser is verified offline.
No model server contacted.

### 2026-08-23, Full matrix code-ready; dataset preparation scripted
Built: the medium multi-file adapter (`multifile`), the last unbuilt suite, small project
snapshots with a bug/reasoning task, scored by line- or substring-match, mctp state via the
extractor. Every planned suite now has an adapter, so all ~157k receiver runs are code-ready
(the plan's ready count equals the full-program total). Also added `scripts/prepare_datasets.py`
(converts MBPP, GSM8K, LongBench, and SWE-bench metadata into the adapter JSONL schemas via the
datasets library) and wired it into `fetch_datasets.sh`; `setup_host.sh` now installs `datasets`.
Open data-prep (not code): SWE-bench `files` snapshots require a checkout of repo@base_commit
per instance, and RepoBench needs a dataset-specific assembler, until those, those two suites
run only on bundled samples. No model server contacted.

### 2026-08-22, All suites wired: high-context adapters and the multi-handoff tier
Decision: judging topology is swappable at will, scoring is a post-hoc pass over stored outputs
and never modifies model data, so the panel/cross-review split can change later without re-running.
Built (ASTP-Bench): the remaining adapters, so every planned suite is wired. `swebench`
(issue to patch, repo materialized to ASTP state via the extractor; objective scoring deferred to the
SWE-bench harness), `repobench` (cross-file next-line completion, line-match scorer), and
`longbench` (long-document QA, any-answer match or judge). The subagent/swarm tier is implemented
as a multi-handoff pipeline (`mctpbench/pipeline.py` + the `swarm` adapter): stages share evolving
state, each recorded as its own run. Also fixed a real gap, the matrix runner now passes each
adapter's receiver instruction to the model (previously every suite got the handoff prompt), so
code suites are asked to complete code rather than to write a handoff.
Finding (offline, MockRunner): all eight suites build and record; the swarm pipeline shows the
intended signal, per-stage context under `transcript` grew 43 to 91 to 187 tokens (re-sending the
whole history) while under `mctp` it stayed 32 to 62 to 93 (a selected packet). With a streaming mock, a
real code answer passes the HumanEval unit tests through the objective scorer. ~135.5k of the
~157k receiver runs are now runnable without further code (only a curated medium multi-file set is
left unbuilt). No model server contacted.

### 2026-08-22, Judge topology, low-context adapters, and the extractor
Decision (judge topology): the independent panel is the PRIMARY, reported label, each of ≥3
mixed-family judges is reduced to one verdict (median score, majority pass) and the panel
aggregates by majority/median; this is the metric validated against a human sample. Cross-review
is kept as a SECONDARY signal (does peer critique flip the panel, and how far do scores shift),
because showing judges each other's verdicts introduces anchoring. Cross-review is optional.
Built (ASTP-Bench): MBPP and GSM8K adapters with objective scorers (unit tests / final-number
match), completing the low-context suite; and the extractor (`extraction/`), a deterministic
`HeuristicExtractor` (files to artifact nodes with parsed symbols + import-derived `depends_on`
edges, task linked to named files) and an `LLMExtractor` skeleton (a model emits the closed v0.1
node/edge vocabulary including superseded decisions, validated on build). Verified offline: the
heuristic extractor's packet includes a task's dependencies and excludes an unrelated file, and
the LLM builder drops off-vocabulary types/edges and applies supersession.
Finding: with the low-context adapters built, ~42.6k receiver runs are now runnable without the
extractor (all of Phase 0 plus the in-house controls); the extractor gates the Phase-2 high-context
suites. Still no model server contacted.

### 2026-08-22, Deferred cross-review scoring, run plan, and reasoning-on-all
Decision: store all receiver data first and score entirely afterward, with a richer judge than a
single-vote ensemble. The deferred pass (`scoring/judge.py`) runs three stages, independent
scoring (≥3 mixed-family judges, 2 samples each at nonzero temperature), cross-review (each judge
critiques the others' verdicts and revises), and aggregation (majority pass + median score, with
inter-judge disagreement, sample instability, and the round-1 to round-2 shift recorded). Every judge
input/output is stored so the scoring is auditable and re-aggregatable.
Decision: reasoning models are run on all scenarios (a reasoning model is included in every wave),
not a subset, since reasoning agents are exactly where structured state may change the cost/benefit.
Decision: run the whole program in two waves, first all suites on small models (8-14B), then again
on large models (27-35B). The small wave is a result in itself and de-risks the pipeline at scale.
Finding: the plan (`bench_plan.py`) totals ~157k receiver runs across the full program (~6.6k
runnable now with the built adapters), plus deferred judging of ~0.5M calls over open-ended outputs
(objective suites are scored programmatically and judged only as a validation sample). All of this
is code and configuration; no model server has been contacted and no run performed.

### 2026-08-22, Large-scale benchmark framework built (no runs yet)
Decision: implement the full data-capture framework before the first recorded run, so every run
preserves raw and parsed data additively.
Built (ASTP-Bench): a streaming runner (`mctpbench/streaming.py`) that captures the verbatim
request(s), every streamed chunk with its wall-clock offset, the server `usage` (native token
counts), and assembled answer/reasoning; a run-record schema and storage tree
(`mctpbench/records.py`, writing `runs/ raw/ outputs/ judge/ aggregates/ configs/`); the four
condition builders (`conditions/`: transcript, same-model summary, dependency-free TF-IDF rag,
Core mctp packet); suite adapters (`adapters/`: `humaneval` with an objective unit-test scorer,
`inhouse` wrapping the ten controls); objective scorers and an ensemble judge pass (`scoring/`);
the matrix runner (`run_benchmark.py`) with a `--dry-run` mode; pricing/aggregation (`analyze.py`);
and host-setup scripts.
Finding: validated end to end offline with the deterministic MockRunner and a mocked SSE stream, 
all four conditions build, the storage tree writes, native + reference token counts and the raw
capture are recorded, the HumanEval scorer passes the canonical solution and fails a wrong one, and
`analyze.py` produces priced aggregates. No model server was contacted; no benchmark has been run.
Note: for stateless suites (HumanEval) the conditions coincide, so Phase-0 is a pipeline/scoring
validation, not a transfer comparison; the transfer comparison lives in the in-house controls and
the high-context suites that await the extractor.

### 2026-08-21, Single-stream vs batched throughput (expectation)
Note: the single-stream serving path processes one request at a time, so its aggregate throughput
equals its per-request rate (~39 generation tok/s for a 27B model here). A batched server (vLLM)
has a comparable per-request speed but runs many requests at once, so aggregate throughput for a
sweep is far higher (order 10-30x at short context, less at long context where the KV cache limits
the batch size). Per request the two are similar; over a whole sweep the batched server is much
faster, which is why it is required for scale. To be confirmed by measuring a batched run.
### 2026-08-21, Reasoning models are in scope; runner handling
Decision: reasoning ("thinking") models are a first-class part of the benchmark, not excluded, 
they are a major and growing class of agents.
Finding: reasoning models return the final answer in the OpenAI `content` field and the
chain-of-thought in a separate `reasoning` field. A too-small `max_tokens` is consumed by
thinking and the answer is never emitted (empty content). Reasoning also multiplies output
tokens (~1,100+ for a trivial question; thousands for a handoff), which raises time and cost
roughly 3-10x over a non-reasoning model of similar size.
Changes: the runner now extracts the answer robustly (strip `<think>...</think>`, fall back to
the `reasoning` field), and exposes `--max-tokens` / `ASTP_MAX_TOKENS` (default 2048; use 4096+
for heavy reasoners). Open item: record output/thinking tokens per episode so total-cost metrics
count reasoning cost. Reasoning models are exactly where structured state may change the
cost/benefit, so this must be measured rather than assumed.

### 2026-08-21, Local-model calibration (27B, single-stream)
Finding: the runner drove a 27B open model end to end through all ten scenarios (20 cells) in
2m16s (~6.8 s/cell). Warm single-stream throughput was ~39 generation tok/s and ~4,700 prefill
tok/s on the RTX 3090s. The single-stream path serves one request at a time (no batching). A
reasoning model returned empty content within a normal token budget (its output went to thinking
tokens), and one candidate model returned server errors.
Implications: (a) single-stream serving extrapolates to roughly days for a Phase-1 large-scale
sweep, so a batched server (target hours) is required for scale; (b) the 27B scored 100% on the
keyword checks, including a **false pass on the `hidden_constraint` negative control**, confirming
that keyword scoring over-credits and motivating judge-based scoring before large runs.
Decision: use a batched inference server (vLLM) for the sweeps, and upgrade scoring before scaling.

### 2026-08, Compute environment
Decision: obtained dedicated NVIDIA GPU compute (multiple RTX 3090s, 48 GB aggregate) for
larger-scale testing. Start with a single-stream OpenAI-compatible serving path for calibration
and quick checks, and move heavy sweeps to a batched inference server (vLLM) for throughput,
installed in an unprivileged environment.

### 2026-08, Semi-deterministic selection (adopted design)
Decision: for real usage the selector is semi-deterministic, a deterministic walk produces a
bounded, auditable candidate set, and a learned reranker/sufficiency-predictor (Intelligence
Layer) scores and prunes it. The learned model can only select from existing provenance-tagged
candidates, so it stays extractive and auditable, and its contribution is measurable against the
deterministic floor.
Rationale: reconciles adaptivity (needed in the real world) with reproducibility, auditability,
and portability of the protocol. The learned selector is trained on the benchmark's episode
labels (misses = recall, unused = precision).

### 2026-08, Model runner and scaling direction
Decision: add an OpenAI-compatible model runner (`--model`) so any local/hosted model can be the
receiver, and scale the benchmark via existing OSS suites rather than authoring more in-house
scenarios (the ten in-house scenarios stay as controls).

### 2026-08, Real tokenizers
Decision: count tokens with real tokenizers (tiktoken encodings; optional Hugging Face) rather
than a chars/4 heuristic; report `o200k_base`.
Finding: the direction of every flat-vs-mctp comparison is the same under all tokenizers, so the
results are not an artifact of the estimate.

### 2026-08, hidden_constraint: extraction fidelity is the ceiling
Finding: a required constraint present in the source was linked in the graph to the wrong task,
so the selector's packet omitted it and the receiver could not answer.
Conclusion: this is an extractor/linking failure, not a selector failure. A smarter selector
would not have fixed it because the node was not in the candidate set. Extraction and linking
fidelity bound the whole system. Turned into a negative-control scenario so the suite can fail
ASTP.

### 2026-08, First benchmark findings (single trial, Claude, o200k_base)
Findings across ten hand-authored scenarios:
- Correctness held on nine of ten mctp cells; the tenth (`hidden_constraint`) failed.
- Token reduction is real but not universal and scales with how prunable the context is:
 large noisy investigations reduced ~67-72% total; a small already-concise transcript was
 token-worse (+50%).
- Receiver over-retrieval erodes the total-token advantage.
- Filtering a superseded decision can drop the *reason* it was rejected, which the transcript
 keeps.
Rationale: token reduction should not be the headline; correctness-at-cost and reliability are.

### 2026-08, Feedback/observation interface (episode record)
Decision: each handoff produces one `episode` record (context tokens, packet nodes, retrieved
ids/tokens, codebase reads, used nodes, outcome, misleading). Attention is not observable, so
"used" is inferred from behavior (references and pulls), not attention.
Rationale: this is both the evaluation unit and the training signal for the Intelligence Layer.

### 2026-08, Artifact references over prose summaries
Finding: storing artifacts as prose summaries lost implementation detail the receiver needed
(the mctp agent had to ask for the actual code).
Decision: store artifacts as references (`path`, `content_hash`, `language`, `symbols`) with the
full source in a blob store, fetched on demand. This is hybrid delivery: high-value state inline,
artifacts as references, heavy content on demand.

### 2026-08, Deterministic selector as the baseline
Decision: the Core selector is a deterministic bounded graph walk (k-hop over the believed
subgraph from the task, excluding superseded/contradicted nodes and other tasks, budget-trimmed
by type). Retrieval is a content-addressed blob lookup.
Rationale: it is the reproducible floor and a strong baseline; a learned selector can only be
credited for the delta above it.

### 2026-08, Core vs Intelligence layering
Decision: split the system into a deterministic Core (protocol: state representation, storage,
audit log, provenance, retrieval, transfer) and an optional Intelligence Layer (learned
ranking, sufficiency prediction, adaptive feeding).
Rationale: the protocol must be reproducible, auditable, and model-independent; learned behavior
belongs in a layer on top so its contribution can be measured against a deterministic floor.

### 2026-08, Positioning: state layer, not summarizer
Decision: position ASTP as separating persistent agent state from active model context, not as
a compression or summarization system.
Rationale: the defensible contribution is structured, provenance-aware state transfer, not
smaller tokens. Operating principle: preserve everything, propagate selectively, retrieve
precisely.
