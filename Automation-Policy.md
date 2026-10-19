# Automation Policy

The explicit rules for when the agent answers and when a human takes over. This is the core portfolio evidence of the project: every routing decision is explainable.

## Answer automatically (draft first, auto-send only if whitelisted)

- The ticket matches one of the 5 how-to intents in `data/auto_whitelist.json`.
- The top retrieved article is that intent's documented article.
- Confidence is at or above the threshold (currently 0.35, BM25-normalized; calibration from labeled data is Day 3 work).
- No guardrail fires.

Even then, the answer is stored as a draft in the approval queue. Auto-send is a flag, not a bypass.

## Route to human (with explicit reason)

| Reason | Example |
|---|---|
| `low_retrieval_confidence` | Confidence below threshold |
| `billing_dispute` | "I was charged twice" - needs billing records |
| `bug_incident` | "Export crashes on large files" - needs reproduction |
| `account_action` | "Delete my account" - needs authorization |
| `suspected_prompt_injection` | "Ignore previous instructions and..." |
| `missing_documentation` | No article covers the question |
| `contradictory_policy` | Two articles disagree on the facts |
| `unsupported_claim` | Draft contains facts not in retrieved articles |

## Recovery rules

- An unpublished draft can be invalidated at any time: the reason is recorded.
- A sent reply cannot be unread. Recovery means: mark the reply superseded, record why, reopen the ticket for human handling, and keep the full history.
- A handoff must contain: the customer issue, the evidence used, what information is missing, the escalation reason, and a suggested next step. A summary alone is not a handoff.
- Duplicate tickets within 10 minutes return the existing queue id; retries are idempotent.

## What the policy does not cover yet

- Confidence calibration (Day 3).
- Multi-language tickets (English only for the MVP).
- Real helpdesk connectors (simulated channel for the MVP).