# CoverGraph AI — Agentic Insurance Intelligence Platform

CoverGraph AI is an insurance-document intelligence application for asking natural-language questions about insurance policy PDFs. It combines document extraction, table-aware chunking, hybrid retrieval, LangGraph-based agent orchestration, answer validation, and a FastAPI + Streamlit interface.

The system is designed around a practical challenge in insurance: important policy information is often distributed across narrative clauses and complex tables. CoverGraph AI aims to preserve that structure during ingestion and retrieve supporting evidence for policy-related answers.

## What it supports

- Uploading and querying insurance policy PDF documents.
- Extracting document text and tables, with OCR support for scanned content.
- Enriching extracted content with page and document metadata.
- Creating table-aware chunks for retrieval.
- Searching with semantic and lexical signals (FAISS and BM25-style retrieval).
- Routing questions to specialist agents for policy, claims, risk, comparison, and recommendation tasks.
- Producing answers with source references and confidence information.
- Requesting clarification through a human-in-the-loop path when confidence is low.
- Validating generated responses and retrying retrieval/generation through a corrective RAG path.
- Exposing functionality through a FastAPI backend and Streamlit frontend.

## High-level architecture

```mermaid
flowchart TD
    A[Insurance PDF upload / policy corpus] --> B[PDF extraction and OCR]
    B --> C[Text and table extraction]
    C --> D[Metadata enrichment]
    D --> E[Table-aware chunking]
    E --> F[Embeddings and FAISS index]
    E --> G[Lexical index / BM25]
    F --> H[Hybrid retrieval]
    G --> H
    H --> I[LangGraph orchestration]
    I --> J{Intent and confidence routing}
    J --> K[Policy analysis agent]
    J --> L[Claim eligibility agent]
    J --> M[Risk analysis agent]
    J --> N[Policy comparison agent]
    J --> O[Human review / clarification]
    K --> P[Recommendation and answer synthesis]
    L --> P
    M --> P
    N --> P
    O --> I
    P --> Q[Validation and corrective RAG]
    Q --> R[Report / cited response]
    R --> S[FastAPI]
    S --> T[Streamlit UI]
```

For a more detailed explanation, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Main workflow

1. **Ingest:** A user uploads one or more policy PDFs, or queries an existing indexed policy corpus.
2. **Extract:** The ingestion pipeline extracts page-level text and tables, with OCR fallback for scanned pages.
3. **Enrich and chunk:** Extracted content is cleaned and enriched with metadata. Chunking aims to preserve table and section context.
4. **Index:** Chunks are embedded and indexed for semantic retrieval; lexical retrieval is also used.
5. **Retrieve:** The retrieval layer combines semantic and lexical signals, then applies additional ranking/context-selection logic.
6. **Route and reason:** A LangGraph workflow routes the query to specialist reasoning nodes based on detected intent.
7. **Review and validate:** Low-confidence cases can request clarification. The RAG layer checks answer grounding and citations and may run bounded corrective retrieval.
8. **Respond:** The application returns a structured response through the API and frontend.

## Technology stack

| Area | Technologies / components |
|---|---|
| Language | Python |
| Agent orchestration | LangGraph, LangChain |
| API | FastAPI |
| Frontend | Streamlit |
| Retrieval | FAISS, BM25-style lexical retrieval, reranking |
| Embeddings | Sentence Transformers |
| Document processing | PyMuPDF, pdfplumber, OCR utilities |
| RAG quality and observability | Self-RAG, Corrective RAG, response validation, LangSmith integration, evaluation utilities |
| Session / deployment components | Redis, Docker, Docker Compose |

The repository contains separate dependency files for the API and frontend: `requirements.api.txt` and `requirements.frontend.txt`.

## Repository map

```text
.
├── backend/
│   ├── agents_claude/       # Specialist agents and LangGraph orchestration
│   ├── api/                 # FastAPI endpoints and PDF ingestion pipeline
│   └── app/
│       ├── rag/             # Advanced RAG, validation, evaluation, observability
│       ├── retrieval/       # Hybrid retrieval, routing, reranking
│       └── utils/           # PDF extraction, OCR, enrichment, chunking, embeddings
├── Demo_video/
│   └── assets/              # Project walkthrough and LangSmith tracing videos
├── docs/
│   └── ARCHITECTURE.md      # Expanded architecture and workflow notes
├── streamlit_frontend.py    # Streamlit user interface
├── docker-compose.yml       # Multi-service deployment configuration
├── Dockerfile.api
├── Dockerfile.frontend
├── requirements.api.txt
└── requirements.frontend.txt
```

## Experimental benchmark included in the repository

The repository includes a local benchmark runner:

```bash
python -m backend.app.rag.benchmark_runner
```

The existing README records an experimental evaluation over 58 questions and 45 chunk files. The reported results are reproduced below as repository-provided results; they have not been independently rerun as part of this documentation update.

| Strategy | Recall@5 | MRR | nDCG@5 | Faithfulness | Avg. latency (ms) | Hallucination rate |
|---|---:|---:|---:|---:|---:|---:|
| Naive | 0.862 | 0.735 | 0.764 | 0.655 | 58.8 | 0.345 |
| Hybrid | **0.879** | **0.755** | **0.778** | 0.690 | **57.5** | 0.310 |
| Table-aware | 0.862 | 0.739 | 0.762 | 0.672 | 63.0 | 0.328 |
| Full agentic | 0.845 | 0.753 | 0.766 | **0.707** | 71.5 | **0.293** |

These figures are experimental and depend on the repository's benchmark dataset, configuration, and evaluation implementation. See the benchmark output files under `backend/data/` if present after running the benchmark.

## Configuration and running the application

The repository includes Docker Compose configuration and separate API/frontend requirements files. Runtime configuration may require provider credentials and service settings. Review the source configuration and deployment files before launching the application; do not commit API keys, passwords, or private environment files.

Typical container launch command documented by the project:

```bash
docker compose up --build
```

The README in the original project documents the frontend at `http://localhost:8501` and API documentation at `http://localhost:8000/docs` when the corresponding services start successfully.

This repository has not been freshly executed or deployment-verified as part of the documentation update. Treat the commands and endpoints as project-provided setup guidance.


## Notes

- This project is intended for technical demonstration and exploration. It should not be treated as a source of authoritative insurance, legal, or financial advice.
- Keep secrets and personal policy documents out of public commits.
