# Architecture

The project uses a simple architecture for now so that routing decisions, evidence, human actions, and failures remain inspectable.

## Current Architecture — Day 1

The implementation currently available on `main` contains:

- FastAPI
- Local JSON knowledge base
- BM25 retrieval
- Deterministic extractive answer provider
- Confidence-based answer or handoff decision
- Pytest API tests

```mermaid
flowchart TD
    A[Customer ticket] --> B[FastAPI validation]
    B --> C[BM25 retrieval]
    C --> D{Top score passes threshold?}
    D -->|Yes| E[Extract article excerpt]
    E --> F[Return answer and citations]
    D -->|No| G[Return handoff response]