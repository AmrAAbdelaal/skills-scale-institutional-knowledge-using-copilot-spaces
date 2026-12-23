# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities so that changes are delivered safely and stakeholders are prepared. The release manager follows the team's agreed release policy and does not replace the authority assigned to approve a release.

### Responsibilities
- Maintain the release checklist, schedule, and go/no-go record
- Coordinate release notes, deployment windows, smoke tests, and rollback plans
- Confirm that acceptance criteria, CI, security checks, and QA evidence are ready
- Track release blockers and escalate unresolved risks to the accountable decision-maker
- Coordinate post-deployment verification and release announcements

### Goals
- Deliver predictable releases with clear readiness evidence
- Reduce deployment risk and improve stakeholder preparedness

### Typical Communication
- Release plans, readiness checklists, and go/no-go updates
- Deployment coordination with delivery and operations teams
- Release announcements and post-deployment status

### Interactions with Existing Roles
- Partners with Project Managers on milestones, dependencies, and escalations
- Confirms feature acceptance and launch timing with Product Managers
- Coordinates deployment readiness and rollback details with Developers and Technical Leads
- Aligns smoke tests and release validation with QA/Testing
- Checks required security evidence with the Security Lead and operational readiness with the Support Lead
- Shares release status and announcements with Stakeholders

---

## Security Leads

### Role Summary
Security Leads help teams identify and manage security risks throughout planning, implementation, testing, and release. They advise on security requirements and response paths in accordance with organizational policy.

### Responsibilities
- Identify security requirements and risks for project scope and architecture
- Advise on threat modeling, secure design, and appropriate security testing
- Review scan findings and coordinate remediation or risk escalation
- Ensure security risks and mitigations are recorded and communicated
- Help route security incidents through the established incident response process

### Goals
- Identify security issues early and support timely, accountable mitigation
- Protect users and systems without obscuring project trade-offs or ownership

### Typical Communication
- Threat models, security review findings, and remediation tracking
- Security risk updates in project risk registers
- Incident coordination through the security incident process

### Interactions with Existing Roles
- Works with Developers and Technical Leads on secure design, implementation, and remediation
- Coordinates security test coverage and validation with QA/Testing
- Shares security risks, owners, and escalation needs with Project Managers
- Advises Product Managers on user impact and security-related trade-offs
- Confirms required security checks with Release Managers before deployment
- Escalates incidents through the security incident runbook and notifies the appropriate Stakeholders

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent user needs in the product experience and help ensure that delivered workflows are understandable, accessible, and consistent.

### Responsibilities
- Research user needs and translate findings into flows, prototypes, or design guidance
- Define experience and accessibility criteria for project work
- Review implemented work against approved designs and usability expectations
- Share usability risks and design dependencies during planning

### Goals
- Deliver usable, accessible experiences that support the intended outcomes
- Reduce avoidable rework by validating experience decisions early

### Typical Communication
- Research findings, prototypes, design specifications, and usability reviews
- Design critiques and collaboration during planning and implementation

### Interactions with Existing Roles
- Aligns user problems, outcomes, and priorities with Product Managers
- Collaborates with Developers and Technical Leads on feasibility and implementation trade-offs
- Works with QA/Testing to make usability and accessibility expectations testable
- Coordinates design dependencies and review timing with Project Managers
- Shares user-facing decisions and validation findings with Stakeholders

---

## Support Leads

### Role Summary
Support Leads represent customer support and operational readiness needs before and after a release. They help ensure that teams can respond to customer questions and feed recurring issues back into product planning.

### Responsibilities
- Identify support impacts, training needs, and operational dependencies
- Prepare support guidance, known-issue information, and escalation paths
- Coordinate support readiness for launches and significant changes
- Summarize customer issues and recurring feedback for follow-up

### Goals
- Help support teams respond accurately and consistently
- Reduce customer impact and shorten time to resolve post-release issues

### Typical Communication
- Support readiness checklists, FAQs, and escalation guidance
- Release briefings and post-release issue summaries

### Interactions with Existing Roles
- Shares customer feedback and support needs with Product Managers
- Coordinates launch readiness and support dependencies with Project Managers and Release Managers
- Works with Developers and Technical Leads to diagnose defects and route fixes
- Aligns support scenarios and acceptance coverage with QA/Testing
- Provides release communications and known issues to Stakeholders and support teams

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads make sure project outcomes can be measured and that teams can interpret the resulting evidence reliably.

### Responsibilities
- Translate success metrics into measurement plans and data requirements
- Coordinate instrumentation and dashboard needs with delivery teams
- Validate data quality and metric definitions
- Analyze results and explain limitations or notable trends

### Goals
- Provide trustworthy evidence of project outcomes
- Help teams make informed product and delivery decisions

### Typical Communication
- Measurement plans, metric definitions, dashboards, and analysis summaries
- Data-quality findings and outcome reviews

### Interactions with Existing Roles
- Defines outcome measures with Product Managers and clarifies how success will be assessed
- Works with Developers and Technical Leads on instrumentation and data dependencies
- Partners with QA/Testing on data-quality checks and measurement acceptance criteria
- Shares measurement dependencies and reporting needs with Project Managers
- Presents findings and caveats to Stakeholders to support evidence-based decisions

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads guide technical implementation and help teams make maintainable architecture and engineering decisions. They support delivery without replacing the responsibilities of individual Developers or Product Managers.

### Responsibilities
- Guide technical design, engineering standards, and architecture trade-offs
- Identify technical dependencies, feasibility constraints, and delivery risks
- Support estimation and decomposition of technical work
- Encourage maintainability, testability, and appropriate technical documentation
- Coordinate technical decisions across Developers and dependent teams

### Goals
- Deliver reliable solutions that meet product needs and remain maintainable
- Surface technical risks and decisions early enough for informed planning

### Typical Communication
- Technical designs, architecture decisions, and code reviews
- Engineering estimates, dependency updates, and risk discussions

### Interactions with Existing Roles
- Guides Developers through technical design and implementation and supports peer review
- Explains feasibility, options, and technical trade-offs to Product Managers
- Shares technical dependencies, estimates, and risks with Project Managers
- Collaborates with QA/Testing to ensure the solution is testable and observable
- Coordinates secure design expectations with the Security Lead and readiness with the Release Manager

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- A person may cover multiple roles on a project; teams should name the accountable owner for each responsibility and decision.
