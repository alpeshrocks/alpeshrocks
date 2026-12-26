<a href="https://alpesh.me">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/kyoto-night.png">
    <img src="./assets/kyoto-day.png" width="100%" alt="Alpesh Shinde · AI engineer in Los Angeles · Visit my portfolio at alpesh.me">
  </picture>
</a>

[Portfolio](https://alpesh.me) · [LinkedIn](https://www.linkedin.com/in/alpeshshinde/) · [Pull requests](https://github.com/search?q=author%3Aalpeshrocks+is%3Apublic&type=pullrequests)

I build AI agents and test what happens when they get things wrong.

In [one of my tests](https://github.com/alpeshrocks/enterprise-ops-agent#results), a local 7B model read an invoice and asked to issue a **$499 refund**. The person signed in had a **$100 limit**. My gateway paused the run for a finance manager to decide.

Across 27 tasks, I checked what actually changed in the database. With the rules in the prompt alone, Qwen made eight changes that broke policy. With the gateway enforcing the rules, it made **zero**. It still made two changes nobody asked for.

## Experiments on my MacBook

| What I tested | What happened |
| --- | --- |
| [Can a workflow survive a crash mid‑send?](https://github.com/alpeshrocks/durable-agent-orchestrator#measured) | I killed worker processes **388 times** across 200 scripted runs. All 200 matched the uninterrupted runs. The mock ledger recorded no duplicate sends. |
| [How much does the SQL schema matter?](https://github.com/alpeshrocks/data-analyst-agent#results) | Qwen 2.5 Coder 7B answered **4 of 42** questions correctly on raw tables, **8** with written definitions and **31** with clean SQL views. |
| [Does seeing both sides of a gap help?](https://github.com/alpeshrocks/masked-diffusion-vs-gpt#what-i-found) | I trained a GPT and a masked diffusion model from scratch at 3.4M parameters each. On 32-token gaps, GPT matched **5.1%** of the missing tokens. Diffusion matched **3.3%** at 32 steps, even with both sides visible. |

## Inference and systems

| Project | Stack | What I measured |
| --- | --- | --- |
| [llm-inference-engine-cpp](https://github.com/alpeshrocks/llm-inference-engine-cpp) | C++20, ARM64 NEON, GGUF v3 | `simd_q8_0_mt` hit **61.32 GB/s** (**61.3%** of M3's 100 GB/s) on `ffn_8192x3072`. `simd_q4_0_mt` ran **16.75x** faster than scalar Q4_0 and sped up 6-layer decode **3.44x** (257.66 to 885.34 tok/s; Q8_0 hit 1,171.12 tok/s). All 7 golden checks pass. |
| [llm-constrained-decoding](https://github.com/alpeshrocks/llm-constrained-decoding) | Python, C++20 NEON | At 128,256 tokens, split-vocab cached masking dropped latency from **8.88 ms** to **10.0 µs** p50, compiled **11.7x** faster, and used **91x** less mask memory than a full FSM. C++20 NEON bitmask apply took **10.4 µs** p50 (**6.3x** vs. NumPy, **810x** vs. Python). Jump-forward skipped **50.0%** to **67.9%** of forward passes with **100%** schema validity. |
| [llm-prefix-aware-router](https://github.com/alpeshrocks/llm-prefix-aware-router) | C++20, Python `asyncio` | Native radix-prefix lookup took **0.500 µs** P50 across 10k cached prefixes. On simulated 4-worker SSE multi-turn agent traces, `prefix_radix` raised cache hits from **53.9%** to **84.0%** and cut TTFT P50 from **91.3** to **36.7 ms** (P95 **172.6** to **87.7 ms**); `pd_disaggregated` cut TTFT P99 to **99.8 ms**. |
| [llm-speculative-decoding](https://github.com/alpeshrocks/llm-speculative-decoding) | Python, PyTorch | Lossless rejection sampling matched the oracle (`TVD=0.0032`, `p=0.7124`), `K=8` hit **5.45 tok/pass** (**1.28x** wall), prompt lookup cut code-edit target passes **3.64x**, and tree `2x2x1` averaged **2.79** accepted tokens per round vs. **2.52** for linear `K=3`. Measured M3 batching dropped from **1.20x** (`B=2`) to **0.90x** (`B=64`). |
| [llm-triton-kernels](https://github.com/alpeshrocks/llm-triton-kernels) | Triton, PyTorch | Four `@triton.jit` kernels (`rmsnorm_rope`, `flash_attention`, `paged_attention`, `w4a16_gemv`) passed CPU reference checks (`max_abs_err <= 3.28e-6`), paired with A100-80GB roofline bounds and a Colab CUDA script. |
| [gpt-systemverilog-accelerator](https://github.com/alpeshrocks/gpt-systemverilog-accelerator) | SystemVerilog, Python | Runs a 3.4M-parameter GPT in simulation across **2,097,152** logits with **0** differences against the integer golden model. |
| [agent-llm-inference-server](https://github.com/alpeshrocks/agent-llm-inference-server) | Python | On a simulated clock, prefix reuse saved **62%** of prompt work for agents and **22%** for chat under tight memory. Soft holds saved another **12%** to **27%**. |
| [llm-inference-benchmark](https://github.com/alpeshrocks/llm-inference-benchmark) | Python, `vLLM` (Colab T4) | Roofline model and open-loop Poisson load generator. On `Qwen2.5-3B-Instruct` on a T4, goodput peaked at **2.98 rps** (4 rps offered) and fell to **1.11 rps** at 6 rps once TPOT passed 40 ms. |
| [llm-kv-cache-compression](https://github.com/alpeshrocks/llm-kv-cache-compression) | Python, PyTorch (Colab T4) | On `Qwen2.5-1.5B-Instruct` at 4,096 context, `kivi_4bit` (5.18 bits/elem) kept **100%** needle recall vs. **33%** for sliding window and StreamingLLM. |
| [llm-quantization-lab](https://github.com/alpeshrocks/llm-quantization-lab) | Python, PyTorch (Colab T4) | From-scratch RTN, SmoothQuant, GPTQ, AWQ, and QuaRot. On `Qwen2.5-1.5B-Instruct`, 8-bit kept **100%** JSON, tool, and needle accuracy while 4-bit SmoothQuant dropped to **0%** JSON and tool accuracy. |

## Open source

Selected pull requests

- **[vLLM](https://github.com/vllm-project/vllm/pull/77889)** · If generation stops halfway through a tool name, drop the unfinished call before it reaches the client.
- **[Google ADK](https://github.com/google/adk-python/pull/8946)** · Keep a workflow’s answer during evaluation when the agent has no system instruction.
- **[LlamaIndex](https://github.com/run-llama/llama_index/pull/25144)** · Let each MCP tool call start with a fresh workflow so callers can keep their state separate.

<details>
<summary><strong>More projects, research and earlier work</strong></summary>

- I built an [evaluation harness](https://github.com/alpeshrocks/agent-eval-harness) with confidence intervals and CI regression checks. The [system overview](https://github.com/alpeshrocks/agentic-ai-portfolio-overview) connects it to my experiments in [retrieval](https://github.com/alpeshrocks/agentic-rag-ablation-benchmark), [memory](https://github.com/alpeshrocks/agent-memory-system), [prompt injection](https://github.com/alpeshrocks/prompt-injection-redteam-guardrails) and [coding agents](https://github.com/alpeshrocks/coding-agent-from-scratch).
- I trained a [small GPT to call tools](https://github.com/alpeshrocks/pytorch-gpt-tool-calling) and built an [MCP server for FPGA tools](https://github.com/alpeshrocks/fpga-toolchain-mcp). [CircuitSense](https://github.com/alpeshrocks/CircuitSense) brings my C++ and Python work into chip design.
- At USC, I worked on the VIBE dashboard for live AV monitoring across 260+ classrooms. I have an MS in Computer Science (Data Science) from USC and a background in data engineering and full-stack development.
- My research includes papers on Unity ML-Agents at IEEE WCONF, bird species recognition at IEEE ASIACON and exoplanet exploration at ICDAI.

</details>

---

I’ve competed in skating at the national level. I also play football and love to travel. I hid five passport stamps in [a walk through Kyoto](https://alpesh.me). Find them all to unlock the moon garden.
