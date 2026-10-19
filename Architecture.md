# Architecture

Simple, boring, inspectable. FastAPI, SQLite, local Markdown-style KB, BM25 retrieval, mock LLM provider.

## Ticket pipeline (8 steps)

1. **Intake** - ticket text received, duplicate check (identical text within 10 minutes returns the existing queue id).
2. **Policy check** - ticket classified: how-to, billing, bug, account action, injection attempt.
3. **Retrieval** - BM25 over 30 StyleDesk articles, top 5 with scores.
4. **Guardrails** - prompt-injection scan, PII redaction, evidence-overlap gate, contradiction detection.
5. **Drafting** - extractive mock provider builds an answer from retrieved articles with citations.
6. **Validation** - unsupported-claim check: every specific number, date, or name in the draft must appear in the retrieved articles.
7. **Routing** - answer, whitelist auto-sendable, or escalate with an explicit reason.
8. **Queue** - everything persisted as a draft with full metadata and history.

## Approval queue (SQLite)

Each queue item stores: ticket text, retrieved article ids and versions, draft answer, routing reason, confidence, model and prompt versions, retrieval and generation timings, status, assignee, and an append-only action history.

Endpoints:

- `POST /tickets/answer` - run the pipeline, store a draft, return queue id.
- `GET /queue` - list items, filter by status.
- `POST /queue/{id}/approve` , `/edit`, `/send`, `/requeue`, `/assign`, `/supersede`, `/invalidate`.
- `GET /queue/{id}/handoff` - structured handoff summary.

## What is deliberately not here

No vector database yet (BM25 is enough for 30 articles and keeps the demo reproducible). No fine-tuning. No multi-agent orchestration. No Kubernetes. The complexity budget goes into the eval and recovery story, not infrastructure.