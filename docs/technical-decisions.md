# Technical Decisions · Custom Software Development Framework

## Decision record

**Workflow:** Version the approval route.

Capture rule version when the request is submitted. Decision writes validate assignment, separation of duties and expected step version. A changed workflow applies to newly started requests unless an authorized migration is recorded.

**Trade-off:** A bounded workflow engine handles sequential and parallel approvals without a general scripting platform. Add configurable rule types only when discovery identifies demand.

**Technology:** Relational workflow state machine, versioned forms and pluggable outgoing integrations.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot approved requests retain the exact route under which they were filed, or when measured throughput or regulatory requirements justify a different model.
