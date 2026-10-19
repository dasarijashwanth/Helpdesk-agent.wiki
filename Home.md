# Helpdesk Agent

An FDE-style customer-support workflow that demonstrates:

- When an automated system can answer a support ticket
- When a human support representative should take over
- What evidence supports each response
- How incorrect or unsafe actions are recovered

This project uses **StyleDesk**, a fictional B2B SaaS company. Its current knowledge base contains 30 help articles covering billing, account management, product issues, and how-to questions.

## Current Status

**Day 1 is complete. Day 2 is in progress.**

### Implemented on `main`

- FastAPI service with:
  - `GET /health`
  - `POST /tickets/answer`
- BM25 retrieval over 30 StyleDesk help articles
- Deterministic extractive mock answer provider
- Article citations in generated responses
- BM25-based confidence calculation
- Low-confidence handoff response
- 10 Day 1 API tests

### Day 2 Work in Progress

Day 2 will add:

- Persistent SQLite approval queue
- Business-policy routing
- Guardrails and PII redaction
- Structured human handoffs
- Draft approval and editing
- Recovery and requeue workflows
- Duplicate-intake protection
- Expanded automated tests and evaluation cases

The Day 2 features above should not be treated as implemented until their code is merged and their tests have passed.

## Project Links

- [[Roadmap]] — planned development stages
- [[Progress]] — verified work and current status
- [[Automation Policy]] — proposed answer and escalation rules
- [[Architecture]] — current and planned system design