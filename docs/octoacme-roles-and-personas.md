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

## Delivery Leads / Scrum Masters

### Role Summary
Delivery Leads or Scrum Masters facilitate the team's day-to-day delivery, help remove impediments, and support continuous improvement. The role complements project management and does not replace the Project Manager's ownership of overall plans, risks, or stakeholder communication.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help the team identify and resolve workflow blockers
- Make work progress and delivery impediments visible
- Encourage collaboration and improvement in the team's delivery practices

### Goals
- Help the team deliver a steady flow of useful, testable work
- Surface blockers early and support a healthy, sustainable team process

### Typical Communication and Interactions
- Coordinate with the Project Manager on schedules, dependencies, and escalated risks
- Work with the Product Manager to ensure backlog items are understood and ready for delivery
- Help Developers raise technical impediments and coordinate day-to-day work
- Share delivery progress and blockers in team ceremonies and project updates

---

## Release Managers / Release Coordinators

### Role Summary
Release Managers coordinate release readiness and deployment activities, ensuring the right people, checks, and communications are in place. In smaller teams, these responsibilities may be shared with existing roles.

### Responsibilities
- Coordinate the release schedule, scope, readiness checks, and go/no-go inputs
- Ensure release notes, deployment steps, and rollback or mitigation plans are prepared
- Coordinate staging and production verification and track release issues
- Arrange release communications with affected teams and stakeholders

### Goals
- Make releases predictable, observable, and safe to recover
- Ensure release decisions are based on clear readiness information

### Typical Communication and Interactions
- Align with the Product Manager on release scope and acceptance expectations
- Coordinate timing, dependencies, and stakeholder updates with the Project Manager
- Work with Developers on build artifacts, deployment steps, and technical readiness
- Confirm test evidence with the QA Lead and operational readiness with the SRE / Operations Lead
- Coordinate security checks and unresolved security risks with the Security Lead

---

## QA Leads / Test Managers

### Role Summary
QA Leads define and coordinate the project's quality approach, helping the team verify that deliverables meet acceptance criteria and are ready for release. They work with Developers and product roles rather than treating quality as a separate final-stage activity.

### Responsibilities
- Establish a risk-based test strategy and agree on appropriate test coverage
- Coordinate test planning, execution, defect triage, and acceptance evidence
- Help define clear, testable acceptance criteria and quality gates
- Track quality risks and communicate unresolved defects or coverage gaps

### Goals
- Identify defects and quality risks early
- Provide reliable evidence that deliverables meet agreed expectations

### Typical Communication and Interactions
- Partner with the Product Manager to clarify acceptance criteria and expected behavior
- Collaborate with Developers on testability, test automation, and defect resolution
- Coordinate usability checks with the UX/Design Lead and security validation with the Security Lead
- Report quality risks and readiness evidence to the Project Manager and Release Manager

---

## UX / Design Leads

### Role Summary
UX / Design Leads guide user research and experience design so that product decisions and implementations address user needs, usability, and accessibility.

### Responsibilities
- Plan and synthesize user research and feedback
- Create and review experience flows, prototypes, and design guidance
- Identify usability and accessibility requirements for planned work
- Validate designs and implemented experiences with users or appropriate checks

### Goals
- Deliver coherent, usable, and accessible experiences
- Ensure product decisions are informed by user needs

### Typical Communication and Interactions
- Work with the Product Manager to connect user needs and research findings to priorities and acceptance criteria
- Collaborate with Developers on feasible implementation and design details
- Coordinate usability and accessibility validation with the QA Lead
- Share research insights with Customer Support / Success Representatives and relevant stakeholders

---

## Security Leads

### Role Summary
Security Leads help teams identify and manage security requirements and risks throughout a project's lifecycle. They advise delivery teams and coordinate escalation for security issues in accordance with organizational policies.

### Responsibilities
- Identify applicable security requirements and advise on threat modeling
- Help teams plan security reviews, testing, and remediation
- Track security risks and communicate unresolved findings through agreed escalation paths
- Support security incident readiness and coordination with the appropriate response team

### Goals
- Reduce security risk without leaving security ownership ambiguous
- Make required security controls and review evidence clear before release

### Typical Communication and Interactions
- Work with the Product Manager to clarify security-related product requirements
- Advise Developers on secure design and implementation and coordinate validation with the QA Lead
- Review release controls and operational risks with the Release Manager and SRE / Operations Lead
- Keep the Project Manager informed of security risks, dependencies, and escalations

---

## SRE / Operations Leads

### Role Summary
SRE / Operations Leads guide service reliability and operational readiness, including observability, capacity, and incident response practices.

### Responsibilities
- Define operational readiness expectations, service health indicators, and observability needs
- Advise on reliability, capacity, resilience, and recovery requirements
- Coordinate operational readiness reviews and incident response responsibilities
- Monitor operational risks and feed production learnings into future work

### Goals
- Operate reliable services and detect issues quickly
- Ensure teams can safely deploy, monitor, and recover their services

### Typical Communication and Interactions
- Collaborate with Developers on service ownership, telemetry, and reliability improvements
- Coordinate deployment safety and readiness with the Release Manager
- Work with the Security Lead on operational security and incident readiness
- Align reliability goals and risk trade-offs with the Product Manager and Project Manager

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help teams define how outcomes will be measured and ensure the instrumentation and reporting needed to evaluate them are understood.

### Responsibilities
- Translate product success metrics into measurement plans and data requirements
- Advise on instrumentation, data quality, privacy-aware collection, and analysis
- Coordinate experiments or evaluation plans when appropriate
- Report findings and limitations so teams can make evidence-informed decisions

### Goals
- Make project outcomes measurable and interpretable
- Provide trustworthy evidence for product and delivery decisions

### Typical Communication and Interactions
- Align with the Product Manager on success metrics and evaluation questions
- Work with Developers on event instrumentation and data quality
- Coordinate with the UX / Design Lead when user research or experience measures are needed
- Share outcome evidence with the Project Manager for status and stakeholder reporting

---

## Customer Support / Success Representatives

### Role Summary
Customer Support / Success Representatives bring customer questions, feedback, and recurring issues into project planning and help ensure customer-facing teams are prepared for changes.

### Responsibilities
- Summarize customer feedback, support trends, and recurring pain points
- Help reproduce and document customer-reported issues
- Identify support readiness needs, including knowledge articles and customer communications
- Relay relevant release outcomes and known issues to customer-facing teams

### Goals
- Ensure customer needs and service impacts inform product decisions
- Help customers and support teams navigate changes effectively

### Typical Communication and Interactions
- Share customer feedback and impact with the Product Manager to inform priorities
- Work with Developers and the QA Lead to clarify issue reproduction and expected behavior
- Coordinate release notes, known issues, and support readiness with the Release Manager
- Provide customer-impact context to the Project Manager and relevant stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams may combine responsibilities across people; make ownership and escalation paths explicit for each project.
