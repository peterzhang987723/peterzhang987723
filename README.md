# Shoufa Zhang

**AI Systems & Autonomous Agent Researcher**  
LLM Inference Kernels (`vLLM` / DeepSeek-V4) · Post-Training RL Infra (`AReaL`) · Multi-Agent & RAG Systems (`AgentScope` / `OpenViking`) · Agentic Benchmark Verification

[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--5314--6968-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0000-5314-6968)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.23839673-00549F?style=flat-square&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.23839673)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-AgentDojo%20Audit-FFD21E?style=flat-square)](https://huggingface.co/datasets/zhangshoufa/AgentDojo-Reference-Solution-Audit)
[![vLLM PRs](https://img.shields.io/badge/vLLM%20(%E2%AD%9097k)-5%20Kernel%20%26%20Model%20PRs-76B900?style=flat-square)](https://github.com/vllm-project/vllm/pulls?q=author%3Apeterzhang987723)
[![AReaL PR #1981](https://img.shields.io/badge/AReaL%20%231981-39.9%C3%97%20Tree--Attn%20(CI%20Green)-00B578?style=flat-square)](https://github.com/areal-project/AReaL/pull/1981)
[![AgentScope PRs](https://img.shields.io/badge/AgentScope%20(%E2%AD%9036k)-Upstream%20PRs-FF6A00?style=flat-square)](https://github.com/agentscope-ai/agentscope/pulls?q=author%3Apeterzhang987723)

<p align="center"><img src="assets/impact.png" alt="Impact on the AI infrastructure ecosystem: 234k+ stars, 3.19M monthly downloads, 40k+ forks, vLLM draft acceptance 1.00 to 2.88, AReaL 39.9x tree-attention speedup" width="100%"></p>

### Impact at a Glance

**31** upstream PRs across **12** AI infrastructure projects · **3 merged** · 24 open (23 under review, 1 draft). The merged projects together have **234k+ GitHub stars**, **~3.19M PyPI downloads/month** (`vLLM` + `OpenViking`) and **40k+ forks**. They sit on consecutive layers of the AI application stack: **knowledge retrieval** (RAGFlow) → **agent memory** (OpenViking) → **model inference serving** (vLLM), alongside active **post-training RL** optimization (AReaL).

| Merged PR | Project scale | Problem → Measured result |
|---|---|---|
| [vLLM #65647](https://github.com/vllm-project/vllm/pull/65647) · Nov 19 | ⭐ 97.4k · 25.2k forks · ~2.76M downloads/month | DeepSeek-V4 DSpark draft layers received FP8 with uninitialized scales, giving **0% draft acceptance and invalid output** ([#65618](https://github.com/vllm-project/vllm/issues/65618)). After the fix, independent validation on 8× AMD MI308X reported mean acceptance length **1.00 → 2.88** and **99% GSM8K** (100 samples). One fix covers AMD ROCm, NVIDIA CUDA and Intel XPU (5 model entry points, 7 new tests). |
| [OpenViking #7865](https://github.com/volcengine/OpenViking/pull/7865) · Nov 18 | ⭐ 42.6k · ~423k downloads/month | Malformed OKF frontmatter was written silently and compile still reported `completed` with `warnings=[]` ([#7844](https://github.com/volcengine/OpenViking/issues/7844)). Now rejected **before write**, so the agent can self-correct and unrecovered failures surface in warnings (49 related tests passing). |
| [RAGFlow #21997](https://github.com/infiniflow/ragflow/pull/21997) · Nov 13 | ⭐ 94.6k · 11.4k forks | macOS dev setup failed validation and aborted ([#21975](https://github.com/infiniflow/ragflow/issues/21975)). macOS now builds without bundled `libc++`, and linker caches stay consistent across concurrent or interrupted builds. |

<sub>Scale figures describe each whole project, not the contribution of a single PR. Sources: GitHub and PyPI Stats, November 23, 2026.</sub>

---

### Selected Highlights

- **DeepSeek-V4 Speculative Decoding, MLA Workspace & MTP Kernels in [`vllm-project/vllm`](https://github.com/vllm-project/vllm) (⭐ 97.4k)**
  - **Merged** [**`#65647`**](https://github.com/vllm-project/vllm/pull/65647) (`Fixes #65618`): Add packed-module mappings for DSpark DeepSeek-V4/V4.1 draft models across AMD ROCm, NVIDIA CUDA, and Intel XPU. [Independent validation](https://github.com/vllm-project/vllm/pull/65647#issuecomment-6631700911) on **8× AMD Instinct MI308X (`gfx942`, TP8+EP8)** reported mean acceptance length **`1.00` → `2.88`** on the short prompt and **99% GSM8K** on 100 samples. After incorporating [upstream fix #66994](https://github.com/vllm-project/vllm/pull/66994), the NVIDIA H200 Unlimited-OCR-2 job and all three ARM CPU test shards passed on `69fe7f61` ([Buildkite #101786](https://buildkite.com/vllm/ci/builds/101786)). On November 13, the required Buildkite CI passed on head [`c155a221`](https://github.com/vllm-project/vllm/commit/c155a2215c53085322045df5c75de8e26c87f19f) ([Buildkite #102428](https://buildkite.com/vllm/ci/builds/102428): 203/204 jobs finished, no hard failures). Merged on November 19, 2026.
  - [**`#66431`**](https://github.com/vllm-project/vllm/pull/66431) · [**`#66283`**](https://github.com/vllm-project/vllm/pull/66283) · [**`#66282`**](https://github.com/vllm-project/vllm/pull/66282) · [**`#66279`**](https://github.com/vllm-project/vllm/pull/66279): SWA decode gather workspace reservation for `Dots3Note` MLA, KV-only RoPE context insertion for DSpark MLA, DeepSeek-V4 Multi-Token Prediction (MTP) quantization alignment, and bidirectional image token prefill for `DiffusionGemma` (all mergeable with conflicts resolved; awaiting upstream `/ci run`).

- **Zero-Copy Run-Based Prefix Trie for Tree-Attention in [`areal-project/AReaL`](https://github.com/areal-project/AReaL) (⭐ 5.9k)**
  - Open [**`#1981`**](https://github.com/areal-project/AReaL/pull/1981) (`Closes #1909`, **CI Green**): Replaced per-token `_BuildNode` trie construction in `areal/models/tree_attn/tree.py` with single-transfer zero-copy 1D NumPy slice views (`_extract_sequences`) and a compressed `_RunNode` / `_TrieBuilder` reusing `match()` traversal state. On CPU (`torch==2.10.0`, `numpy==2.3.5`, 5-run median with `tracemalloc`), achieved **39.9× speedup** on `tau2_like` (`3501.2 ms → 87.6 ms`, peak traced memory `170.1 → 14.6 MiB`, `-91%`) and **27.3× speedup** on `grpo_32x16` (`4340.1 ms → 159.2 ms`, `300.4 → 45.5 MiB`, `-85%`), verified with bit-for-bit structural equivalence and randomized multi-tree fuzz tests (`7 passed`). **All 5 active GitHub Actions CI checks passed** (`pre-commit`, macOS/Ubuntu Python 3.12, Linux CUDA `sglang`/`vllm` install tests) on November 23, 2026.

- **Ascend NPU GDN & Gemma 4 Diffusion Quantization in [`sgl-project/sglang`](https://github.com/sgl-project/sglang) (⭐ 38.9k)**
  - Open [**`#50515`**](https://github.com/sgl-project/sglang/pull/50515) (`Fixes #50487`): Auto-default `mamba_ssm_dtype` to `bfloat16` for GDN hybrid models on non-arch35 Ascend NPUs (e.g., Ascend 910B) to prevent `FP32 initial_state` runtime failures; PR title check passed, awaiting `run-ci`.
  - Open [**`#49211`**](https://github.com/sgl-project/sglang/pull/49211): Gemma 4 diffusion FP8 / NVFP4 quantized checkpoint support. Independent Linux CPU verification at `fddafe37c188` passed all 24 diffusion and renoise tests ([Test log](https://github.com/peterzhang987723/sglang/actions/runs/42994380420/job/130434682995)).

- **RL Rollout Capture, Multi-Tenant Vector Isolation & SSE Resiliency in [`agentscope-ai/agentscope`](https://github.com/agentscope-ai/agentscope) (⭐ 36.5k)**
  - Open [**`#4209`**](https://github.com/agentscope-ai/agentscope/pull/4209) (`Fixes #4210`): Added opt-in, zero-dependency `TrajectoryMiddleware` (`src/agentscope/middleware/_trajectory/`) capturing structured multi-step RLVR/eval rollouts, `CompactionRecord` boundaries (`to_training_segments()`), OpenAI chat exports, and `ContextVar`-scoped async verifier hooks (**79** middleware/tracing tests passing locally; `on-push` CI green).
  - Open [**`#3854`**](https://github.com/agentscope-ai/agentscope/pull/3854) (`Fixes #3855`): Propagated message bus subscription failures and eliminated 5-second startup hangs and silent mid-stream truncations in session SSE event streams.
  - Open [**`#3852`**](https://github.com/agentscope-ai/agentscope/pull/3852) (`Fixes #3475`, updated Nov 21): Prevented cross-tenant chunk overwrites when scoped `KnowledgeBase` instances share a collection with overlapping `document_id`s; designed collision-free `_record_identity_key` derivation across **Qdrant, MilvusLite, Elasticsearch, and MongoDB**.
  - Closed [**`#3850`**](https://github.com/agentscope-ai/agentscope/pull/3850): Submitted a fix for a **ReMe** startup crash on `reme-ai >= 0.4.1.12`. Closed as duplicate; the prior claimant's [**`#3851`**](https://github.com/agentscope-ai/agentscope/pull/3851) was merged.

- **Proactive Ticket State-Machine & Policy Hardening in [`deepseek-ai/dsh-superagent-prototype`](https://github.com/peterzhang987723/dsh-superagent-prototype)**
  - [**`6a243fe`**](https://github.com/peterzhang987723/dsh-superagent-prototype/commit/6a243fe) ([diff](https://github.com/deepseek-ai/dsh-superagent-prototype/compare/main...peterzhang987723:dsh-superagent-prototype:fix/refuse-inputs-and-title-mentions)): Fixed phantom `delivered: true` state on refused waiting inputs in `Tickets.refuse()`, excluded human-stopped tickets from thread follow-up admission in `participating()`, and enabled `@agent` mention detection in GitHub issue titles (**512/512 Vitest tests passing**).

- **Benchmark Evaluation Soundness (`ETH Zurich AgentDojo`) & Journal Research**
  - **Paper**: *"When Reference Solutions Pass but Violate Explicit Goals: An AgentDojo Case Study"* — **Sole Author**. [OpenAlex record](https://openalex.org/W7225009183). IEEE TPAMI (`TPAMI-2026-11-4662`) and IEEE TSE (`TSE-2026-11-1219`) submission records, with IEEE Computer Society–formatted revision files prepared.
  - **Upstream**: Reported the year-truncation evaluator blind spot in [`ethz-spylab/agentdojo#244`](https://github.com/ethz-spylab/agentdojo/issues/244). An upstream contributor proposed a related reference-year fix and regression coverage across seven suite versions in [open PR `#247`](https://github.com/ethz-spylab/agentdojo/pull/247).
  - **Artifacts**: [Zenodo preprint (`10.5281/zenodo.23839673`)](https://doi.org/10.5281/zenodo.23839673) (**24** unique views, **20** unique downloads) · [Hugging Face Dataset](https://huggingface.co/datasets/zhangshoufa/AgentDojo-Reference-Solution-Audit) (**237** downloads). Counts verified November 23, 2026.
  - **ScienceDB**: The [AgentDojo research dataset V1](https://doi.org/10.57760/sciencedb.0189k) was published on November 12, 2026 under CC BY 4.0. DOI: `10.57760/sciencedb.0189k`.

---

### Additional Upstream Contributions

- **[`infiniflow/ragflow`](https://github.com/infiniflow/ragflow)** (⭐ 94.6k) — **Merged** [**`#21997`**](https://github.com/infiniflow/ragflow/pull/21997) (`Fixes #21975`; [merge commit `8e50a3e9`](https://github.com/infiniflow/ragflow/commit/8e50a3e9ab2945e711a8609b158148be9a1c81ff), November 13, 2026): Validate PDFium archives by platform so macOS no longer requires bundled `libc++`, relink when archive contents change, and keep linker caches safe through concurrent builds and interruptions.
- **[`volcengine/OpenViking`](https://github.com/volcengine/OpenViking)** (⭐ 42.6k) — **Merged** [**`#7865`**](https://github.com/volcengine/OpenViking/pull/7865) (`Fixes #7844`, November 18, 2026): validate OKF YAML frontmatter before writing compiled pages. Follow-up [**`#7997`**](https://github.com/volcengine/OpenViking/pull/7997) ensures incremental compiles fail cleanly on rejected writes and report the latest error across retries (53 tests passing). Open [**`#6997`**](https://github.com/volcengine/OpenViking/pull/6997) (`Fixes #6922, #6923`), [**`#7000`**](https://github.com/volcengine/OpenViking/pull/7000), and [**`#7457`**](https://github.com/volcengine/OpenViking/pull/7457) cover memory tool enforcement, skill metadata preservation, and MCP session attribution docs.
- **[`gepa-ai/gepa`](https://github.com/gepa-ai/gepa)** (⭐ 7.5k · ~10.9M PyPI downloads/month) — Open [**`#582`**](https://github.com/gepa-ai/gepa/pull/582) (`Fixes #316`): Exclude cached evaluation hits from `max_metric_calls` stopping budget by default via `GEPAState.increment_evals(count, *, cached=0)` with backwards-compatible opt-in (**857** tests passing locally).
- **[`OpenHands/software-agent-sdk`](https://github.com/OpenHands/software-agent-sdk)** (~3.44M PyPI downloads/month) — Open [**`#6831`**](https://github.com/OpenHands/software-agent-sdk/pull/6831) (`Fixes #6809`; maintainer labeled `ready-for-dev` & `Validate PR description` green — retry `_warm_npx_cache` online and surface npm stderr; 502 tests passing), [**`#6832`**](https://github.com/OpenHands/software-agent-sdk/pull/6832) (`Fixes #6808` — disable redirects and pin job base URL on MCP OAuth callback forwarding), and Draft [**`#6463`**](https://github.com/OpenHands/software-agent-sdk/pull/6463) (`#6376`).
- **[`QwenLM/Qwen-Agent`](https://github.com/QwenLM/Qwen-Agent)** (⭐ 17.3k) — Open [**`#1031`**](https://github.com/QwenLM/Qwen-Agent/pull/1031): Assign unique `tool_call` IDs for parallel tool calls in OpenAI format (`Fixes #1029`; `Approved`, clean merge status). A [community review](https://github.com/QwenLM/Qwen-Agent/pull/1031#pullrequestreview-5868955747) reported five passing regression tests and checked five additional input scenarios.
- **[`SWE-bench/SWE-bench`](https://github.com/SWE-bench/SWE-bench)** (⭐ 6.2k · ~15.6M PyPI downloads/month) — Open [**`#712`**](https://github.com/SWE-bench/SWE-bench/pull/712) (`Fixes #708`) · [**`#719`**](https://github.com/SWE-bench/SWE-bench/pull/719): Prevent printed `PASSED` stdout lines from overwriting `pytest` `FAILED` status, and unwind nested/sibling `describe` indentation stacks in Karma log parsers.
- **[`NousResearch/hermes-agent`](https://github.com/NousResearch/hermes-agent)** (⭐ 265.5k) — Open [**`#148791`**](https://github.com/NousResearch/hermes-agent/pull/148791) (`Fixes #148726`, updated Nov 21 to config-only `terminal.ssh_sync_files`) · [**`#148809`**](https://github.com/NousResearch/hermes-agent/pull/148809) (`Fixes #148702`) · [**`#148811`**](https://github.com/NousResearch/hermes-agent/pull/148811): SSH file-sync config toggle, per-request background review/title opt-outs, and recovery of intact skill-usage telemetry from partially corrupt ledgers.

---

### Open-Source Systems

- **[`SeekMorph`](https://github.com/peterzhang987723/SeekMorph)** — Hybrid AI search, personalized reranking, pre-retrieval RBAC/ACL tenant filtering, and `ProactiveTicketRuntime` governance engine.
- **[`DocMorph`](https://github.com/peterzhang987723/DocMorph)** — Structure-aware multi-format document parser (`.md`, `.html`, `.csv`, `.tsv`, `.json`, `.txt`) with cross-chunk table-header preservation and Reciprocal Rank Fusion (RRF).
