# Hi, I'm Alpesh 👋

**I build AI agents, and the parts around them that make them safe to use: evals, permissions, approvals and crash recovery.**

MS in Computer Science (Data Science), University of Southern California. Background in data engineering and full-stack development.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![SQL](https://img.shields.io/badge/SQL-003B57?logo=postgresql&logoColor=white)
![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?logo=apacheairflow&logoColor=white)

## Agents tested with real models

Working apps with a web interface, scored on a local 7B model. Each README lists every failure, not only the wins.

| Project | What it does | What I found |
| --- | --- | --- |
| [enterprise-ops-agent](https://github.com/alpeshrocks/enterprise-ops-agent) | Handles customer requests across a CRM, billing and support, with permissions, manager approval and an audit log | Rules written only in the prompt were broken 8 times in 27 tasks. The same rules enforced by the server were never broken. |
| [data-analyst-agent](https://github.com/alpeshrocks/data-analyst-agent) | Answers business questions by writing SQL over a messy warehouse | The same model went from 4 to 31 correct answers out of 42 when the data was modelled clearly. |

## Agent engineering

Eight repositories that work as one system. The evaluation harness scores the other seven.

| Project | What it does | Measured result |
| --- | --- | --- |
| [agent-eval-harness](https://github.com/alpeshrocks/agent-eval-harness) | Runs any agent on a task suite and flags regressions | Confidence intervals on every score, and a pass/fail gate for CI |
| [durable-agent-orchestrator](https://github.com/alpeshrocks/durable-agent-orchestrator) | Multi-agent workflows that survive crashes and wait for a human | 200 of 200 runs resumed correctly after 388 forced kills, with no duplicated side effects |
| [coding-agent-from-scratch](https://github.com/alpeshrocks/coding-agent-from-scratch) | Terminal coding agent with a sandbox, no framework | A verification gate cut false "done" claims from 12 of 12 to 4 of 12 |
| [injection-redteam-guardrails](https://github.com/alpeshrocks/injection-redteam-guardrails) | Prompt-injection tests and defences | Layered defences cut worst-case attack success from 100% to 11.4% |
| [fpga-toolchain-mcp](https://github.com/alpeshrocks/fpga-toolchain-mcp) | MCP server for open-source chip design tools | Results 20.7 times smaller than the raw tool logs |
| [agentic-rag-measured](https://github.com/alpeshrocks/agentic-rag-measured) | Retrieval where each technique has to earn its place | Only 1 of 10 comparisons showed a clear gain, and the README says so |
| [agent-memory-system](https://github.com/alpeshrocks/agent-memory-system) | Long-term memory with rules for writing, recalling and forgetting | 72% of answers supported using 54 tokens, against 363 for full history |
| [gpt-from-scratch-toolcalling](https://github.com/alpeshrocks/gpt-from-scratch-toolcalling) | A 3.4M-parameter GPT trained on a laptop to call tools | 100% valid JSON with constrained decoding |

Most results in this table come from scripted or simulated agents, which test the machinery rather than a language model. Each README says exactly what was run and what was not. Start with the [system overview](https://github.com/alpeshrocks/portfolio-profile).

## Products and earlier work

- **[CircuitSense](https://github.com/alpeshrocks/CircuitSense)**: a small chip-analysis pipeline in C++ and Python, with an agent that uses tools to suggest design improvements.
- **VIBE Dashboard**, USC ITS: live microphone and AV monitoring for more than 260 classrooms, built with React, Node.js, MongoDB and Power BI.
- **[LA Food Scenes](https://github.com/alpeshrocks/LA_food_scenes)**: restaurant trends gathered from several public sources.

## Research and certifications

- Papers at IEEE WCONF 2024 (Unity ML-Agents), IEEE ASIACON 2024 (bird species recognition) and ICDAI 2024 (exoplanet exploration).
- Microsoft certifications: DP-100, DP-203, AI-203 and PL-300.

## Away from the keyboard

National-level skater, football player and traveller. I also started a grocery delivery service that supported families during the COVID-19 lockdowns.

*Build things that matter. Leave systems better than you found them.*
