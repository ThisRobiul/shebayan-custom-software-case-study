# Workflows · Custom Software Development Framework

## Primary flow

1. Choose a request type.
2. Create route from versioned rules.
3. Decide step with reason.
4. Close request and make the decision history available.

### Business process

```mermaid
flowchart TD
    S0["Choose a request type"] --> S1
    S1["Create route from versioned rules"] --> S2
    S2["Decide step with reason"] --> S3
    S3["Close request and make the decision history available"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Reviewer
    participant A as Approval workflow engine
    participant S as Request and decision store
    U->>A: POST /v1/decisions
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return APPROVED
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted
    Submitted --> InReview
    InReview --> Approved
    InReview --> ChangesRequested
    InReview --> Rejected
```

Capture reviewer, decision version, reason and rule snapshot on every authorized decision.
