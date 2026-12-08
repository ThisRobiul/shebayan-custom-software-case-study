# System Architecture · Custom Software Development Framework

## Component boundary


```mermaid
flowchart LR
    A["Request portal"] --> B["Approval workflow engine"]
    B --> C["Request and decision store"]
    B --> D["Notification worker"]
```

| Component | Ownership |
| --- | --- |
| Request portal | Collects role-scoped inputs and presents the result. |
| Approval workflow engine | Authorizes the operation, validates state and coordinates the write. |
| Request and decision store | Owns transactions and canonical records for this case study. |
| Notification worker | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** Relational workflow state machine, versioned forms and pluggable outgoing integrations.

**Write path:** Capture rule version when the request is submitted. Decision writes validate assignment, separation of duties and expected step version. A changed workflow applies to newly started requests unless an authorized migration is recorded.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
