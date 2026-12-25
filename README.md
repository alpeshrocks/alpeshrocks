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
