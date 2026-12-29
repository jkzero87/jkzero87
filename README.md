# Juan Bejarano

**I run AI agents on my own PC, with two 16 GB GPUs, and I measure what I build.**

Starting from a single RTX 5060 Ti in a home PC, and now with two, I put together a local AI agent that I use every day to write and measure software. The model and the agent run on this machine. The GPU code comes from [Basalt](https://github.com/jesdga95/basalt) and the agent started on [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness); my work is what goes around them: a Rust agent engine with its own window and model server, plugins, memory, and a monitor that estimates how long each task will take.

I direct the work, test it in daily use and decide with measurements. AI tools, both my local agent and Claude, help me plan and review, and write most of the code. I'm early in this field, so what didn't work is published too.

**→ Start here: [the journey, from one GPU to a local agent](https://github.com/jkzero87/local-llm-lab/blob/main/JOURNEY.md)** — every number in it links to its source.

## The platform

| Project | What it is |
|---|---|
| [Rustia (dsh-rs)](https://github.com/jkzero87/dsh-rs) | The local coding agent I use every day, in Rust: its own desktop window, agent engine and model server (built on Basalt's GPU code, and as fast as Basalt's own server: 15.5 s against 16.0 s on the same conversation). Two agents can share one job, one per GPU: a plan splits it, each reviews what the other wrote, and a change joins only after its tests pass (combined working time 1.5 to 1.7 times the elapsed time in the first real jobs; still being polished). It manages its own memory: in short sessions, file text read again after being forgotten went from 6.0% (27 sessions) to 1.8% (12); long sessions do not improve yet, and that is what I am working on. It reviews its own changes: 5 real faults in the first 5 reviews, though it still misses some. It began as a rewrite of parts of DeepSeek Harness, each piece measured against the original, and where Rust was not better the original stayed. Early stage, in active development. |
| [local-llm-lab](https://github.com/jkzero87/local-llm-lab) | The lab: models, engines and agent configuration measured on one 16 GB card, plus the agent's tools (task monitor with ETA, MCP bridge, plugins) and the method behind it. |
| [dsh-desktop-linux](https://github.com/jkzero87/dsh-desktop-linux) | Linux build of the DeepSeek Harness desktop app, released through CI; telemetry off by default, and admitting a pasted 4K image went from 1,110 ms to 602–693 ms. |
| [biblioteca](https://github.com/jkzero87/biblioteca) | Memory across sessions for the local agent: SQLite FTS5 cards over its past work, served over MCP. |
| [dsh-compaction-select](https://github.com/jkzero87/dsh-compaction-select) · [dsh-cite-sources](https://github.com/jkzero87/dsh-cite-sources) | Plugins for the agent runtime: context compaction that selects before it summarizes (a fork of dsh-compaction-basic), and citations that link the exact page that was read. |

## Built with it

| Project | What it is |
|---|---|
| [jira-rag](https://github.com/jkzero87/jira-rag) | On-prem RAG over 61,909 Apache Spark JIRA issues with PostgreSQL + pgvector, a reranker and local generation. On 39 questions, which I also used to tune it, over a 59,227-issue snapshot, recall@10 went from 0.54 to 0.77. Its ticket router, an idea from my L2 support work, routes 28.2% of unseen issues on its own with 92.6% of those correct; the doubtful ones go to a person. |
| [es-eval](https://github.com/jkzero87/es-eval) · [es-reasoning-finetune](https://github.com/jkzero87/es-reasoning-finetune) | Do Spanish speakers pay more? Pre-registered measurement (the 27B reasons ~50% longer in Spanish) and, in progress, LoRA fine-tuning against the overhead on the same card. |
| [esp32cam](https://github.com/jkzero87/esp32cam) | A ~$10 camera that recognizes people at the door and talks with them through the local model; nothing goes to the cloud. |

## Open source contributions

- **Basalt (LLM inference engine):** reported a KV-cache ceiling with measurements from my card ([issue #1359](https://github.com/jesdga95/basalt/issues/1359)); it was fixed by [PR #1406](https://github.com/jesdga95/basalt/pull/1406), merged on December 5, 2026.
- **dsh-free-search (search plugin for DeepSeek Harness):** my optional one-tool toolbox was merged in [PR #220](https://github.com/DDDMUC/dsh-free-search/pull/220); with it on, the plugin's prompt and tool schemas go from 2,723 to 884 tokens.
- **DeepSeek Harness:** maintain the unofficial Linux build of its desktop app ([dsh-desktop-linux](https://github.com/jkzero87/dsh-desktop-linux)).

## About

Based in Bogotá, Colombia. I study Software Engineering at UNIMINUTO (expected graduation: August 2027) and work as a Data Analyst Intern at Electronic Arts. Before that I was an L2 IT support analyst at Amadeus (Splunk, Grafana, ServiceNow) and spent 5 years as a technical trainer at IGT Solutions. English: advanced.

**Stack:** Python, SQL, PostgreSQL + pgvector, pandas · llama.cpp, Basalt, PyTorch, Hugging Face, Unsloth (LoRA), scikit-learn · MCP, Node.js (agent plugins), Rust (learning) · Docker, GitHub Actions.

## Other work

- [data-engineer-prep](https://github.com/jkzero87/data-engineer-prep) — data engineering practice (ETL to PostgreSQL, star schema with SCD2), and where my first local agents started.
- [chimi](https://github.com/jkzero87/chimi) — an earlier single-model file agent with approval-gated writes and its own eval suite.
- [lane-detection](https://github.com/jkzero87/lane-detection) — classic computer-vision lane detection.
- University coursework (Android, applied cryptography, secure development, a scikit-learn MLP) is marked "Coursework (UNIMINUTO)" in each repo.

## Contact

[LinkedIn](https://www.linkedin.com/in/juan-camilo-bejarano-triana-3b2536160/) or here on GitHub.
