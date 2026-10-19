# Helpdesk Agent

An FDE-style helpdesk workflow that demonstrates **when AI can answer, when a human should take over, and how failures are recovered**. Built as Week 3 of a weekly portfolio project series by [Jashwanth Dasari](https://github.com/dasarijashwanth).

Fictional company: **StyleDesk** (B2B SaaS). The knowledge base has 30 help articles covering billing, account management, bug reports, and how-tos.

## Current status

**Day 2 complete** (2026-10-19). See [[Progress]] for the dated log.

- FastAPI service: `POST /tickets/answer` creates an answer **draft** in an approval queue, `GET /health` for liveness.
- Approval queue (SQLite): every answer stored as a draft with evidence, routing reason, confidence, model/prompt versions, timings, and an append-only action history. Transitions: approve, send, edit, requeue, assign, supersede, invalidate.
- Guardrails: prompt-injection detection (escalates), PII redaction in logs and stored drafts, unsupported-claim checks, contradictory-policy detection.
- Selective automation: only a 5-intent how-to whitelist is auto-sendable, and only when the top article matches the intent's documented article. Billing disputes, bug reports, and account changes always route to humans with an explicit reason.
- Recovery: sent replies can be superseded (marked as superseded, reason recorded, ticket reopened for human handling). Drafts can be invalidated. Full chain visible per ticket.
- Duplicate intake: identical ticket text within 10 minutes returns the existing queue id.

## Key numbers (Day 2)

- Tests: 26/26 passing (helpdesk-agent), 10/10 (AgentEval).
- Golden set: 40/40 tickets route as expected.
- Failure demos: 6/6 passing (missing doc, conflicting policy, timeout, duplicate intake, human takeover, requeue).

## Links

- [[Roadmap]] - what is planned for each day
- [[Progress]] - dated build log
- [[Automation Policy]] - the explicit rules for answer vs escalate
- [[Architecture]] - pipeline, queue, and guardrail design