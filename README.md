# Hi, I'm Sam 👋

**AI Lead & Data Engineer · Sydney, Australia 🇦🇺 · Open to AI / Data roles**

I build production AI systems — clinical AI platforms, multi-agent workflows, RAG pipelines, and the data engineering underneath them. 8+ years across AI/data engineering and industrial field operations (SLB, Baker Hughes), which means I ship software that survives contact with the real world.

📫 [LinkedIn](https://linkedin.com/in/samkalaliya) · [Medium](https://medium.com/@skalaliya) · skalaliya@gmail.com

---

## 🚀 Flagship projects

| Repo | What it is | Stack |
|---|---|---|
| **[docstream](https://github.com/skalaliya/docstream)** | AI-ready document data pipeline — OCR → medallion lakehouse (Dagster, Delta, dbt) → RAG-ready serving, with PII governance and an agentic security scan in CI | Python · Dagster · Delta · dbt · Qdrant · Docker |
| **[clinical-rag-pipeline](https://github.com/skalaliya/clinical-rag-pipeline)** | Governed RAG over synthetic clinical literature — validate → PII-scrub → chunk → embed → pgvector → cited answers, with an audit trail and retrieval evals in CI | Python · FastAPI · pgvector · Ollama |
| **[jobsense](https://github.com/skalaliya/jobsense)** | Agentic job-search copilot — semantic job-fit ranking (pgvector) + a CrewAI drafter/reviewer crew with an anti-slop quality gate | Python · FastAPI · pgvector · CrewAI |

*These reproduce the architecture and core patterns of my production work (clinical AI at Integrant, document-AI at Algorythmos) on synthetic data — client code stays private.*

```mermaid
flowchart LR
  subgraph Ingest
    A[Documents] --> B[Validate · PII-scrub<br/>structure]
  end
  subgraph "AI-ready data"
    B --> C[Chunk + embed]
    C --> D[(Vector store<br/>pgvector)]
  end
  subgraph Serve
    D --> E[RAG retrieval<br/>+ citations]
    E --> F[FastAPI<br/>per-site tenant]
  end
  G[Audit log · access control · data-quality gates] -.-> B & D & F
```

---

## 🔒 What I'm building at work (private)

| Project | What it is |
|---|---|
| **Wassup — clinical AI platform** (Integrant) | Multi-product clinical AI operating layer. I own the architecture end-to-end — RAG + vector pipelines over governed clinical data, per-site multi-tenant rollouts, compliance-by-design (21 CFR 11 / ALCOA+). Presented to the board. |
| **Document-AI API** (Algorythmos) | Production multi-tenant document-processing API — Files → Parse → Processors → Workflows → Webhooks. |
| **Multi-agent system for a global bank** (consulting) | Fully on-premises agentic email triage under strict banking data-privacy governance, with auditable CI/CD. |

---

## 🛠 More public demos

| Repo | What it shows |
|---|---|
| [crewai-email-automation](https://github.com/skalaliya/crewai-email-automation) | Hybrid ML + multi-agent email triage — TF-IDF/SVM fast gate + CrewAI agents on local LLMs |
| [voice_livekit_agent](https://github.com/skalaliya/voice_livekit_agent) | Real-time voice agents — LiveKit, Deepgram STT, local Ollama LLMs, TTS |
| [snowflake-sql-dashboards](https://github.com/skalaliya/snowflake-sql-dashboards) | CI-deployed Snowflake analytics — SQL pipeline, KPI views, GitHub Actions |
| [RAG](https://github.com/skalaliya/RAG) | Retrieval-augmented generation over PDFs |

---

## 🧰 Stack

**AI/ML** — Python · LangChain / LangGraph · CrewAI · Ollama · OpenAI / Vertex AI · pgvector / Qdrant · MLflow · scikit-learn · PyTorch
**Data** — SQL · Spark / Databricks · Delta Lake · dbt · Dagster · Great Expectations · Snowflake · BigQuery
**Platform** — FastAPI · Docker · Kubernetes · Terraform · GitHub Actions · GCP / AWS / Azure · Grafana / Prometheus

---

*Sydney-based · open to AI / Data Engineer, ML, and agentic-systems roles.*
