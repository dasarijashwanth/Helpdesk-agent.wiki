# Progress Log

Dated record of what was built, with the numbers that prove it.

## 2026-10-19 - Day 1

- Scaffolded FastAPI service with `POST /tickets/answer` and `GET /health`.
- BM25 retrieval (rank_bm25) over `data/tickets.json`: 30 fictional StyleDesk articles.
- Deterministic extractive mock provider; confidence = BM25 score normalized, threshold 0.35, below becomes `action: "handoff"`.
- 10 tests passing. Pushed to GitHub (commit 07665f19).

## 2026-10-19 - Day 2

- Added `app/queue.py`: SQLite approval queue. Every answer becomes a draft with evidence, routing reason, confidence, model/prompt versions, timings. State machine: pending, approved, sent, edited, requeued, superseded, invalidated. Append-only history per ticket.
- Added `app/guardrails.py`: prompt-injection detection, PII redaction (emails, phones, card-like numbers), unsupported-claim check, contradictory-policy detection (refund window vs downgrade timing).
- Added `data/auto_whitelist.json`: 5 how-to intents eligible for auto-send, only when the top retrieved article matches the intent's documented article.
- Added 9 queue endpoints: answer, list, approve, edit, requeue, assign, send, supersede, handoff summary.
- Results: 30/30 helpdesk tests pass.
- Judgment call: kept `POST /tickets/answer` response shape backward compatible (added queue_id, auto_sendable, routing_reason, needs_review).
- Known honest gap: confidence is still BM25-normalized, not calibrated. Threshold calibration from labeled data is Day 3 work.

## 2026-10-20 - Day 1 fix PR merged, Day 2 pushed

- Contributor PR #1 (neehanthreddym) reviewed, verified locally (14/14 tests), and merged: whitespace-only ticket fields rejected with 422, padded input trimmed, venv/test commands fixed, pytest cache untracked, banner added.
- The PR's whitespace validation was folded into the Day 2 code so the push did not overwrite it. Local suite now 30/30 (26 Day 2 tests + 4 validation tests).
- Day 2 pushed to GitHub main via the web UI (GitHub App write access was returning 403; API reads unaffected). Commits 8e928e4, 8b3c264, 79b7e56, 34a334d, 13647df.