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

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate agile ceremonies, protect team focus, remove delivery impediments, and coach the team on predictable, continuous improvement. They complement Project Managers by concentrating on team flow and process health.

### Responsibilities
- Facilitate standups, planning, reviews, retrospectives, and other delivery ceremonies
- Identify and remove team-level blockers and coordination delays
- Coach the team on backlog readiness, working agreements, and iterative delivery
- Track delivery flow and raise persistent impediments to the Project Manager
- Help teams apply agreed improvements from retrospectives

### Goals
- Improve predictability and reduce avoidable delivery friction
- Keep teams focused on achievable sprint or iteration commitments
- Strengthen continuous improvement and team ownership

### Typical Communication
- Daily team facilitation and impediment triage
- Sprint planning and retrospective facilitation
- Delivery-flow updates to the Project Manager

### Interactions with Existing Roles
- Work with Developers to identify and resolve day-to-day blockers.
- Coordinate with Product Managers on backlog readiness and prioritization.
- Support Project Managers with dependencies, delivery health, and escalation needs.

---

## Quality Assurance Leads

### Role Summary
Quality Assurance Leads own the overall test strategy and release-quality process. They ensure that test planning, environments, coverage, and acceptance validation are coordinated across the delivery team.

### Responsibilities
- Define test strategy, test types, environments, and entry criteria
- Coordinate test planning and release-readiness checks
- Ensure acceptance criteria are testable and defects are tracked clearly
- Validate quality gates and report release risk to delivery leaders
- Promote defect-prevention practices across engineering and product work

### Goals
- Improve test coverage and defect detection before release
- Make release quality risks visible and actionable
- Increase confidence that implemented behavior meets acceptance criteria

### Typical Communication
- Test planning with delivery and product teams
- QA readiness reports and defect reviews
- Release-gate checks with Project Managers

### Interactions with Existing Roles
- Partner with Developers on testability, automation, defect reproduction, and remediation.
- Clarify acceptance criteria with Product Managers and confirm intended customer outcomes.
- Coordinate release risks and QA milestones with Project Managers.

---

## UX / Product Designers

### Role Summary
UX and Product Designers turn user needs into clear, usable, and consistent experiences. They lead discovery and design activities while validating that implementation and acceptance criteria reflect the intended customer experience.

### Responsibilities
- Conduct or support user research and usability discovery
- Create and maintain interaction designs, prototypes, and design specifications
- Establish design patterns and accessibility expectations
- Validate implementation against approved designs and customer needs
- Communicate design decisions and unresolved trade-offs

### Goals
- Improve usability, accessibility, and consistency
- Reduce costly rework caused by unclear or late design decisions
- Ensure delivered solutions address real customer needs

### Typical Communication
- Design reviews and usability testing
- Product discovery and prioritization discussions
- Implementation reviews with Developers and QA

### Interactions with Existing Roles
- Work with Product Managers to align research, problem framing, priorities, and success measures.
- Collaborate with Developers on feasibility, interaction details, and implementation trade-offs.
- Support QA and Testing by defining usability checks and acceptance expectations.

---

## Site Reliability / Operations Leads

### Role Summary
Site Reliability and Operations Leads ensure that services are observable, deployable, supportable, and resilient. They establish operational readiness and participate in incident and capacity planning.

### Responsibilities
- Define monitoring, alerting, capacity, recovery, and support requirements
- Assess operational readiness before deployment
- Coordinate incident response and service ownership
- Review changes for availability, performance, and operational impact
- Maintain runbooks and post-incident follow-up actions

### Goals
- Reduce operational risk and mean time to recovery
- Maintain appropriate service availability and capacity
- Improve monitoring and supportability of delivered features

### Typical Communication
- Operational readiness reviews
- Monitoring and incident dashboards
- Deployment and rollback coordination

### Interactions with Existing Roles
- Work with Developers on observability, capacity, secure configuration, and reliability requirements.
- Coordinate release readiness and operational risks with Project Managers.
- Participate with QA in production verification and with stakeholders in incident communications.

---

## Security Leads / Security Engineers

### Role Summary
Security Leads and Security Engineers embed security requirements and risk management throughout the delivery lifecycle. They help teams identify threats, apply controls, and respond to security findings.

### Responsibilities
- Define security requirements and participate in threat modeling
- Review designs and implementations for security risks
- Coordinate vulnerability findings, remediation, and exception decisions
- Support security testing and incident response
- Maintain security guidance and release-risk evidence

### Goals
- Reduce the likelihood and impact of security vulnerabilities
- Integrate security checks without blocking necessary delivery
- Improve documented ownership and remediation of security risks

### Typical Communication
- Threat-model and architecture reviews
- Security findings and remediation tracking
- Security readiness reports for release decisions

### Interactions with Existing Roles
- Advise Developers on secure implementation and support remediation.
- Coordinate security test scope and validation with QA/Testing.
- Report security risks and release gates to Project Managers and Product Managers.

---

## Customer Success / Support Leads

### Role Summary
Customer Success and Support Leads represent customer needs after and during delivery. They turn customer feedback and support trends into actionable product and release information.

### Responsibilities
- Gather and summarize customer feedback and recurring support needs
- Help define customer-facing documentation and support scenarios
- Communicate upcoming changes and known issues to users
- Coordinate issue triage and escalation for post-release problems
- Identify adoption and customer-outcome information for product decisions

### Goals
- Improve adoption and customer satisfaction
- Surface real customer needs early and accurately
- Reduce confusion and support load around releases

### Typical Communication
- Customer feedback and support trend reviews
- Release notes and stakeholder announcements
- Post-release issue coordination

### Interactions with Existing Roles
- Provide customer outcomes and feedback to Product Managers for roadmap and prioritization decisions.
- Coordinate known issues and reproduction details with Developers and QA/Testing.
- Partner with Project Managers on stakeholder communications and release messaging.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

