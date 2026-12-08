# CoverGraph AI — Architecture Notes

This document expands on the architecture described in the project README. It summarizes the components and responsibilities represented in the supplied source tree and project documentation.

## 1. Document ingestion

The ingestion path accepts insurance policy PDFs and prepares them for retrieval.

Relevant modules include:

- `backend/api/pdf_pipeline.py`
- `backend/app/utils/pdf_extractor.py`
- `backend/app/utils/pdf_ocr.py`
- `backend/app/utils/pdf_tables.py`
- `backend/app/utils/pdf_enrichment.py`
- `backend/app/utils/chunker.py`

The documented pipeline extracts page-level text, handles OCR fallback, extracts tables, cleans content, enriches it with metadata, and creates retrieval-oriented chunks.

## 2. Indexing and retrieval

The retrieval system combines semantic and lexical retrieval rather than relying on vector similarity alone.

Relevant modules include:

- `backend/app/utils/embeddings.py`
- `backend/app/retrieval/hybrid_search.py`
- `backend/app/retrieval/final.py`
- `backend/app/retrieval/reranker.py`
- `backend/app/retrieval/query_router.py`

The project documentation describes FAISS-based semantic search, BM25-style lexical retrieval, intent-aware scoring, table-aware scoring, reranking, related-row expansion, and context packing.

## 3. Agent orchestration

The multi-agent workflow is implemented around LangGraph.

Primary orchestration module:

- `backend/agents_claude/orchestrator.py`

The documented specialist responsibilities include:

| Agent / node | Responsibility |
|---|---|
| Query normalizer | Cleans and interprets the incoming question; identifies intent and entities |
| Retrieval | Retrieves policy evidence and estimates retrieval confidence |
| Policy analysis | Handles coverage, benefits, definitions, eligibility, and related clauses |
| Claim eligibility | Handles claim-related questions and eligibility conditions |
| Risk analysis | Focuses on exclusions, limitations, waiting periods, and policy risks |
| Comparison | Compares retrieved information across policies |
| Recommendation | Synthesizes specialist outputs into user-oriented guidance |
| Report generator | Formats the final response and supporting information |
| Human review | Requests clarification when the workflow determines that more context is needed |

The intended flow is conditional: detected intent influences which specialist nodes are used. Low-confidence cases may route through a human clarification/review path.

## 4. RAG validation and corrective flow

Relevant modules include:

- `backend/app/rag/advanced_rag.py`
- `backend/app/rag/self_rag.py`
- `backend/app/rag/corrective_rag.py`
- `backend/app/rag/response_validator.py`
- `backend/app/rag/evaluation.py`
- `backend/app/rag/observability.py`

The repository describes a quality-control layer that assesses context relevance, answer faithfulness, completeness, and citation validity. When validation identifies a weak answer, the corrective RAG path can broaden or rewrite retrieval and retry generation within bounded limits.

## 5. API, interface, and deployment

- `backend/api/main.py` — FastAPI application entry point.
- `streamlit_frontend.py` — Streamlit user interface.
- `docker-compose.yml` — Docker Compose service configuration.
- `Dockerfile.api` and `Dockerfile.frontend` — container build definitions.

The README describes API routes for health checks, querying, document upload, and session history. The Streamlit interface supports document upload, questions, and viewing answers and sources.

## 6. Evaluation and observability

The repository includes benchmark and evaluation utilities, including:

- `backend/app/rag/benchmark_runner.py`
- `backend/app/rag/evaluation.py`
- `backend/app/rag/observability.py`

The original project documentation reports retrieval metrics such as Recall@5, MRR, and nDCG@5, alongside RAG quality measures and latency. Those numbers should be treated as repository-reported experimental results unless the benchmark is rerun in the target environment.

## 7. Suggested technical discussion points

When presenting or studying this codebase, be prepared to explain:

1. Why insurance policy tables need structure-aware extraction and chunking.
2. The difference between semantic retrieval and lexical retrieval, and why hybrid retrieval can help.
3. How intent-based routing selects specialist reasoning paths.
4. Why low-confidence retrieval should trigger clarification rather than unsupported generation.
5. How answer validation and corrective retrieval can reduce unsupported responses.
6. What evaluation metrics measure retrieval quality versus answer quality.
7. How traces help inspect node execution, state transitions, latency, and failures.

These are study prompts based on the documented architecture, not claims about personal implementation work.
