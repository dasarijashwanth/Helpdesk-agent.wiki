# Progress Log

This page records completed work separately from planned work. A feature is marked complete only when its implementation is available in the repository and its validation has been run.

## 2026-10-19 — Day 1 Complete

### Implemented

- Created a FastAPI service with:
  - `GET /health`
  - `POST /tickets/answer`
- Added BM25 retrieval using `rank_bm25`.
- Added 30 fictional StyleDesk help articles in `data/tickets.json`.
- Added a deterministic extractive mock answer provider.
- Added article citations to successful responses.
- Added a normalized BM25 score as an initial routing signal.
- Added a `0.35` threshold for low-confidence handoff.
- Added input-validation and API behavior tests.

### Verification

- Day 1 test suite contains 10 tests.
- Day 1 implementation is available on `main`.
- Day 1 commit: `07665f19`.

### Known Limitations

- The answer provider is extractive and does not use a language model.
- The confidence value is a transformed BM25 score, not a calibrated probability of correctness.
- Handoff is currently an API response flag; it does not create or assign a persistent human-support ticket.
- The API returns an answer but does not deliver it through email or another helpdesk channel.
- “Answered” does not mean the customer’s issue was resolved.

## 2026-10-19 — Day 2 In Progress

The following features are planned but are not yet implemented on `main`:

- SQLite approval queue
- Ticket status and action history
- Business-policy routing
- Prompt-injection detection
- PII redaction
- Unsupported-claim validation
- Conflicting-policy detection
- Automation whitelist
- Structured human handoff
- Approval, editing, assignment, and simulated sending
- Draft invalidation, superseding, and requeueing
- Duplicate-intake prevention
- Expanded evaluation dataset
- Automated failure demonstrations

## Day 2 Validation Status

| Validation item | Current status |
|---|---|
| Day 2 application tests | Not yet implemented or run |
| AgentEval integration | Not yet implemented or verified |
| Expanded routing dataset | Not yet created |
| Failure-mode demonstrations | Not yet implemented or run |
| Confidence calibration | Planned for a later stage |

Results will be added only after the corresponding code is available and the evaluation has been executed.