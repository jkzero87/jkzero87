# Juan Bejarano

**I'm a Software Engineering student, and I'm learning AI by building with it.**

What hooked me is a simple question: how much can one person get out of AI on a home PC? I've been working on it in my own time, and it is still in progress. Here is what I have so far, with the measurement behind each number.

## Results so far

| What I got | How it was measured |
|---|---|
| **33% more writing speed on the same PC**, with two AI agents sharing one job instead of a single model. I'm still improving how they split the work. | [386 against 291 tokens per second in real work](https://github.com/jkzero87/dsh-rs/blob/main/RESULTS.md#two-agents-against-one-joined-model-2027-01-01). This is writing speed; how much sooner a whole job ends is not measured yet. |
| **55% less waiting between an agent's steps** | [705.5 to 315.6 ms, same real task, 3 runs each side](https://github.com/jkzero87/dsh-rs#in-short) |
| **Replies 8 times faster when switching between two conversations** | [3.10 to 0.38 seconds, median](https://github.com/jkzero87/dsh-rs/blob/main/RESULTS.md#parking-a-conversation-in-ram-2026-12-28) |
| **28% of new support tickets sent to a team with no human, 93% of them right.** The doubtful ones go to a person. The idea comes from my years in IT support. | [28.2% and 92.6%, on real public tickets it had never seen](https://github.com/jkzero87/jira-rag) |
| **68% fewer tokens in an open source search tool** | 2,723 to 884, accepted in [PR #220](https://github.com/DDDMUC/dsh-free-search/pull/220) |
| **A limit I found in an open source AI engine, fixed by its maintainers** | [my report](https://github.com/jesdga95/basalt/issues/1359) and [their fix](https://github.com/jesdga95/basalt/pull/1406) |

## How I'm learning

I try something, measure it, and keep it only if it is better. Plenty of it doesn't work, and that is published too. For example, having the two agents review each other took about 4.5 minutes per job and led to no fixes in 8 reviews, so it is now off by default.

AI tools, both my local agent and Claude, help me plan and review, and write most of the code. I set the goals, test on real work, decide, and learn how it works along the way.

**→ The whole story: [from one graphics card to a local agent](https://github.com/jkzero87/local-llm-lab/blob/main/JOURNEY.md)**

## Projects

| Project | What I wanted to find out | Where it is |
|---|---|---|
| [Rustia (dsh-rs)](https://github.com/jkzero87/dsh-rs) | Can two AI agents work together on one job, on a home PC? | In progress. I use it every day, including to build itself. |
| [jira-rag](https://github.com/jkzero87/jira-rag) | Could AI have helped in my old support job? | Working and measured. It also finds past tickets: the right one is in the first 10 results 77% of the time, up from 54%, on 39 questions I also used to tune it. |
| [es-eval](https://github.com/jkzero87/es-eval) · [es-reasoning-finetune](https://github.com/jkzero87/es-reasoning-finetune) | Does AI cost more in Spanish? With IASOFT, my university's AI research group. | Measured: one open model reasoned about 50% longer in Spanish than in English. In progress: training to close that gap. |
| [dsh-desktop-linux](https://github.com/jkzero87/dsh-desktop-linux) | How do you keep an open source project alive? | I maintain the unofficial Linux version of an AI desktop app. Pasting a large image went from 1.1 seconds to between 0.6 and 0.7. |
| [local-llm-lab](https://github.com/jkzero87/local-llm-lab) | How far can one graphics card go? | My notes and measurements, including the attempts that failed. |
| [biblioteca](https://github.com/jkzero87/biblioteca) | Can an agent remember its past work? | Working: my agent can search what it did in earlier sessions. |
| [esp32cam](https://github.com/jkzero87/esp32cam) | Can a $10 camera greet people at the door? | It recognizes people and talks with them; nothing goes to the cloud. |

<details>
<summary><b>For the technical reader</b></summary>

- **Rustia:** a coding agent in Rust with its own desktop window, agent engine and model server, running an open-weight 35B model on two RTX 5060 Ti 16 GB, one engine per card. The GPU code comes from [Basalt](https://github.com/jesdga95/basalt), and it began as a rewrite of parts of [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), each piece measured against the original; where Rust was not better, the original stayed. A plan splits a job into pieces, and each piece joins only after its tests pass. Its memory improved in short sessions (file text read again after being forgotten: 6.0% to 1.8%), but not yet in long ones.
- **jira-rag:** 61,909 Apache Spark JIRA issues, PostgreSQL + pgvector, an LLM query parser, a reranker and local generation with citations. Recall@10 from 0.54 to 0.77 over a 59,227-issue snapshot.
- **Spanish cost:** pre-registered benchmarks (MGSM, Belebele, MMLU-ProX-Lite) and LoRA fine-tuning on one card.
- **biblioteca:** SQLite FTS5 over past sessions, served over MCP.
- **Agent plugins:** [dsh-compaction-select](https://github.com/jkzero87/dsh-compaction-select) (a fork of dsh-compaction-basic) and [dsh-cite-sources](https://github.com/jkzero87/dsh-cite-sources).
- **Earlier work:** [data-engineer-prep](https://github.com/jkzero87/data-engineer-prep) (ETL to PostgreSQL, star schema with SCD2), [chimi](https://github.com/jkzero87/chimi) (my first file agent, with approval before each write) and [lane-detection](https://github.com/jkzero87/lane-detection) (classic computer vision). University coursework is marked "Coursework (UNIMINUTO)" in each repo.

</details>

## About me

I'm in Bogotá, Colombia. I study at UNIMINUTO and graduate in August 2027. I'm a Data Analyst Intern at Electronic Arts, where I'm learning to bring data from separate sources into one place so teams can use it.

Before that I spent 14+ years with U.S. companies: customer support, five years training large groups, and Level 2 IT support. I know how systems fail in real life and how to explain things clearly. Advanced English.

**I work with:** Python, SQL, PostgreSQL, pandas, Power BI, Microsoft Fabric, Docker, GitHub Actions, LLMs, RAG and MCP. **Learning:** Rust, fine-tuning.

**I'm looking for a remote junior role in AI, automation or data.** The easiest way to reach me is [LinkedIn](https://www.linkedin.com/in/juan-camilo-bejarano-triana-3b2536160/).
