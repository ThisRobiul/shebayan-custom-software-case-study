# Database Design · Custom Software Development Framework

## Reference relational model


```mermaid
erDiagram
    APPROVAL_REQUEST ||--o{ WORKFLOW_VERSION : relates_to
    APPROVAL_REQUEST ||--o{ APPROVAL_STEP : relates_to
    APPROVAL_REQUEST ||--o{ DECISION_EVENT : relates_to
    APPROVAL_REQUEST {
        uuid id PK
        string tenant_id
        string type_id
        string requester_id
        string status
    }
    WORKFLOW_VERSION {
        uuid id PK
        string approval_request_id
        string rule_set
        int version
        string locked_at
    }
    APPROVAL_STEP {
        uuid id PK
        string approval_request_id
        string assignee_id
        int decision_version
        string state
    }
    DECISION_EVENT {
        uuid id PK
        string approval_request_id
        string step_id
        string actor_id
        string reason
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `approval_request` | `id` | tenant_id, type_id, requester_id, status |
| `workflow_version` | `id` | approval_request_id, rule_set, version, locked_at |
| `approval_step` | `id` | approval_request_id, assignee_id, decision_version, state |
| `decision_event` | `id` | approval_request_id, step_id, actor_id, reason |

**Constraints and indexes:** one current decision per step version; request route snapshot immutable; index assigned reviewer and state. Capture immutable route versions. Enforce creator/approver separation for relevant request types and check assignments on every decision. Use transactional outbox notifications for role handoffs.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
