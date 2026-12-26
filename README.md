<p align="center">
<a href="https://alpesh.me">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/kyoto-night.png">
    <img src="./assets/kyoto-day.png" width="100%" alt="Alpesh Shinde · AI engineer in Los Angeles · Visit my portfolio at alpesh.me">
  </picture>
</a>
</p>

[Portfolio](https://alpesh.me) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/alpeshshinde/) &nbsp;·&nbsp; [Open source](#open-source) &nbsp;·&nbsp; [Projects](#projects)

I build AI agents and [inference engines](https://github.com/alpeshrocks/llm-inference-engine-cpp). I also trained a GPT from scratch and [designed a processor for it](https://github.com/alpeshrocks/gpt-systemverilog-accelerator). In simulation, all **2,097,152 logits** matched my Python reference bit for bit.

## The $499 refund

[My agent](https://github.com/alpeshrocks/enterprise-ops-agent) read an invoice and tried to issue a **$499 refund**. The person signed in had a **$100 limit**. The gateway [paused the transaction for a finance manager](https://github.com/alpeshrocks/enterprise-ops-agent/blob/main/docs/approval.jpg).

I checked what changed in the database across 27 tasks. With the rules in the prompt alone, Qwen 2.5 Coder 7B broke policy eight times. With the gateway enforcing them, it broke policy **zero times**. It still made [two changes nobody asked for](https://github.com/alpeshrocks/enterprise-ops-agent/blob/main/results/RESULTS.md).

## Open source

I submitted these patches for review.

**[vLLM](https://github.com/vllm-project/vllm/pull/77889)** · What happens if a model stops halfway through writing `get_weather`? I reproduced a case where the parser could turn `<function=get` into a call to `get({})`. My patch drops incomplete calls. **All 20 new tests** failed on the original code and passed with the patch.

**[Google ADK](https://github.com/google/adk-python/pull/8946)** · A workflow returned a valid answer, then failed before scoring. I [traced it to a missing system instruction](https://github.com/google/adk-python/issues/8945) and submitted a fix with a regression test.

**[LlamaIndex](https://github.com/run-llama/llama_index/pull/25144)** · Two MCP clients got separate contexts, yet one could see the other's state. My patch lets each tool call start a fresh workflow.

<details>
<summary><strong>More pull requests and bug reports</strong> · OpenHands, Railtracks, LlamaIndex, Mem0</summary>

- [OpenHands](https://github.com/OpenHands/OpenHands/pull/21082) · Check that the workspace overview shows the exact Git remote even when a parent directory has its own checkout.
- Railtracks · Give [blocking model calls their own thread pool](https://github.com/RailtownAI/railtracks/pull/1962), [retry failed nodes with backups](https://github.com/RailtownAI/railtracks/pull/1963) and [pass labeled examples to the evaluation judge](https://github.com/RailtownAI/railtracks/pull/1964).
- LlamaIndex · [Unwrap SageMaker embeddings](https://github.com/run-llama/llama_index/pull/25147) that arrive with one extra dimension and [resolve a Qianfan dependency conflict](https://github.com/run-llama/llama_index/pull/25146).
- [Mem0 bug report](https://github.com/mem0ai/mem0/issues/8454) · The same expiration date, `2025-W01`, failed on Python 3.10 and stored `2024-12-30` on 3.11 and 3.12.

</details>

<details>
<summary><strong>Technical discussions</strong> · Reproductions, benchmarks and debugging notes</summary>

In a [small Arabic retrieval test](https://github.com/run-llama/llama_index/discussions/25152#discussioncomment-20751906), dense and hybrid search both found the target in the top five for **41 of 48** questions. The identical scores hid a tradeoff. Hybrid search picked up two questions in Modern Standard Arabic and lost two in Saudi-style phrasing. The passages were synthetic.

- **Agents** · [Correlating A2A responses in ADK](https://github.com/google/adk-python/discussions/8724#discussioncomment-20751905) · [Pausing MCP workflows for vendor replies](https://github.com/lastmile-ai/mcp-agent/discussions/360#discussioncomment-20755422)
- **Training and inference** · [Moving a nanochat checkpoint to one GPU](https://github.com/karpathy/nanochat/discussions/689#discussioncomment-20755369) · [Transposing NF4 weights](https://github.com/bitsandbytes-foundation/bitsandbytes/discussions/1591#discussioncomment-20755419) · [How repeated samples pair in Mixup](https://github.com/huggingface/pytorch-image-models/discussions/2494#discussioncomment-20755406) · [Lightning data preparation across GPUs](https://github.com/Lightning-AI/pytorch-lightning/discussions/20625#discussioncomment-20755416)
- **Serving** · [Uvicorn keep-alive and 503s](https://github.com/Kludex/uvicorn/discussions/2939#discussioncomment-20755402) · [Keeping spaCy loaded across .NET calls](https://github.com/explosion/spaCy/discussions/13923#discussioncomment-20755374)
- **Hardware** · [iCE40 input defaults in Icarus](https://github.com/YosysHQ/yosys/discussions/5652#discussioncomment-20755366) · [Cutting an ALU out of an AIGER export](https://github.com/YosysHQ/yosys/discussions/5595#discussioncomment-20755409) · [Questa arguments in a Quartus flow](https://github.com/cocotb/cocotb/discussions/5342#discussioncomment-20755421)

</details>

[All submitted pull requests ↗](https://github.com/search?q=author%3Aalpeshrocks+is%3Apr+is%3Apublic+-user%3Aalpeshrocks&type=pullrequests)

## Projects

### Agents and reliability

I killed workers **388 times** across 200 scripted runs of my [workflow engine](https://github.com/alpeshrocks/durable-agent-orchestrator#measured). Every run matched its uninterrupted counterpart. When I changed the idempotency key on each retry, [all 20 control runs duplicated a send](https://github.com/alpeshrocks/durable-agent-orchestrator/blob/main/results/chaos/report.md).

[Evaluation harness](https://github.com/alpeshrocks/agent-eval-harness) · [MCP fault injection](https://github.com/alpeshrocks/mcp-fault-injection-proxy) · [Policy compiler](https://github.com/alpeshrocks/agent-policy-compiler) · [Coding agent](https://github.com/alpeshrocks/coding-agent-from-scratch)

<details>
<summary>Agent memory, tool use and coordination</summary>

- [Memory across sessions](https://github.com/alpeshrocks/agent-memory-system) · Compare Markdown, vector search and a temporal graph on what to remember and forget.
- [Workflow compiler](https://github.com/alpeshrocks/agent-workflow-jit-compiler) · Turn repeated steps into Python and check when those shortcuts stop working.
- [Multi-agent scaling](https://github.com/alpeshrocks/multi-agent-scaling-benchmark) · Compare splitting the work with voting under a shared token budget.
- [Prompt injection tests](https://github.com/alpeshrocks/prompt-injection-redteam-guardrails) · Measure how six defenses affect an agent's ability to finish the original task.

[How the agent projects fit together](https://github.com/alpeshrocks/agentic-ai-portfolio-overview)

</details>

### Data and retrieval

I asked [Qwen 2.5 Coder 7B](https://github.com/alpeshrocks/data-analyst-agent#results) the same 42 business questions across five warehouse setups. Fixed rules for cleaning the data led to **21 correct answers**. The agent I built to write those rules managed 11 on its own and 9 with company definitions.

[![Correct answers out of 42 for Qwen 2.5 Coder 7B. Raw tables 4, agent with definitions 9, agent alone 11, fixed rules 21, hand-written SQL 31.](./assets/warehouse.svg)](https://github.com/alpeshrocks/warehouse-semantic-layer-agent#what-i-found)

[One decision about test customers](https://github.com/alpeshrocks/warehouse-semantic-layer-agent#what-i-found) explained 13 wrong answers. The agent removed the customers but kept their orders and tickets.

[Version-aware Git search](https://github.com/alpeshrocks/version-aware-git-rag) · [Retrieval over FPGA docs](https://github.com/alpeshrocks/agentic-rag-ablation-benchmark) · [Long context vs. BM25](https://github.com/alpeshrocks/recursive-llm-long-context) · [CodeAtlas](https://github.com/alpeshrocks/code-atlas-rag)

### Inference and hardware

On my M3, [six-layer Llama decoding](https://github.com/alpeshrocks/llm-inference-engine-cpp#what-i-found) went from **258 to 885 tokens/s** with four threads, ARM NEON and 4-bit weights. On a T4, [routing by shared prefix](https://github.com/alpeshrocks/llm-prefix-aware-router#what-i-found) cut p95 time to first token from **1,585 ms to 392 ms** across two vLLM workers. Throughput barely changed.

[Triton kernels](https://github.com/alpeshrocks/llm-triton-kernels) · [KV cache compression](https://github.com/alpeshrocks/llm-kv-cache-compression) · [Quantization](https://github.com/alpeshrocks/llm-quantization-lab) · [Serving under load](https://github.com/alpeshrocks/llm-inference-benchmark)

<details>
<summary>Decoding experiments and chip design</summary>

- [Constrained decoding](https://github.com/alpeshrocks/llm-constrained-decoding) · Qwen 2.5 1.5B passed 6 of 6 schema checks with constraints and 0 of 6 without them on a T4.
- [Speculative decoding](https://github.com/alpeshrocks/llm-speculative-decoding) · Adding a 0.5B draft model to Qwen 2.5 3B took throughput from 17.0 to 17.5 tokens/s at batch size one on a T4.
- [Inference server simulator](https://github.com/alpeshrocks/agent-llm-inference-server) · Compare prefix reuse for agent and chat requests under memory pressure.
- [SystemVerilog GPT](https://github.com/alpeshrocks/gpt-systemverilog-accelerator#what-i-found) · Compare 16 and 64 parallel lanes on the same 512 tokens from a 3.4M-parameter GPT.
- [Formal verification](https://github.com/alpeshrocks/verilog-llm-formal-verification) · One planted Verilog bug passed both simulation testbenches. An equivalence check caught it.

[FPGA tools over MCP](https://github.com/alpeshrocks/fpga-toolchain-mcp) · [CircuitSense timing and floorplanning](https://github.com/alpeshrocks/CircuitSense)

</details>

### Training and model behavior

I trained [a GPT and a masked diffusion model](https://github.com/alpeshrocks/masked-diffusion-vs-gpt#what-i-found) with 3.4M parameters each. On 32-token gaps, GPT recovered **5.1%** of the original tokens. Diffusion recovered **3.3%** despite seeing both sides of the gap.

[GPT tool calling](https://github.com/alpeshrocks/pytorch-gpt-tool-calling) · [Reward hacking](https://github.com/alpeshrocks/rl-reward-hacking-benchmark) · [Learning to ask for clarification](https://github.com/alpeshrocks/grpo-clarification-alignment)

<details>
<summary>Confidence, hidden states and decision models</summary>

- Can a linear probe predict [an incorrect answer](https://github.com/alpeshrocks/llm-uncertainty-linear-probe) or [a bad tool call](https://github.com/alpeshrocks/llm-tool-call-activation-probe) before the model acts?
- Can a [single forward pass](https://github.com/alpeshrocks/prefill-decision-transformer) choose among actions without generating JSON?
- How do [different rewards affect calibration](https://github.com/alpeshrocks/calibrated-decision-rl)? I combined that work with parallel decisions in [Open JEV](https://github.com/alpeshrocks/open-jev-decision-llm).

</details>

<details>
<summary><strong>Applied AI</strong> · Supply chains, data access and deployment</summary>

- [Freight claims workbench](https://github.com/alpeshrocks/ops-copilot-workbench) · Trace decisions back to exact lines in the source documents.
- [Operational data integration](https://github.com/alpeshrocks/operational-ontology-fusion) · Resolve conflicting records across four synthetic feeds and preserve the source of each field.
- [Privacy gateway](https://github.com/alpeshrocks/enterprise-pii-dlp-gateway) · Replace sensitive fields with tokens before a model sees them.
- [Shadow deployment](https://github.com/alpeshrocks/ai-shadow-deployment-gate) · Compare triage models with existing rules using the cost of each kind of error.

[Benchmark reports and three pilot playbooks](https://github.com/alpeshrocks/fde-portfolio-and-playbooks)

</details>

<details>
<summary><strong>USC, research and life outside the terminal</strong></summary>

I earned my MS in Computer Science (Data Science) at USC, where I worked on the VIBE dashboard for live AV monitoring across 260+ classrooms. My research includes papers on Unity ML-Agents at IEEE WCONF, bird species recognition at IEEE ASIACON and exoplanet exploration at ICDAI.

For fun, I wrote [a Go engine with Monte Carlo tree search](https://github.com/alpeshrocks/Alpha_GO_Lite) and [a 3D route optimizer](https://github.com/alpeshrocks/AeroTSP-3D) with an interactive plot.

I've competed in skating at the national level. I also play football and love to travel.

</details>

---

[Take a walk through Kyoto ↗](https://alpesh.me) &nbsp; I hid five passport stamps along the way. Find them all to unlock the moon garden.

<a href="https://alpesh.me"><img width="100%" src="./assets/kyoto-express.svg" alt="A train crosses a river in Kyoto at dusk. Explore my interactive portfolio."></a>
