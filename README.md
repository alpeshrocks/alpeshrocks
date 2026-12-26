<p align="center">
<a href="https://alpesh.me">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/kyoto-night.png">
    <img src="./assets/kyoto-day.png" width="100%" alt="Alpesh Shinde · AI engineer in Los Angeles · Visit my portfolio at alpesh.me">
  </picture>
</a>
</p>

[Portfolio](https://alpesh.me) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/alpeshshinde/) &nbsp;·&nbsp; [Open source](#open-source) &nbsp;·&nbsp; [Public PRs](https://github.com/search?q=author%3Aalpeshrocks+is%3Apublic&type=pullrequests)

I build AI agents and [inference engines](https://github.com/alpeshrocks/llm-inference-engine-cpp). My favorite part is finding out where they break.

## The $499 refund

[My agent](https://github.com/alpeshrocks/enterprise-ops-agent) read an invoice and tried to issue a **$499 refund**. The person signed in had a **$100 limit**. The gateway paused the transaction and [asked a finance manager to decide](https://github.com/alpeshrocks/enterprise-ops-agent/blob/main/docs/approval.jpg).

I ran 27 tasks with Qwen 2.5 Coder 7B and checked what changed in the database. With the rules in the prompt alone, the model broke policy eight times. With the gateway enforcing them, it broke policy **zero times**. It still made [two changes nobody asked for](https://github.com/alpeshrocks/enterprise-ops-agent/blob/main/results/RESULTS.md).

## Experiments

**[What if a worker crashes after sending a message?](https://github.com/alpeshrocks/durable-agent-orchestrator#measured)**
I killed workers **388 times** across 200 scripted runs. All 200 matched the uninterrupted runs, with no duplicate sends in the mock ledger. When I changed the idempotency key on each retry, [all 20 control runs duplicated the send](https://github.com/alpeshrocks/durable-agent-orchestrator/blob/main/results/chaos/report.md).

**[Can my own processor run my GPT?](https://github.com/alpeshrocks/gpt-systemverilog-accelerator#what-i-found)**
I built the processor in SystemVerilog and ran a 3.4M-parameter GPT in simulation. All **2,097,152 logits** matched the integer reference model bit for bit.

**[Does the SQL schema change the answer?](https://github.com/alpeshrocks/data-analyst-agent#results)**
Qwen answered **4 of 42** questions correctly on raw tables. Written definitions got it to **8**. Clean SQL views got it to **31**.

<details>
<summary><strong>Inference benchmarks · C++, Triton, vLLM</strong></summary>

- [C++20 Llama engine](https://github.com/alpeshrocks/llm-inference-engine-cpp#what-i-found) · On my M3, a six-layer model went from 258 tokens/s with scalar FP32 to **885 tokens/s** with four threads, NEON and Q4_0 weights.
- [Prefix-aware routing](https://github.com/alpeshrocks/llm-prefix-aware-router#what-i-found) · Across two vLLM workers on a T4, routing by shared prefix cut p95 time to first token from **1,585 ms to 392 ms**. Throughput barely changed.
- [Constrained decoding](https://github.com/alpeshrocks/llm-constrained-decoding) · Qwen 2.5 1.5B passed **6 of 6** schema checks with constraints and **0 of 6** without them on a T4.
- [Speculative decoding](https://github.com/alpeshrocks/llm-speculative-decoding) · Adding a 0.5B draft model to Qwen 2.5 3B took throughput from 17.0 to 17.5 tokens/s on a T4 at batch size one.

More benchmarks · [Triton kernels](https://github.com/alpeshrocks/llm-triton-kernels) · [KV cache compression](https://github.com/alpeshrocks/llm-kv-cache-compression) · [Quantization](https://github.com/alpeshrocks/llm-quantization-lab) · [Serving under load](https://github.com/alpeshrocks/llm-inference-benchmark) · [Simulated prefix reuse](https://github.com/alpeshrocks/agent-llm-inference-server)

</details>

<details>
<summary><strong>Training, evaluations and chip design</strong></summary>

I trained [a GPT and a masked diffusion model](https://github.com/alpeshrocks/masked-diffusion-vs-gpt#what-i-found) from scratch with 3.4M parameters each. On 32-token gaps, GPT recovered 5.1% of the original tokens. Diffusion recovered 3.3% despite seeing both sides of each gap.

My [evaluation harness](https://github.com/alpeshrocks/agent-eval-harness) tracks regressions with confidence intervals. The [system overview](https://github.com/alpeshrocks/agentic-ai-portfolio-overview) connects it to experiments in [retrieval](https://github.com/alpeshrocks/agentic-rag-ablation-benchmark), [memory](https://github.com/alpeshrocks/agent-memory-system), [prompt injection](https://github.com/alpeshrocks/prompt-injection-redteam-guardrails) and [coding agents](https://github.com/alpeshrocks/coding-agent-from-scratch).

I also trained [a GPT to call tools](https://github.com/alpeshrocks/pytorch-gpt-tool-calling) and built [an MCP server for FPGA tools](https://github.com/alpeshrocks/fpga-toolchain-mcp) and [CircuitSense](https://github.com/alpeshrocks/CircuitSense).

</details>

## Open source

I submitted these fixes for review.

- [vLLM #77889](https://github.com/vllm-project/vllm/pull/77889) · Drop an unfinished tool call if generation stops halfway through its name.
- [Google ADK #8946](https://github.com/google/adk-python/pull/8946) · Preserve the workflow’s answer during evaluation when an agent has no system instruction.
- [LlamaIndex #25144](https://github.com/run-llama/llama_index/pull/25144) · Let each MCP tool call start a fresh workflow so calls can keep their state separate.

<details>
<summary><strong>USC, research and life outside the terminal</strong></summary>

I earned my MS in Computer Science (Data Science) at USC, where I worked on the VIBE dashboard for live AV monitoring across 260+ classrooms. My research includes papers on Unity ML-Agents at IEEE WCONF, bird species recognition at IEEE ASIACON and exoplanet exploration at ICDAI.

I've competed in skating at the national level. I also play football and love to travel.

</details>

---

[Take a walk through Kyoto ↗](https://alpesh.me) &nbsp; I hid five passport stamps along the way. Find them all to unlock the moon garden.

<a href="https://alpesh.me"><img width="100%" src="./assets/kyoto-express.svg" alt="A train crosses a river in Kyoto at dusk. Explore my interactive portfolio."></a>
