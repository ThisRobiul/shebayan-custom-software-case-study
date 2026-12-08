# Architecture presentation

1. Introduce operations teams with document and request approvals and the workflow issue. Approval routing lives in message threads, making it hard to tell who owns a request or why it was rejected.
2. Show the workflow: Choose a request type → Create route from versioned rules → Decide step with reason → Close request and make the decision history available.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. A bounded workflow engine handles sequential and parallel approvals without a general scripting platform. Add configurable rule types only when discovery identifies demand.
5. Demonstrate a failure scenario: Same step decided concurrently.
6. Close with the current status and [roadmap](../docs/roadmap.md).
