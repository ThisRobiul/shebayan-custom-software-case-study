# Problem Statement · Custom Software Development Framework

## Workflow constraint

Approval routing lives in message threads, making it hard to tell who owns a request or why it was rejected.

The key handoff is **requester → reviewer → auditor**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Ambiguous routing, stale assignment, undisclosed rule edits, duplicate approval can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

An auditor can reconstruct every review from submitted request through sign-off using the captured rule version.
