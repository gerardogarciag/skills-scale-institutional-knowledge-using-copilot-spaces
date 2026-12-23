# OctoAcme Project Management Docs

OctoAcme manages projects through a clear lifecycle: initiation validates the problem, outcomes, stakeholders, and go/no-go decision; planning turns approved work into a prioritized backlog, estimates, milestones, dependencies, and a Definition of Done; and execution delivers small, testable increments through GitHub Projects or a similar workflow. The lifecycle continues through staged release and deployment, followed by retrospectives that convert lessons and incidents into owned, tracked improvements. A single project one-pager, roadmap, risk register, backlog, and release plan keep decisions and status discoverable throughout this process.

Delivery is a collaborative responsibility shared by named personas. The Project Manager owns delivery coordination, schedules, risks, dependencies, resource constraints, and cross-team communications. The Product Manager owns the problem statement, success metrics, roadmap and backlog priority, and product trade-offs. Developers implement and test features, participate in reviews and estimation, and surface technical risks, while QA/Testing validates acceptance criteria and quality. Stakeholders, sponsors, and dependent teams provide input and approvals at the appropriate decision gates.

Communication is structured but lightweight, with a weekly PM-PdM alignment, twice-weekly delivery-team standups or an agreed cadence, monthly stakeholder updates, sprint or milestone demos, and ad-hoc escalations when needed. Teams maintain a risk register and a single source of truth for status, using weekly progress templates that identify completed work, upcoming work, risks and blockers, and decisions or asks. Blockers move from team triage to PM and Product Lead coordination, then sponsor escalation for business-impacting issues; security incidents follow the security runbook and involve the Security on-call.

Quality assurance is built into planning and delivery rather than deferred to release. Backlog items must have clear acceptance criteria, developers use small pull requests and require automated tests, linting, security scanning, and at least one review before merging, and teams maintain unit, integration, and critical end-to-end smoke tests. Regular demos, burndowns or velocity tracking, dashboards, pre-release verification, rollback planning, and post-deployment checks reduce operational risk. Retrospectives after sprints, releases, and incidents identify the strongest improvements, assign owners and deadlines, track actions in the backlog, and measure their impact.

## Process guides

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risk Management and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
