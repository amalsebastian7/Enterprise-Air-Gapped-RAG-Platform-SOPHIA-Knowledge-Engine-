# Enterprise Air-Gapped RAG Platform (SOPHIA Knowledge Engine)

> **Repository Notice:** Source code, private container images (`ghcr.io`), and internal deployment configurations for this project live in a private repository (`RAG-Chatbot`) and cannot be publicly shared. This public repository documents the production-oriented architecture, engineering trade-offs, and version history.

---

## Engineering Overview

Designed for high-compliance, zero-egress enterprise and regulated documentation environments, this platform enables technical staff and analysts to query thousands of pages of Standard Operating Procedures (SOPs) and technical manuals completely offline — with verifiable inline citations and deterministic anti-hallucination guardrails.

### Key Architectural Guarantees
- **100% Air-Gapped Execution**: Zero outbound cloud LLM or vector API calls; embeddings, vector retrieval, cross-encoder re-ranking, and LLM inference all run locally.
- **Resource-Disciplined Polyglot Design**: Filesystem watching and SHA-256 delta ingestion run in a native **Go** daemon (~15 MB RAM), preserving host memory for local LLM weights.
- **Dual-Stage Retrieval & Deterministic Refusal**: Out-of-scope queries below the confidence threshold return an explicit refusal instead of hallucinated answers or fabricated citations.
- **Enterprise Security & QA Posture**: Role-based access control (RBAC), automated Trivy vulnerability/secret scanning, and multi-tier CI/CD test gates (`99%` coverage).

---

## System Architecture

### Top-Layer Overview
![Top-Layer System Architecture](./assets/top-layer-diagram.png)

### End-to-End Pipeline & Guardrail Flow
![Detailed Air-Gapped RAG Architecture](./assets/extensive-diagram.png)

<details>
<summary>Text Topology Reference</summary>

```text
Streamlit Analyst Portal (:8501)
   │  SSE Token Streaming + Inline Citations (Doc, Section, Page) + RBAC
   ▼
Python FastAPI AI Gateway (:8000)
   ├── System 1: Reflex Intent Router (<5ms non-retrieval queries)
   └── System 2: Grounded Retrieval Pipeline
         ├── Dense Retrieval (k=12, nomic-embed-text) ──► Qdrant HNSW (:6333) / ChromaDB Fallback
         ├── Neural Cross-Encoder Re-Ranking (ms-marco-MiniLM-L-6-v2, Top-3)
         ├── Cosine Threshold Gating (dist <= 0.55)
         └── Local LLM Inference (qwen2.5:7b) ──► Ollama (:11434)
   ▲
   │  SHA-256 Delta Ingestion (/api/documents/ingest)
Go Ingestion & Scheduling Orchestrator (:8080)
```

</details>

---

## Version History & What Changed

### v2.0.0 — Prototype One (Go Orchestrator Migration, Dual Vector Engine & Cross-Encoder Gating)
**Major architectural evolution from `v1.0.0` driven by memory footprint, retrieval precision, and deployment portability:**

- **Ingestion Service Migration (ADR-001: Java Spring Boot → Go 1.22+)**:
  - Replaced the Java 21 / Spring Boot ingestion service with a zero-dependency Go standard-library daemon while keeping full REST API contract parity (`/api/scan/*`).
  - Reduced idle orchestrator memory from **~480 MB → ~15 MB** (**96.8% reduction**), startup latency from **5.2s → <20ms**, and container image size from **~350 MB → ~18 MB** static Alpine (**94.8% reduction**), freeing host RAM for local LLM context windows.
- **Cryptographic SHA-256 Delta Deduplication**:
  - Added hash-based delta tracking so unchanged manuals across monitored directories are never redundantly chunked or re-vectorized.
- **Dual Vector Store Architecture (Qdrant + ChromaDB Fallback)**:
  - Introduced Rust-native **Qdrant** (HNSW, cosine space) as the primary vector database while retaining persistent **ChromaDB** fallback for seamless offline continuity.
- **Dual-Stage Retrieval & 3-Tier Anti-Hallucination Guardrails**:
  - Added **System 1 Reflex Intent Router** (`<5ms`) for meta/greeting queries and **System 2** two-stage retrieval: dense candidate fetch (`k=12`) → neural cross-encoder re-ranking (`ms-marco-MiniLM-L-6-v2`, top-`3`) → cosine threshold gating (`dist <= 0.55`).
- **Pre-Indexed Portable Distribution & Streaming Upgrades**:
  - Upgraded local inference to **Ollama (`qwen2.5:7b` + `nomic-embed-text`)** with real-time **SSE token streaming** and pre-indexed **7,294 chunks** across 4,893 pages of enterprise technical manuals.
- **Security & CI/CD Hardening**:
  - Added Aqua **Trivy** CVE/secret scanning, private multi-arch GHCR container builds (`linux/amd64`, `linux/arm64`), and multi-tier test gates (`85` passing tests, `99%` coverage).

---

### v1.0.0 — Initial Air-Gapped Polyglot Microservices Release
**Foundational local RAG architecture:**

- **Decoupled Microservices**: Separated **Java 21 / Spring Boot** file ingestion and DTO/service orchestration from the **Python 3.10+ / FastAPI + LangChain** retrieval and inference service over REST.
- **Local Vector & LLM Core**: Built local PDF indexing and querying using **ChromaDB**, **Ollama** (`Llama 3.1`, `nomic-embed-text`), and a **Streamlit** frontend.
- **Core Features**: Implemented real-time token streaming, sub-10ms in-memory TTL query caching, cosine similarity filtering, RBAC access controls, and hyperlinked source citations.
- **Automated Testing & CI/CD**: Built GitHub Actions QA pipelines enforcing JUnit 5, Mockito, JaCoCo, PyTest (`pytest-cov`), Maven Surefire, and Selenium WebDriver (Page Object Model) UAT tests.

---

## Technology Stack
- **Orchestration & Backend**: Go 1.22+, Python 3.10+ (FastAPI), Java 21 / Spring Boot (`v1.0.0`), Streamlit
- **AI & Vector Retrieval**: Ollama (`qwen2.5:7b`, `nomic-embed-text`), Qdrant, ChromaDB, Cross-Encoder Re-Ranking
- **Containers, Security & QA**: Docker Compose / Rootless Podman, GitHub Actions, Trivy, PyTest, JUnit 5, Selenium
