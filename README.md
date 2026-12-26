# AI Engineering Journey

A 22-week structured engineering log documenting my progression from core Python and computer science fundamentals to building evaluated, secure, production-grade AI systems.

**Focus:** Applied AI Engineering, Scalable Backends, Hybrid RAG, Autonomous Agents, and LLMOps.

---

## Flagship Projects

| Project | Architecture & Stack | Status | Links |
| :--- | :--- | :--- | :--- |
| **Hybrid-RAG Knowledge Engine** | FastAPI, Qdrant / pgvector, BM25, Reranker, Ragas Evals, Streaming UI | Planned (Week 13) | — |
| **Guarded Multi-Agent Platform** | LangGraph, FastMCP, HITL, Webhooks, OWASP Guardrails | Planned (Week 17) | — |
| **Self-Hosted AI Microservice** | Fine-Tuned Qwen/Llama, vLLM, LiteLLM, RedisVL, Langfuse | Planned (Week 20) | — |

---

## Progress Overview

**Completed:** `0 / 22 Weeks`

| Phase | Domain | Weeks | Status |
| :--- | :--- | :--- | :--- |
| **01** | Python Foundations, Clean Code & Git | 01–03 | In Progress |
| **02** | Production Python, Essential DSA & ML Intuition | 04–06 | Pending |
| **03** | Backend Engineering, PostgreSQL, Redis & Docker | 07–09 | Pending |
| **04** | LLM Engineering, Data Pipelines, Hybrid RAG & Evals | 10–13 | Pending |
| **05** | Autonomous Agents, MCP, Automation & AI Security | 14–17 | Pending |
| **06** | Open-Source LLMs, Fine-Tuning, LLMOps & Deployment | 18–22 | Pending |

---

## Weekly Roadmap & Tracker

### Phase 01 — Python Foundations, Clean Code & Git
- [ ] **Week 01:** Dev Setup (`uv`, `ruff`), Git/GitHub, Core Logic & Loops — *Deliverable: CLI Expense & Text Analyzer*
- [ ] **Week 02:** Data Structures, Functions (`*args`/`**kwargs`), Exceptions, Files & JSON — *Deliverable: JSON CLI Task Manager*
- [ ] **Week 03:** Object-Oriented Programming (OOP), Modularity & PEP-8 — *Deliverable: Multi-file OOP Inventory System*

### Phase 02 — Production Python, Essential DSA & ML Intuition
- [ ] **Week 04:** Memory Model, Generators, Decorators, Pydantic V2 & `asyncio` — *Deliverable: Async API Fetcher with Validation*
- [ ] **Week 05:** Essential DSA (Arrays, HashMaps, LRU Cache, Trees, Trie, Heaps, Graphs/DAG) — *Deliverable: 60–80 Solved Problems*
- [ ] **Week 06:** Math Intuition, NumPy/Pandas, Classical ML (Scikit-Learn/XGBoost) & PyTorch Basics — *Deliverable: Tabular Prediction Model*

### Phase 03 — Backend Engineering, Databases & Docker
- [ ] **Week 07:** FastAPI Architecture, Dependency Injection, SSE Streaming, WebSockets & JWT Auth — *Deliverable: Modular Streaming Backend*
- [ ] **Week 08:** PostgreSQL, Joins/CTEs, Indexing (`EXPLAIN ANALYZE`), Async SQLAlchemy 2.0 & Alembic — *Deliverable: Async CRUD & Auth API*
- [ ] **Week 09:** Redis Caching, Rate Limiting, Background Queues (ARQ/Celery), Pytest & Docker Compose — *Deliverable: Containerized Backend*

### Phase 04 — LLM Engineering, Data Pipelines, RAG & Evals
- [ ] **Week 10:** LLM Internals, Reasoning Models, Context Engineering, Prompt Caching & Structured Outputs — *Deliverable: Multimodal Extractor API*
- [ ] **Week 11:** Data Ingestion (Docling/OCR), Chunking, Embeddings, `pgvector` & Qdrant — *Deliverable: Automated Ingestion & Vector API*
- [ ] **Week 12:** Hybrid Search (Dense + BM25 + RRF), Cross-Encoder Reranking & Citations — *Deliverable: Grounded Hybrid RAG Engine*
- [ ] **Week 13:** Evaluation-Driven Development (`Ragas`/`DeepEval`, LLM-as-a-Judge) & Streaming UI — *Milestone: Flagship Project 01*

### Phase 05 — Autonomous Agents, MCP, Automation & AI Security
- [ ] **Week 14:** Pure Python ReAct Agent, LangGraph (`StateGraph`), PydanticAI & Reflection Loops — *Deliverable: Self-Correcting Text-to-SQL Agent*
- [ ] **Week 15:** Persistence (`AsyncPostgresSaver`), Human-in-the-Loop (HITL), Long-Term Memory & Multi-Agent Patterns — *Deliverable: Persistent Ops Agent*
- [ ] **Week 16:** Model Context Protocol (`FastMCP`), Event-Driven Automation (Webhooks/n8n) & Sandboxes — *Deliverable: Custom MCP Server + Workflow*
- [ ] **Week 17:** OWASP Top 10 for LLMs, Prompt Injection Defense, Guardrails & PII Redaction (Presidio) — *Milestone: Flagship Project 02*

### Phase 06 — Open-Source LLMs, Fine-Tuning, LLMOps & Cloud Deployment
- [ ] **Week 18:** Hugging Face, Ollama/`llama.cpp`, Quantization (GGUF/AWQ) & LoRA/QLoRA Fine-Tuning — *Deliverable: Fine-Tuned Model + Benchmarks*
- [ ] **Week 19:** High-Throughput Serving (`vLLM`), Semantic Caching (`RedisVL`) & Gateway (`LiteLLM`) — *Deliverable: Multi-Model AI Gateway*
- [ ] **Week 20:** LLMOps Observability, Tracing & Prompt Versioning (`Langfuse`) — *Milestone: Flagship Project 03*
- [ ] **Week 21:** Linux, Nginx/SSL, CI/CD (GitHub Actions + Eval Gate) & Cloud/GPU Deployment — *Deliverable: 3 Live Public Deployments*
- [ ] **Week 22:** AI System Design, Top 50 DSA Revision, Case Studies & Interview Prep — *Deliverable: Production Portfolio Polish*

---

## Repository Structure

```text
AI-Engineering-Journey/
├── phase-01-python-foundations/
├── phase-02-advanced-python-dsa-ml/
├── phase-03-backend-databases-docker/
├── phase-04-llm-rag-evals/
├── phase-05-agents-mcp-security/
├── phase-06-finetuning-llmops-deploy/
└── README.md
```

---

## Engineering Standards
- **No AI Autocomplete (Weeks 01–06):** Core Python, OOP, and DSA written from scratch to build strong debugging fundamentals.
- **Evaluation-First:** RAG and agentic workflows are benchmarked on accuracy, latency, and token cost.
- **Reproducible Code:** Every module uses `uv` for dependency management and `ruff` for formatting.

---

## Contact
- **LinkedIn:** [linkedin.com/in/habibullasonet](https://linkedin.com/in/habibullasonet)
- **X:** [@habibullasonet](https://x.com/habibullasonet)