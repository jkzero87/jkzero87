# Juan Bejarano

**Data & AI engineering: local LLM agents, RAG and data pipelines on a single 16 GB GPU.**

## About

I'm based in Bogotá, Colombia, and I study Software Engineering at UNIMINUTO (expected graduation: August 2027). I work as a Data Analyst Intern at Electronic Arts.
Before that, I was an L2 IT support engineer at Amadeus (Splunk, Grafana, ServiceNow) and spent 5 years as a technical trainer at IGT Solutions.
English: advanced.

## Featured projects

| Project | What it is |
|---|---|
| [jira-rag](https://github.com/jkzero87/jira-rag) | On-prem RAG over 59,227 Apache Spark JIRA issues with PostgreSQL + pgvector, an LLM query parser, a reranker and a local 27B model; recall@10 went from 0.55 to 0.78, with 0 invented citations across the 40 evaluation questions. |
| [dsh-desktop-linux](https://github.com/jkzero87/dsh-desktop-linux) | Unofficial Linux x86_64 build of the DeepSeek Harness desktop app (AppImage, installer, CI releases); admitting a pasted 4K image went from 1,110 ms to 602–693 ms. |
| [biblioteca](https://github.com/jkzero87/biblioteca) | Pull-based memory for a local coding agent: SQLite FTS5 cards over its past sessions, served over MCP; a search in the resident process takes a median 0.8 ms on the 1.4 MB index. |
| [es-reasoning-finetune](https://github.com/jkzero87/es-reasoning-finetune) | Why local LLMs spend more tokens in Spanish than in English, and LoRA fine-tuning to reduce it; on MGSM the 27B spends 1.34× the English tokens in Spanish. |
| [local-llm-lab](https://github.com/jkzero87/local-llm-lab) | Measured notes on running a 27B model and a large MoE on one 16 GB GPU; multi-token prediction went from an 8,192 to a 32,768-token context ceiling. |
| [dsh-compaction-select](https://github.com/jkzero87/dsh-compaction-select) | Context-compaction plugin for an agent harness on a local 27B with a 65k window; in a live session it compacted 60,085 tokens down to 28,474 with zero failed compactions. |

## Stack

- **Languages and data:** Python, SQL, PostgreSQL + pgvector, PL/pgSQL, pandas.
- **ML and inference:** llama.cpp, PyTorch, Hugging Face Transformers, sentence-transformers, scikit-learn, Unsloth (LoRA).
- **APIs and infrastructure:** FastAPI, Docker, GitHub Actions.
- **Other:** JavaScript (Node.js agent-harness plugins), Kotlin (Android), OpenCV.

## Contact

Reach me here on GitHub.
