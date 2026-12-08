# Custom Software Development Framework

**Concept / Architecture Study** · Shebayan technology

Approval routing lives in message threads, making it hard to tell who owns a request or why it was rejected. **Version the approval route.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![Custom Software Development Framework cover showing request inbox and approval history.](assets/cover.png)

## Product and scope

For operations teams with document and request approvals. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

আবেদন, অনুমোদনের ধাপ ও সিদ্ধান্তের ইতিহাস রাখার একটি কাস্টম সফটওয়্যার উদাহরণ।



## Engineering decisions

- **Architecture:** Request portal → Approval workflow engine → Request and decision store. Relational workflow state machine, versioned forms and pluggable outgoing integrations.
- **Consistency:** Capture immutable route versions. Enforce creator/approver separation for relevant request types and check assignments on every decision. Use transactional outbox notifications for role handoffs.
- **Trade-off:** A bounded workflow engine handles sequential and parallel approvals without a general scripting platform. Add configurable rule types only when discovery identifies demand.

![Reference architecture for Custom Software Development Framework](assets/diagrams/architecture.png)

## Follow the workflow

1. Choose a request type.
2. Create route from versioned rules.
3. Decide step with reason.
4. Close request and make the decision history available.

Intended outcome: An auditor can reconstruct every review from submitted request through sign-off using the captured rule version.

## Features and operating roles

- Request intake and forms
- Workflow configuration
- Approval audit
- Integration adapters
- Reporting

Requester submits and sees their own request. Named reviewer decides assigned steps. Process owner versions rules. Auditor reviews append-only decisions.

## Data, API and security

The core model covers `approval_request` and related records. The reference write route is `POST /v1/decisions` with a scoped reviewer. Capture rule version when the request is submitted. Decision writes validate assignment, separation of duties and expected step version. A changed workflow applies to newly started requests unless an authorized migration is recorded.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
