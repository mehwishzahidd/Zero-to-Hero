# 🧗 Zero → Infrastructure / ML Inference SWE

A step-by-step path from **"what is programming?"** to being ready for an **Anthropic /
OpenAI-style infrastructure and inference SWE interview**. It assumes you know nothing yet.

## 🟢 Start here

1. Read [`LEARNING_GUIDE.md`](./LEARNING_GUIDE.md) (10 minutes) and install the tools in its §10.
2. If "terminal", "server" or "CPU" are fuzzy words, do
   [Stage 00](./stages/00_how_computers_work/) first (2–3 weeks). If you already know some
   programming, use [`PLACEMENT.md`](./PLACEMENT.md) to find your stage.
3. Run your first program:
   ```bash
   python3 stages/01_python/01_hello_world.py
   ```
4. Work through the [Stage 01](./stages/01_python/) lessons in order, then its exercises:
   ```bash
   python3 stages/01_python/exercises/check.py
   ```
5. When the checker is all green, tick Stage 01 in [`PROGRESS.md`](./PROGRESS.md), commit, and
   open the next stage.

**That's the whole method: one stage at a time, code every day, and build the project.**
Everything you need for a stage is on that stage's page.

---

## 🚦 The learning order

| Step | Stage | Roadmap groups | Project |
|---|---|---|---|
| 0 | [`00_how_computers_work`](./stages/00_how_computers_work/) — the on-ramp (2–3 weeks) | — | — |
| 1 | [`01_python`](./stages/01_python/) — runnable lessons 🟢 | 1 | P1 Python programs |
| 2 | [`02_programming`](./stages/02_programming/) — classes, files, regex, stdlib, testing 🟢 | 1, 3 | P1 |
| 3 | [`03_dsa`](./stages/03_dsa/) — data structures & algorithms | 2, 34 | LRU cache v1 |
| 4 | [`04_git_linux`](./stages/04_git_linux/) — Git, GitHub, shell, Linux | 1 | — |
| 5 | [`05_sql_databases`](./stages/05_sql_databases/) — SQL, schema design, indexes | 9 | — |
| 6 | [`06_backend`](./stages/06_backend/) — APIs, FastAPI, Postgres, testing | 4, 8 | P2 REST API + Postgres |
| 7 | [`07_networking`](./stages/07_networking/) — TCP, HTTP, URLs, DNS | 7 | — |
| 8 | [`08_operating_systems`](./stages/08_operating_systems/) — processes, threads, memory | 5 | — |
| 9 | [`09_concurrency`](./stages/09_concurrency/) — threads, asyncio, locks, deadlocks 🚨 | 6, 33 | P3 crawler · P5 thread-safe LRU |
| 10 | [`10_caching_queues_workers`](./stages/10_caching_queues_workers/) — Redis, queues, reliability | 10, 11, 12 | P4 DAG scheduler · P6 webhooks |
| 11 | [`11_system_design`](./stages/11_system_design/) — the repeatable process 🚨 | 13, 14, 31, 39 | — |
| 12 | [`12_distributed_systems`](./stages/12_distributed_systems/) — consensus, replication, time 🚨 | 15 | P7 mini DB · P8 job queue |
| 13 | [`13_production_infra`](./stages/13_production_infra/) — Docker, k8s, cloud, CI/CD, observability, security | 16–19, 35, 36 | — |
| 14 | [`14_ml_fundamentals`](./stages/14_ml_fundamentals/) — training vs inference, neural nets | 20 | — |
| 15 | [`15_transformers`](./stages/15_transformers/) — tokens, attention, context window | 20 | — |
| 16 | [`16_gpus`](./stages/16_gpus/) — VRAM, bandwidth, kernels | 22 | — |
| 17 | [`17_llm_inference`](./stages/17_llm_inference/) — prefill/decode, serving, streaming, metrics | 21, 26, 27, 30 | P9 inference API |
| 18 | [`18_batching_kvcache_scheduling`](./stages/18_batching_kvcache_scheduling/) — the heart of it 🚨🚨 | 23, 24, 25, 32 | P10 LLM scheduler |
| 19 | [`19_multi_gpu_inference`](./stages/19_multi_gpu_inference/) — parallelism, collectives, optimization | 28, 29 | — |
| 20 | [`20_mock_interviews`](./stages/20_mock_interviews/) — behavioral, communication, project deep dive, values & safety, mock loops | 37, 38, 39 | 🔥 |
| 21 | [`21_beyond`](./stages/21_beyond/) — optional extras: Go/Rust, computer architecture, math, gRPC, Linux perf, storage, search, open source | — | — |

🟢 = has runnable lessons and an auto-grader. The other stages are guides: a plain-English
intro, a time estimate, modules in order, resources, exercises, a checkpoint and a project.

How long it takes: see [Milestones](./ROADMAP.md#-milestones-at-2025-hoursweek-from-true-zero).

---

## 📂 Other pages, for when you need them

| When | Open |
|---|---|
| You want to see the destination | [`ROADMAP.md`](./ROADMAP.md): all 40 skill groups, milestones, interview rounds |
| You finish a stage | [`PROGRESS.md`](./PROGRESS.md): the checklist |
| You start a project | [`PROJECTS.md`](./PROJECTS.md) for what to build, [`projects/`](./projects/) for the folder to build it in |
| You start LeetCode (after Stage 01/02) | [`LEETCODE.md`](./LEETCODE.md) |
| A word makes no sense | [`GLOSSARY.md`](./GLOSSARY.md) |
| You want one course or book per stage | [`RESOURCES.md`](./RESOURCES.md) |
| You want to use Claude or ChatGPT to learn | [`AI_TUTOR.md`](./AI_TUTOR.md) |
| You want to know the cost | [`BUDGET.md`](./BUDGET.md) |
| You're ready to apply for jobs (Stage 10) | [`YEAR_ONE_JOB.md`](./YEAR_ONE_JOB.md) |
| You want somewhere to write | [`notes/`](./notes/): journal, stories, redo list, questions |

Shortcuts: `make check` runs the graders, `make lessons` runs every lesson, `make attack` tests
your projects, and `make anki` rebuilds the flashcards in `anki/`.
