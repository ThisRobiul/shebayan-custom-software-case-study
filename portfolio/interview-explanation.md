# Interview walkthrough

Open with the user handoff: requester → reviewer → auditor. Explain the consequence of failure using this scenario: Approval routing lives in message threads, making it hard to tell who owns a request or why it was rejected.

Describe how the service and datastore protect the primary write. Capture rule version when the request is submitted. Decision writes validate assignment, separation of duties and expected step version. A changed workflow applies to newly started requests unless an authorized migration is recorded.

Explain the trade-off. A bounded workflow engine handles sequential and parallel approvals without a general scripting platform. Add configurable rule types only when discovery identifies demand.

Close with the acceptance criteria and the evidence boundary. An auditor can reconstruct every review from submitted request through sign-off using the captured rule version. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
