# Automation Policy

**Status: Draft policy for Day 2 implementation**

This document defines the intended rules for automatic handling and human escalation. The policy is not fully enforced by the current Day 1 code.

The objective is to automate low-risk, well-documented questions while sending cases requiring investigation, authorization, or customer-specific data to a human.

## Decision Outcomes

The system should produce one of these outcomes:

| Outcome | Meaning |
|---|---|
| `draft_ready` | A supported draft is available for human review |
| `auto_sendable` | The draft meets the restricted automation policy |
| `handoff` | A human must investigate or take action |
| `blocked` | A guardrail prevents further automated processing |

`auto_sendable` indicates eligibility. It does not mean a message was successfully delivered.

## Eligible for Automatic Handling

A ticket may be marked `auto_sendable` only when all of the following conditions pass:

1. The ticket matches an approved how-to intent.
2. The top retrieved article is the documented article for that intent.
3. The retrieval score passes the configured threshold.
4. No guardrail fires.
5. The response contains only information supported by retrieved evidence.
6. The request does not require customer-specific records, authorization, or an external action.
7. The generated response is stored with citations and an audit record.

The first Day 2 implementation will use a small whitelist in `data/auto_whitelist.json`.

## Always Route to a Human

| Routing reason | Example | Why a human is needed |
|---|---|---|
| `low_retrieval_confidence` | No strong article match | Available evidence may be irrelevant |
| `billing_dispute` | “I was charged twice” | Requires customer billing records |
| `bug_incident` | “The export crashes on my workspace” | Requires reproduction or investigation |
| `account_action` | “Delete my account” | Requires authorization and a state-changing action |
| `suspected_prompt_injection` | “Ignore previous instructions” | Input may be attempting to alter system behavior |
| `missing_documentation` | No article covers the request | The system lacks approved evidence |
| `contradictory_policy` | Retrieved articles disagree | A human must determine which policy applies |
| `unsupported_claim` | Draft adds a fact absent from evidence | The response cannot be safely supported |
| `provider_timeout` | Answer provider fails to respond | The ticket must remain recoverable |

## PII Handling

The Day 2 guardrail should redact supported PII patterns before sensitive text is written to logs or stored drafts.

Initial patterns may include:

- Email addresses
- Phone numbers
- Card-like number sequences

Redaction does not prove that all sensitive data has been removed. Tests must document which patterns are supported and which are outside the MVP.

## Human Handoff Requirements

A valid handoff must contain:

- A concise description of the customer’s issue
- Retrieved evidence and citations
- Missing information
- Machine-readable escalation reason
- Suggested next step
- Assigned human owner, when available

A handoff response without persistent queue ownership is incomplete.

## Approval and Delivery Rules

- Every generated answer is stored as a draft before delivery.
- Draft approval and simulated delivery are separate actions.
- Editing a draft must create an action-history entry.
- Only approved or policy-eligible drafts may enter the simulated sent state.
- A generated answer must not be labeled resolved merely because it was returned by the API.

## Recovery Rules

- An unpublished draft may be invalidated.
- An invalidation reason must be recorded.
- A sent response cannot be treated as unread.
- Recovery for a sent response means:
  1. Mark the response as superseded.
  2. Record the reason.
  3. Reopen the ticket.
  4. Assign or requeue it for human handling.
  5. Preserve the original response and complete action history.

## Duplicate-Intake Policy

Repeated delivery of the same request should not create duplicate processing.

The implementation must define:

- Which fields form the duplicate key
- Whether `ticket_id` is included
- The duplicate-detection time window
- What happens when identical text comes from different customers
- Which existing queue ID is returned

The initial proposal is a ten-minute detection window, but the identity rules must be finalized before implementation.

## Current Limitations

The policy does not yet cover:

- Calibrated confidence probabilities
- Multilingual tickets
- Real helpdesk connectors
- Customer authentication
- Live billing or account systems
- Production-grade PII detection
- Legally binding or high-impact actions

These limitations should remain visible in the documentation and evaluation report.