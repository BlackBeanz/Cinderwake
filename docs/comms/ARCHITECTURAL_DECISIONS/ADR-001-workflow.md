# ADR-001: Asynchronous engineering workflow
## Status
Proposed for director confirmation
## Context
Four roles share Unity assets and runtime contracts.
## Decision
Use feature branches, reviewed PRs to main, individual logs, central lock registry and ADRs. Bootstrap commits are the initial exception. Lock claims use expedited PR or lead clearance.
## Consequences
Positive: traceability and fewer conflicts. Negative: coordination overhead. Compliance: no feature merges without review and applicable tests.
