# Testing · Custom Software Development Framework

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | An auditor can reconstruct every review from submitted request through sign-off using the captured rule version. |
| Integration | Same step decided concurrently | Denied. No protected state changes. |
| API | one current decision per step version; request route snapshot immutable; index assigned reviewer and state | Requester attempts self-approval |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Choose a request type → Create route from versioned rules → Decide step with reason → Close request and make the decision history available | One decision and one 409 on stale step |
| Concurrency | Reject self-approval | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Submit against discontinued rule.
- Reject self-approval.
- Race two reviewers for same decision.
- Reassign with audit trail.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
