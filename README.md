# Shreyash Kakde

**AI & Software Engineer | M.S. Computer Science, University of Southern California**

I build AI systems that combine model capabilities with deterministic software, reliable backend services, and measurable evaluation. My interests span agent orchestration, LLM infrastructure, decision engines, and applied machine learning.

[LinkedIn](https://www.linkedin.com/in/shreyash-kakde-718904211) · [Portfolio](https://shreyashkportfolio.netlify.app/) · [Email](mailto:shreyashkakde12@gmail.com)

---

## Featured engineering projects

### [SlackLine](https://github.com/hoax12/SlackLine) — Constraint-aware AI planning

A six-stage planning pipeline that separates model-based ranking and narration from deterministic scheduling, transit verification, and feasibility auditing.

- Indexed BART and Caltrain GTFS schedules in SQLite, with memoized in-memory timetable lookups, bounded repair, and keyless fallback.
- Recorded **0/105 proven hard-constraint violations** for each of the keyless and hybrid planners versus **27/105 (25.7%)** for the LLM-only baseline on feasible development runs.
- Reduced offline cold p50 planning latency from **18.84–28.14 s to 1.70–2.48 s** across three benchmark personas; warm p50 reached **184–236 ms**.

`Python` · `FastAPI` · `SQLite` · `GTFS` · `Gemini` · `Groq` · `React` · `SSE`

[Architecture and setup](https://github.com/hoax12/SlackLine#architecture) · [Benchmark results](https://github.com/hoax12/SlackLine/blob/main/docs/RESULTS.md)

### [PathForward](https://github.com/hoax12/PathForward) — Policy-aware decision engine

A utility assistance screening prototype that uses typed, confirmed facts and versioned YAML policies to produce deterministic screening outcomes, with optional LLM-based fact proposals.

- Built adaptive intake, transactional PostgreSQL session state, fact revisions, and version-pinned policy evaluation.
- Matched **60/60 frozen synthetic reference dispositions**, including **10/10 correct abstentions**; the 20-case holdout was visible during development.
- Recorded **174–244 ms successful-request p95** in two isolated local six-user load tests, completing 84/84 sessions in each run.

`Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `Alembic` · `Docker` · `React` · `k6`

[Demo and setup](https://github.com/hoax12/PathForward) · [Evaluation](https://github.com/hoax12/PathForward/blob/master/docs/EVALUATION.md) · [Performance](https://github.com/hoax12/PathForward/blob/master/docs/PERFORMANCE.md)

### [GeoLens](https://github.com/hoax12/GeoLens) — Resilient multi-agent orchestration

An interactive 3D globe backed by parallel city-intelligence agents and a sequential four-agent planning workflow. Implements provider failover, partial-state recovery, Redis TTL caching, live SSE progress, and per-agent LangSmith tracing.

`LangGraph` · `FastAPI` · `Redis` · `Next.js` · `TypeScript` · `Three.js`

### [ALFIE](https://github.com/hoax12/DO_ALFIE) — Graph-based intelligent tutoring

A state-aware GraphRAG tutoring system with DAG prerequisite enforcement, mastery-driven state transitions, and concept-scoped retrieval.

`Python` · `FastAPI` · `React Flow` · `DigitalOcean Gradient` · `Docker`

### [MedChatbot](https://github.com/hoax12/MedChatbot) — Biomedical language model adaptation

A biomedical Q&A system combining MiniLM embeddings, FAISS retrieval, and QLoRA fine-tuning of Mistral-7B. The repository reports BERTScore F1 of **0.88–0.90** for its fine-tuned RAG configuration, compared with **0.838** for vanilla Mistral-7B.

`PyTorch ecosystem` · `Transformers` · `PEFT` · `QLoRA` · `FAISS` · `Gradio`

Additional project: [FinAgent](https://github.com/hoax12/FinAgent) — multi-agent web search and financial data retrieval.

> Results above are project-reported research or local benchmark measurements. See the linked reports for sample sizes, experimental conditions, baselines, and limitations.

---

## Technical toolkit

| Area | Technologies & engineering practices |
| --- | --- |
| Languages & web | Python, TypeScript, React, Next.js, FastAPI |
| AI systems | LangGraph, LangChain, Gemini, Groq, structured outputs, provider failover |
| ML & retrieval | Transformers, QLoRA, PEFT, FAISS, MiniLM, GraphRAG |
| Backend & data | PostgreSQL, SQLite, Redis, SQLAlchemy, Alembic, REST, SSE |
| Infrastructure | Docker, CI/CD, caching, rate limiting, fault-tolerant workflows |
| Evaluation & observability | pytest, Playwright, k6, LangSmith, BERTScore, golden tests, comparative benchmarks |

## Current focus

- Reliable agentic systems: typed state, bounded recovery, tool orchestration, and deterministic verification.
- AI infrastructure: inference serving, performance profiling, caching, and cost–latency–quality trade-offs.
- Evaluation: reproducible benchmarks, independent checkers, failure analysis, and regression testing.

---

**Interested in AI engineering, ML systems, and backend software engineering opportunities.**  
[Connect on LinkedIn](https://www.linkedin.com/in/shreyash-kakde-718904211)
