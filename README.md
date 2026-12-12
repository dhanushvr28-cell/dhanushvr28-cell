# Hi, I'm Dhanush 👋

**Aspiring AI/ML Engineer** · open to roles — I build LLM applications that are measured, not just demoed: RAG systems, tool-using agents and fine-tuned classifiers, each shipped with an evaluation harness, tests and an API.

- 🔍 Focus: retrieval-augmented generation, agentic workflows, LLM evaluation, efficient fine-tuning (LoRA)
- 🧪 Habit: every project reports its own numbers — and its caveats
- 📫 Reach me: [LinkedIn](https://www.linkedin.com/in/dhanush-v-r-6a9a76330/)

---

## AI infrastructure & systems

Three projects about the engineering *around* the model: retrieval quality, agent orchestration and serving reliability. All three run offline with zero API keys for tests and CI, and plug into real providers through env vars.

| Project | What it shows | Key result |
|---|---|---|
| 🔎 [**Production RAG System**](https://github.com/dhanushvr28-cell/production-rag-system) | Hybrid search (BM25 + vectors) fused with RRF → reranking → cited answers, with a refusal guardrail when retrieval is weak and an eval harness that **gates CI** | Recall@4 / MRR / nDCG = **1.00** on the bundled 12-question set, plus 11 tests |
| 🕸️ [**Multi-Agent Orchestrator**](https://github.com/dhanushvr28-cell/multi-agent-orchestrator) | No framework: a planner builds a **task DAG**, independent tasks run **in parallel**, workers use tools in a ReAct loop, a critic reviews with bounded revisions; retries, failure isolation, full tracing | Cycle detection, injection-safe AST calculator, 10 tests covering retries and failure isolation |
| 🛡️ [**LLM Gateway**](https://github.com/dhanushvr28-cell/llm-gateway) | **OpenAI-compatible** proxy over OpenAI/Anthropic/vLLM: latency-, cost- and complexity-based routing, fallback, **circuit breakers**, jittered retries, caching, per-key rate limits, cost tracking, Prometheus metrics | **75% → 100%** success against a provider failing 30% of the time (simulated benchmark) |

`asyncio` `FastAPI` `BM25` `RRF` `circuit breakers` `token bucket` `Prometheus` `GitHub Actions` `Docker`

The three connect: the RAG system and the orchestrator can both send their LLM calls through the gateway (`LLM_BASE_URL=http://localhost:8080/v1`).

---

## Featured projects

### 📄 [Document Intelligence RAG](https://github.com/dhanushvr28-cell/document-intelligence-rag)
Ask questions over your own PDFs/DOCX and get answers with page-level citations.
Hybrid retrieval (Chroma dense + BM25, reciprocal rank fusion) → cross-encoder reranking → grounded LLM answers.
**Result:** reranking lifted Hit@1 from 0.60 → **0.87** (MRR 0.88); answers **90% correct, 96.7% faithful** on a 5-paper benchmark.
`FastAPI` `ChromaDB` `sentence-transformers` `BM25` `Docker` `pytest`

### 🤖 [Agentic Workflow Assistant](https://github.com/dhanushvr28-cell/Agentic-Workflow-Assistant)
An operations agent that chains tools — read-only SQL, semantic policy search, exact arithmetic, ticket creation — built directly on the tool-calling API with no framework, so every step is traceable and unit-tested.
**Result:** **22/22 tasks** solved with 100% correct tool selection on a programmatic (no LLM-judge) eval; tool errors are fed back and recovered.
`Python` `LLM tool calling` `SQLite` `FastAPI` `Docker`

### 🎫 [Support Ticket Triage](https://github.com/dhanushvr28-cell/support-ticket-triage)
When should you use a small fine-tuned model vs. an LLM? Trains three classifiers on ~27k tickets and serves a confidence-gated hybrid.
**Result:** DistilBERT + LoRA (1.1% of params trained, CPU) hits **99.1%** accuracy at 14 ms/ticket vs. 89% for zero-shot LLM at 2.3 s; the hybrid reaches **99.3%**.
`PyTorch` `Hugging Face` `LoRA` `scikit-learn` `FastAPI`

### 🛒 [Customer Intelligence & Support Copilot](https://github.com/dhanushvr28-cell/Capstone-project)
End-to-end capstone on a synthetic quick-commerce dataset: data cleaning + SQL analytics, RFM/K-means segmentation, a leakage-free churn model, guarded ticket triage with PII redaction, and a ReAct refund agent with crash-resume checkpoints.
`pandas` `scikit-learn` `SQL` `RAG` `ReAct agents`

<details>
<summary>More</summary>

- [TrendPulse](https://github.com/dhanushvr28-cell/trendpulse-dhanush) — four-stage data pipeline over the live Hacker News API: collection, cleaning, feature engineering, analysis and a dashboard.

</details>

---

## Tech stack

**ML / LLM:** PyTorch · Hugging Face Transformers · PEFT/LoRA · scikit-learn · sentence-transformers · RAG · tool calling / agents · LLM evaluation
**Data:** Python · pandas · NumPy · SQL (SQLite) · ChromaDB · BM25
**Engineering:** FastAPI · asyncio · Docker · pytest · GitHub Actions · REST APIs · Prometheus metrics
**LLM infrastructure:** model routing & fallback · circuit breakers · rate limiting · response caching · cost tracking · tracing

---

## How I work

1. **Baseline first** — a TF-IDF model matched a fine-tuned transformer in my triage project, and I report that.
2. **Evaluate with numbers** — Hit@k, MRR, macro-F1, latency, task success; programmatic checks over LLM judges where possible.
3. **Design for failure** — read-only DB connections, schema-validated tool args, step limits, fallbacks when the LLM is down.
