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

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads guide engineering decisions and coordinate technical work across components or teams while Developers remain responsible for implementation.

### Responsibilities
- Set and communicate technical direction within agreed product goals and constraints
- Coordinate architecture, integration points, and cross-component dependencies
- Surface technical risks, options, and estimates early
- Support Developers with design decisions, reviews, and technical blockers

### Goals
- Keep the solution secure, maintainable, and aligned with technical standards
- Reduce integration surprises and make technical trade-offs visible

### Typical Communication
- Technical designs, architecture notes, and code reviews
- Planning and dependency discussions with engineering and product

### Interactions with Existing Roles
- Partner with Developers on implementation choices, reviews, and resolving technical blockers
- Explain feasibility, effort, and trade-offs to Product Managers so prioritization reflects technical constraints
- Give Project Managers clear estimates, dependency information, and technical risks for plans and status updates

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts clarify stakeholder needs and connect business outcomes to requirements and acceptance criteria.

### Responsibilities
- Elicit, document, and validate business and user requirements
- Keep requirements and decisions traceable to project goals and success measures
- Identify gaps, assumptions, and dependencies in proposed scope
- Help turn requirements into clear, testable acceptance criteria

### Goals
- Ensure the team shares an actionable understanding of the problem and expected outcomes
- Reduce rework caused by ambiguous or conflicting requirements

### Typical Communication
- Requirements briefs, process maps, and decision records
- Discovery sessions and backlog refinement

### Interactions with Existing Roles
- Work with Product Managers to clarify user needs, scope, priorities, and outcome measures
- Answer Developers' questions and validate that proposed solutions satisfy requirements
- Keep Project Managers informed about open decisions, requirement dependencies, and scope changes

---

## Quality Assurance / Test Leads

### Role Summary
Quality Assurance (QA) or Test Leads coordinate the test approach and provide evidence about whether work meets acceptance and quality expectations.

### Responsibilities
- Define test strategy, coverage, and quality checkpoints with the team
- Coordinate functional, integration, and regression testing as appropriate
- Track defects, risks, and test results and make release-impacting issues visible
- Improve testability and appropriate automation with Developers

### Goals
- Find important issues early and provide reliable evidence for acceptance and release decisions
- Keep quality risks and outstanding defects transparent

### Typical Communication
- Test plans, defect records, and readiness summaries
- Acceptance reviews and quality checkpoints

### Interactions with Existing Roles
- Collaborate with Developers on test design, reproducible defects, and fixes
- Align with Product Managers on acceptance criteria, user impact, and acceptable quality trade-offs
- Report test progress, blockers, and release risks to Project Managers for schedule and status coordination

---

## Security Leads

### Role Summary
Security Leads advise on security risks and requirements and coordinate validation of security controls for the project.

### Responsibilities
- Identify security requirements, threats, and relevant compliance considerations
- Advise on secure design and implementation and review higher-risk changes
- Coordinate security testing and track findings through remediation or an accepted decision
- Escalate material security risks through established incident and security processes

### Goals
- Address security risks early and make residual risks and decisions explicit
- Support delivery of features that protect users, systems, and data

### Typical Communication
- Threat assessments, security review findings, and remediation tracking
- Security checkpoints and incident response channels

### Interactions with Existing Roles
- Advise Developers on secure implementation and collaborate on remediation
- Help Product Managers understand user impact and security trade-offs without obscuring risk ownership
- Coordinate security gates and escalations with Project Managers; urgent incidents follow the security incident runbook and Security on-call process

---

## Support / Operations Leads

### Role Summary
Support or Operations Leads represent the needs of teams responsible for operating the service and helping customers after delivery.

### Responsibilities
- Define operational readiness needs, including monitoring, alerting, runbooks, and support handoffs
- Surface capacity, reliability, and supportability risks before release
- Coordinate operational validation and handoff for changes
- Summarize known issues and support guidance for affected teams

### Goals
- Make delivered changes observable, supportable, and ready for reliable operation
- Reduce avoidable customer impact and time to diagnose incidents

### Typical Communication
- Operational readiness checklists, dashboards, runbooks, and handoff notes
- Release readiness and incident coordination

### Interactions with Existing Roles
- Work with Developers on observability, failure modes, and operational documentation
- Inform Product Managers about customer and support impact and help shape user-facing guidance
- Coordinate operational milestones, handoffs, and readiness risks with Project Managers and Release Managers

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution across teams; they do not replace the decision-making responsibilities of product or engineering owners.

### Responsibilities
- Coordinate release scope, readiness checkpoints, and deployment timing
- Confirm that required acceptance, CI, security, and operational checks have clear outcomes
- Ensure rollout, verification, communication, and rollback plans are prepared
- Track release blockers and communicate status and decisions to affected teams

### Goals
- Make releases predictable, observable, and recoverable
- Ensure stakeholders understand release readiness and remaining risks

### Typical Communication
- Release plans, checklists, and stakeholder announcements
- Readiness reviews and deployment coordination

### Interactions with Existing Roles
- Coordinate with Developers on release candidates, fixes, and deployment verification
- Confirm scope and customer-facing timing with Product Managers
- Align milestones, dependencies, and status reporting with Project Managers
- Work with QA/Test and Support/Operations Leads to confirm quality evidence and operational readiness

---

## Sponsors / Stakeholder Liaisons

### Role Summary
Sponsors provide business direction and decisions that require authority beyond the delivery team. A Stakeholder Liaison may coordinate input across stakeholder groups on a sponsor's behalf.

### Responsibilities
- Confirm strategic alignment, business priority, and investment decisions
- Resolve organizational impediments or resource conflicts escalated by the team
- Make or obtain timely decisions on material scope, priority, and risk trade-offs
- Ensure key stakeholder perspectives and approvals are represented

### Goals
- Keep project direction aligned with business outcomes and stakeholder needs
- Enable the team to proceed when decisions or organizational support are needed

### Typical Communication
- Milestone reviews, decision records, and executive status updates
- Escalations and stakeholder alignment discussions

### Interactions with Existing Roles
- Receive concise progress, risk, and decision requests from Project Managers and provide timely direction or escalation support
- Align with Product Managers on business outcomes, priority, and major scope trade-offs
- Engage Developers and other delivery leads through the Product Manager or Project Manager to clarify constraints and decisions without bypassing day-to-day team coordination

---

## Assigning Responsibilities

Projects may combine these personas or assign a responsibility to an existing team member when the project does not need a dedicated role. The Project Manager and Product Manager should make ownership explicit during planning, identify a backup for critical responsibilities where practical, and record unresolved decision or approval boundaries. Combining roles does not remove required reviews, controls, or escalation paths.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

