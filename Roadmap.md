# Roadmap

The objective is to build an inspectable helpdesk workflow that can retrieve company knowledge, draft evidence-based responses, escalate sensitive cases, support human review, and recover from mistakes.

## Day 1 — Retrieval Baseline

**Status: Complete**

- Create FastAPI endpoints for health checks and ticket answering.
- Build a 30-article fictional StyleDesk knowledge base.
- Implement BM25 retrieval.
- Build a deterministic extractive answer provider.
- Return citations with successful answers.
- Route low-scoring searches to handoff.
- Add baseline API tests.

## Day 2 — Governed Support Workflow

**Status: In progress**

### Queue and Audit History

- Add a persistent SQLite approval queue.
- Store the ticket, draft, retrieved evidence, routing decision, confidence, timestamps, and assignee.
- Record an append-only history of ticket actions.

### Business Routing

- Distinguish routine how-to questions from:
  - Billing disputes
  - Product incidents
  - Account-changing requests
  - Missing-documentation cases
- Route cases requiring customer records, authorization, or investigation to humans.
- Return an explicit routing reason for every escalation.

### Guardrails

- Detect suspected prompt injection.
- Redact supported forms of PII from stored logs and drafts.
- Detect unsupported factual claims in drafted answers.
- Detect conflicting retrieved policies.
- Prevent automatic handling when a guardrail fires.

### Human Review

- Support draft approval, editing, assignment, and simulated sending.
- Generate a structured human-handoff summary.
- Keep answer generation separate from delivery.

### Recovery

- Invalidate unpublished drafts.
- Mark previously sent simulated replies as superseded.
- Reopen and requeue affected tickets.
- Preserve the original action history.
- Prevent duplicate processing of repeated ticket intake.

### Validation

- Add tests for queue behavior and valid status transitions.
- Add routing and guardrail test cases.
- Create reviewed evaluation tickets.
- Demonstrate missing documentation, conflicting policies, timeouts, duplicates, human takeover, and requeueing.

## Day 3 — Retrieval and Routing Evaluation

**Status: Planned**

- Expand the reviewed evaluation dataset.
- Split development and held-out evaluation cases.
- Measure retrieval recall at different values of `k`.
- Evaluate routing precision and automation coverage.
- Calibrate the routing threshold using labeled development data.
- Report results on the held-out cases.

## Day 4 — Answer Generation and Operational Evaluation

**Status: Planned**

- Add a provider interface for mock and local language-model providers.
- Generate answers constrained by retrieved evidence.
- Measure answer correctness and unsupported claims.
- Measure latency and token usage.
- Create a quality-versus-coverage comparison.
- Compare manual handling time with draft-review time.

## Day 5 — Product Demonstration and Documentation

**Status: Planned**

- Add a minimal interface for ticket submission and human review.
- Complete end-to-end workflow demonstrations.
- Document setup, architecture, policy, limitations, and evaluation results.
- Add a clear demo story using verified measurements.
- Prepare the project for portfolio presentation.