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

## QA Lead / Test Manager

### Role Summary
The QA Lead / Test Manager owns the test strategy and quality gates across planning, execution, release, and retrospectives. They help teams build quality into the work rather than treating testing as a final handoff.

### Responsibilities
- Define test strategy, coverage, quality gates, and acceptance-testing approach
- Coordinate unit, integration, end-to-end, and manual test activities
- Track defects and verify that fixes meet acceptance criteria
- Identify quality risks and participate in release-readiness decisions

### Goals
- Prevent defects from reaching customers
- Provide consistent and visible evidence of release readiness
- Improve testability and reduce repeated quality issues

### Interactions with existing roles
- Collaborates with **Product Managers** to clarify acceptance criteria and customer-impact risks.
- Works with **Developers** on testability, automated coverage, defect reproduction, and verification.
- Partners with **Project Managers** to plan QA milestones, communicate risks, and align release dates.
- Reports quality status to **Stakeholders** and escalates unresolved release risks.

### Typical Communication
- Test plans and quality-risk updates
- Defect triage and release-readiness reviews
- Daily collaboration during active testing

---

## UX / Design Lead

### Role Summary
The UX / Design Lead owns the end-to-end user experience, including interaction patterns, visual design, accessibility, and usability validation.

### Responsibilities
- Translate customer and business needs into usable flows and design specifications
- Facilitate design exploration, reviews, and usability feedback
- Define accessibility and interaction standards
- Validate the delivered experience against approved designs

### Goals
- Create clear, usable, and accessible customer experiences
- Reduce rework caused by late usability or feasibility concerns
- Ensure delivery matches the intended experience

### Interactions with existing roles
- Works with **Product Managers** to connect customer problems, requirements, and success metrics.
- Collaborates with **Developers** on feasibility, implementation details, and design quality.
- Partners with the **QA Lead / Test Manager** on usability and acceptance expectations.
- Reviews trade-offs with **Project Managers** and **Stakeholders** when scope or timelines affect design.

### Typical Communication
- Design reviews and prototypes
- Usability findings and accessibility guidance
- Annotated specifications and implementation feedback

---

## Release / Deployment Manager

### Role Summary
The Release / Deployment Manager owns coordination for release planning, deployment execution, environment readiness, and rollback preparedness.

### Responsibilities
- Plan release windows, dependencies, and deployment sequences
- Coordinate release candidates and environment approvals
- Verify rollback and mitigation plans
- Communicate release status and post-deployment verification needs

### Goals
- Deliver releases predictably with minimal customer disruption
- Ensure teams are ready to deploy, verify, and recover
- Keep operational and stakeholder communications synchronized

### Interactions with existing roles
- Partners with **Developers** and the **QA Lead / Test Manager** to confirm release candidate readiness.
- Coordinates release plans and risks with **Project Managers**.
- Provides operational information to **Product Managers**, **Support / Operations Leads**, and **Stakeholders**.
- May coordinate directly with on-call or operations teams during deployment and incidents.

### Typical Communication
- Release plans and go/no-go reviews
- Deployment windows and rollback checklists
- Post-deployment verification reports

---

## Security Lead

### Role Summary
The Security Lead identifies security requirements and risk, guides secure implementation, and coordinates validation and remediation.

### Responsibilities
- Define threat-modeling, dependency, and security-testing expectations
- Review security-sensitive designs and significant changes
- Coordinate vulnerability triage and remediation
- Support release decisions for unresolved security risks

### Goals
- Reduce exploitable vulnerabilities and security debt
- Make security responsibilities visible throughout delivery
- Ensure security risks are understood and owned

### Interactions with existing roles
- Advises **Developers** on secure design and remediation.
- Works with the **QA Lead / Test Manager** on security testing and release evidence.
- Provides risk updates to **Project Managers** and **Product Managers**.
- Coordinates risk acceptance or escalation with **Stakeholders** and appropriate security incident teams.

### Typical Communication
- Threat models and security review findings
- Vulnerability status and remediation plans
- Security release gates and risk escalations

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead establishes the measurement strategy, instrumentation requirements, and reporting needed to evaluate project outcomes.

### Responsibilities
- Define metrics, data sources, and instrumentation requirements
- Validate event tracking and reporting accuracy
- Analyze outcomes and communicate findings
- Recommend metric or experiment changes based on evidence

### Goals
- Enable reliable, data-informed decisions
- Ensure success metrics are measurable before delivery
- Convert results into clear product and delivery insights

### Interactions with existing roles
- Works with **Product Managers** to refine success metrics and outcome hypotheses.
- Partners with **Developers** on event definitions, telemetry, and data availability.
- Coordinates measurement validation with the **QA Lead / Test Manager**.
- Reports progress and insights through **Project Managers** and **Stakeholders**.

### Typical Communication
- Measurement plans and dashboards
- Experiment and success-metric reviews
- Outcome analyses and recommendations

---

## Support / Operations Lead

### Role Summary
The Support / Operations Lead represents customer support and operational readiness throughout delivery and during post-release operations.

### Responsibilities
- Surface recurring customer and operational concerns
- Prepare support documentation, knowledge, and escalation paths
- Validate monitoring, ownership, and incident procedures
- Communicate known issues and customer impact

### Goals
- Improve operational readiness before release
- Reduce time to detect and resolve customer-impacting issues
- Keep customer-facing teams informed and prepared

### Interactions with existing roles
- Provides customer feedback to **Product Managers** and **Stakeholders**.
- Works with **Developers** and the **Release / Deployment Manager** on readiness and observability.
- Coordinates known issues and acceptance risks with the **QA Lead / Test Manager**.
- Partners with **Project Managers** on communications and post-release follow-up.

### Typical Communication
- Operational-readiness and support reviews
- Known-issue summaries and escalation plans
- Customer-impact updates and incident follow-ups

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master / Delivery Facilitator enables an agile team to maintain healthy flow, effective ceremonies, and continuous improvement. This role applies when a Scrum or facilitation role is part of the team structure.

### Responsibilities
- Facilitate agreed ceremonies and working agreements
- Help the team identify and remove delivery impediments
- Improve backlog readiness, flow, and team practices
- Coordinate continuous-improvement actions

### Goals
- Increase team predictability and collaboration
- Reduce avoidable delivery impediments
- Create regular opportunities for reflection and improvement

### Interactions with existing roles
- Works with **Project Managers** on delivery risks and cross-team dependencies.
- Partners with **Developers** and the **QA Lead / Test Manager** on capacity, flow, and readiness.
- Coordinates backlog readiness and priority discussions with **Product Managers**.
- Shares improvement outcomes with **Stakeholders** when they affect plans or commitments.

### Typical Communication
- Sprint or iteration planning and retrospectives
- Impediment tracking and team health updates
- Delivery flow and improvement discussions

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

