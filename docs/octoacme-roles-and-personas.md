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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators help delivery teams follow agreed ways of working, resolve impediments, and improve continuously. This role complements Project Managers by focusing on team flow and facilitation rather than overall project administration.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Remove or escalate team-level blockers and dependencies
- Promote transparent progress, healthy team practices, and iterative improvement
- Help the team inspect outcomes and adapt plans

### Goals
- Improve delivery flow and predictability
- Reduce recurring blockers and wasted team effort
- Strengthen team accountability and continuous improvement

### Typical Communication
- Daily facilitation and impediment tracking
- Retrospective notes and follow-up action items
- Delivery health updates to the Project Manager

### Interactions with Existing Roles
- Partners with the Project Manager on risks, dependencies, and delivery plans without duplicating project administration.
- Works with Developers and QA to surface blockers and improve the team's Definition of Done.
- Coordinates with Product Managers to keep priorities clear and ensure planned work is ready for the team.

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads provide technical direction and help the team make maintainable, scalable, and secure implementation choices. They bridge engineering trade-offs with product and delivery planning.

### Responsibilities
- Define and communicate technical direction and architectural approaches
- Review significant designs and implementation risks
- Support estimation, sequencing, and technical dependency identification
- Mentor developers and promote engineering standards

### Goals
- Deliver reliable, maintainable solutions
- Reduce technical risk and avoidable rework
- Improve engineering quality, observability, and delivery confidence

### Typical Communication
- Technical design reviews and architecture decisions
- Estimation and planning discussions
- Risk and dependency updates

### Interactions with Existing Roles
- Works with Product Managers to explain feasibility, technical trade-offs, and delivery options.
- Aligns with Project Managers on milestones, technical dependencies, and escalation needs.
- Coaches Developers and partners with QA on testability, quality practices, and release readiness.
- Consults specialists such as UX, security, or operations leads when decisions cross their areas.

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent customer and usability needs throughout discovery and delivery. They turn research and product intent into coherent, accessible interactions.

### Responsibilities
- Plan and conduct or synthesize user research
- Define interaction flows, prototypes, and design standards
- Validate usability and accessibility requirements
- Resolve design trade-offs with engineering constraints

### Goals
- Improve customer value and usability
- Establish consistent, accessible experiences
- Reduce late-stage design rework

### Typical Communication
- Discovery findings and design critiques
- User flows, prototypes, and acceptance criteria
- Handoff and implementation review sessions

### Interactions with Existing Roles
- Partners with Product Managers to understand customer problems and validate proposed solutions.
- Collaborates with Developers on implementation quality and feasible alternatives.
- Works with QA to define usability and accessibility acceptance checks.
- Updates the Project Manager on design dependencies and review milestones.

---

## Release Managers / Deployment Leads

### Role Summary
Release Managers and Deployment Leads coordinate production readiness and safe deployment. They provide a clear owner for release evidence, rollout, rollback, and stakeholder communication.

### Responsibilities
- Maintain the release plan and deployment window
- Confirm that acceptance criteria, CI checks, and release approvals are complete
- Coordinate staging verification, production rollout, and post-deployment checks
- Prepare rollback or mitigation steps and release communications

### Goals
- Deliver releases safely and predictably
- Reduce deployment disruption and recovery time
- Ensure stakeholders and support teams are prepared

### Typical Communication
- Release checklists and go/no-go updates
- Deployment status and verification reports
- Release notes and incident or rollback coordination

### Interactions with Existing Roles
- Works with Product and Project Managers to confirm scope, timing, and stakeholder communication.
- Coordinates with Developers and QA on build readiness, smoke tests, and known risks.
- Partners with Support and Operations for readiness and user-facing communications.
- Escalates unresolved release risks to the Project Manager and appropriate technical or security leads.

---

## Support / Customer Operations Leads

### Role Summary
Support and Customer Operations Leads represent operational feasibility and customer impact. They feed real-world support needs into planning and prepare teams for new or changed functionality.

### Responsibilities
- Identify support, training, documentation, and operational readiness needs
- Aggregate customer feedback and recurring issue themes
- Validate support content and escalation procedures
- Communicate incidents, known issues, and customer impact

### Goals
- Improve customer readiness and service quality
- Reduce avoidable support demand and escalation time
- Ensure customer evidence informs product decisions

### Typical Communication
- Support readiness reviews and operational runbooks
- Customer feedback summaries and known-issue updates
- Incident status and release announcements

### Interactions with Existing Roles
- Advises Product Managers and stakeholders using customer feedback and support trends.
- Works with Project Managers to identify readiness activities and support dependencies.
- Collaborates with Developers and the Technical Lead on known limitations and troubleshooting information.
- Coordinates with Release Managers for launch readiness and with Security on customer-impacting incidents.

---

## Security Leads / Security Engineers

### Role Summary
Security Leads and Security Engineers define security expectations and help teams identify and mitigate risks throughout delivery. They provide expertise for secure design and incident response.

### Responsibilities
- Define applicable security requirements and threat considerations
- Review architecture, dependencies, and high-risk changes
- Coordinate security testing and remediation
- Support security incident triage and response

### Goals
- Reduce security exposure and unresolved vulnerabilities
- Embed security decisions into normal delivery activities
- Improve preparedness and accountability for incidents

### Typical Communication
- Threat assessments and security review findings
- Vulnerability remediation plans
- Incident updates and escalation decisions

### Interactions with Existing Roles
- Advises Product Managers on security constraints that affect scope or prioritization.
- Partners with Technical Leads and Developers on secure design and remediation.
- Works with QA and Release Managers on required checks and release blocking issues.
- Coordinates with Project Managers and Stakeholders on risk treatment, deadlines, and incident communication.

---

## QA Leads / Test Managers

### Role Summary
QA Leads and Test Managers own the quality strategy across the project. They ensure that test activities are planned early and that acceptance criteria are validated consistently.

### Responsibilities
- Define test strategy, coverage, environments, and entry or exit criteria
- Coordinate automated and manual test activities
- Validate acceptance criteria and the team's Definition of Done
- Track quality risks and escalate unresolved defects

### Goals
- Prevent defects and reduce release risk
- Provide consistent evidence of feature readiness
- Improve testability and defect feedback loops

### Typical Communication
- Test plans and quality status updates
- Acceptance or smoke test results
- Defect trends and release recommendations

### Interactions with Existing Roles
- Works with Product Managers to clarify acceptance criteria and customer risk.
- Supports Project Managers with quality milestones and unresolved release blockers.
- Collaborates with Developers and Technical Leads on testability, automation, and defect resolution.
- Partners with Release Managers on go/no-go evidence and post-deployment verification.

---

## Role Coverage in Smaller Projects

Projects may not have a dedicated person for every persona. In that case, the Project Manager should help assign the work to an existing role, named teammate, or agreed shared responsibility. The persona is an accountability pattern rather than a requirement for separate job titles.

- A Technical Lead or senior Developer may cover technical leadership and security review when a specialist is unavailable.
- A Product Manager or UX Lead may cover discovery and interaction design.
- A Project Manager or Delivery Facilitator may coordinate ceremonies and delivery impediments.
- A QA Lead or Developer may own test strategy and acceptance evidence.
- A Release Manager or Technical Lead may coordinate deployment and rollback.
- Support responsibilities may remain with a Support Lead or be shared by Product and Project Managers.

The assigned owner should be explicit in the project plan, and any work that crosses personas should include a documented handoff and escalation path.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

