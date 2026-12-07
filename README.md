# Juan Bejarano

**I run complete AI agents on my own PC — one 16 GB GPU — and I measure everything.**

Starting from a single RTX 5060 Ti in a home PC, I built a local AI agent that I use every day to write and measure software, including the tools around the agent itself: the model engine, the agent runtime, plugins, memory, and a monitor that estimates how long each task will take. No cloud: everything runs on this machine.

**→ Start here: [the journey, from one GPU to a local agent](https://github.com/jkzero87/local-llm-lab/blob/main/JOURNEY.md)** — every number in it links to its source.

## The platform

| Project | What it is |
|---|---|
| [local-llm-lab](https://github.com/jkzero87/local-llm-lab) | The lab: models, engines and agent configuration measured on one 16 GB card, plus the agent's tools (task monitor with ETA, MCP bridge, plugins) and the method behind it. |
| [dsh-desktop-linux](https://github.com/jkzero87/dsh-desktop-linux) | Linux build of the DeepSeek Harness desktop app, released through CI; telemetry off by default, and admitting a pasted 4K image went from 1,110 ms to 602–693 ms. |
| [biblioteca](https://github.com/jkzero87/biblioteca) | Memory across sessions for the local agent: SQLite FTS5 cards over its past work, served over MCP. |
| [dsh-compaction-select](https://github.com/jkzero87/dsh-compaction-select) · [dsh-cite-sources](https://github.com/jkzero87/dsh-cite-sources) | Plugins for the agent runtime: context compaction that selects before it summarizes, and citations that link the exact page that was read. |

## Built with it

| Project | What it is |
|---|---|
| [jira-rag](https://github.com/jkzero87/jira-rag) | On-prem RAG over 61,909 Apache Spark JIRA issues with PostgreSQL + pgvector, a reranker and local generation; recall@10 went from 0.55 to 0.78 with 0 invented citations. |
| [es-eval](https://github.com/jkzero87/es-eval) · [es-reasoning-finetune](https://github.com/jkzero87/es-reasoning-finetune) | Do Spanish speakers pay more? Pre-registered measurement (the 27B reasons ~50% longer in Spanish) and LoRA fine-tuning against the overhead, on the same card. |
| [esp32cam](https://github.com/jkzero87/esp32cam) | A ~$10 camera that recognizes people at the door and talks with them through the local model; nothing goes to the cloud. |

## Open source contributions

- **Basalt (LLM inference engine):** reported a KV-cache ceiling with measurements from my card ([issue #1359](https://github.com/jesdga95/basalt/issues/1359)); it was fixed by [PR #1406](https://github.com/jesdga95/basalt/pull/1406), merged on December 5, 2026.
- **DeepSeek Harness:** maintain the unofficial Linux build of its desktop app ([dsh-desktop-linux](https://github.com/jkzero87/dsh-desktop-linux)).

## About

Based in Bogotá, Colombia. I study Software Engineering at UNIMINUTO (expected graduation: August 2027) and work as a Data Analyst Intern at Electronic Arts. Before that I was an L2 IT support engineer at Amadeus (Splunk, Grafana, ServiceNow) and spent 5 years as a technical trainer at IGT Solutions. English: advanced.

**Stack:** Python, SQL, PostgreSQL + pgvector, pandas · llama.cpp, Basalt, PyTorch, Hugging Face, Unsloth (LoRA), scikit-learn · MCP, Node.js (agent plugins), Rust (axum) · Docker, GitHub Actions.

## Other work

- [data-engineer-prep](https://github.com/jkzero87/data-engineer-prep) — data engineering practice (ETL to PostgreSQL, star schema with SCD2), and where my first local agents started.
- [chimi](https://github.com/jkzero87/chimi) — an earlier single-model file agent with approval-gated writes and its own eval suite.
- [lane-detection](https://github.com/jkzero87/lane-detection) — classic computer-vision lane detection.
- University coursework (Android, applied cryptography, secure development, a scikit-learn MLP) is marked "Coursework (UNIMINUTO)" in each repo.

## Contact

Reach me here on GitHub.