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
| [llm-constrained-decoding](https://github.com/alpeshrocks/llm-constrained-decoding) | Python, C++20 NEON (Colab T4) | At 128,256 tokens on M3, split-vocab cached masking dropped latency from **8.88 ms** to **10.0 µs** p50 (C++20 NEON apply **10.4 µs**, **6.3x** vs. NumPy). On `Qwen2.5-1.5B-Instruct` on a T4, unconstrained output passed **0/6** schemas while `xgrammar_split_jump` passed **6/6** and cut forward passes by **53.7%** to **71.4%**. |
| [llm-prefix-aware-router](https://github.com/alpeshrocks/llm-prefix-aware-router) | C++20, Python `asyncio`, `vLLM` (Colab T4) | Native radix-prefix lookup took **0.500 µs** P50 across 10k prefixes on M3. Against two live `vLLM` `Qwen2.5-0.5B-Instruct` workers on a T4 (40/40 requests each), `prefix_radix` cut TTFT P95 from **1,584.9 ms** to **391.5 ms** (**4.05x** lower) vs. `round_robin` (P50 **279.8** to **232.8 ms**). |
| [llm-speculative-decoding](https://github.com/alpeshrocks/llm-speculative-decoding) | Python, PyTorch (Colab T4) | Lossless rejection sampling matched the oracle (`TVD=0.0032`, `p=0.7124`), prompt lookup cut code-edit passes **3.64x**, and tree `2x2x1` beat linear `K=3` (**2.79** vs. **2.52** accepted/round). On `Qwen2.5-3B` + `0.5B` on a T4, end-to-end `B=1` `K=4` hit **17.54** vs. **17.02 tok/s** AR, and batched step ratios peaked at **1.53x** (`B=4, K=2`) before flipping to **0.99x** at `B=16, K=6`. |
| [llm-triton-kernels](https://github.com/alpeshrocks/llm-triton-kernels) | Triton, PyTorch (Colab T4) | Four `@triton.jit` kernels measured live on a T4 against PyTorch eager and `torch.compile`: `paged_attention` ran **57.9x** faster than eager (**75.0 GB/s**, **1.79 ms**), `rmsnorm_rope` **5.7x** faster (**99.0 GB/s**, **0.34 ms**, **1.34x** vs. compile), `w4a16_gemv` **3.51x** faster (**0.69 ms**, **1.08x** vs. compile), and `flash_attention` **1.59x** faster (**8.36 ms**). |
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
