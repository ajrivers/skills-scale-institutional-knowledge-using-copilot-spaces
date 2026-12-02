# OctoAcme Personas

This document defines *typical roles and responsibilities* used in OctoAcme project docs and exercises.
Roles are adaptable: one person may cover multiple roles on a small team, or a role may be shared. Make ownership explicit for each project so responsibilities are covered without duplicating decision-making.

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

## Scrum Masters / Agile Facilitators

### Role Summary
Scrum Masters or Agile Facilitators help teams use their chosen delivery practices effectively. They facilitate team collaboration and help remove impediments; they do not replace the Project Manager's ownership of plans, schedules, or stakeholder reporting.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives as appropriate
- Help the team identify and address impediments, escalating cross-team blockers when needed
- Coach the team on its agreed ways of working and encourage continuous improvement
- Help make work and team-level delivery concerns visible

### Goals
- Enable productive collaboration and continuous improvement
- Surface blockers early and help the team resolve them

### Typical Communication
- Team ceremonies and working agreements
- Impediment tracking and retrospective actions
- Coordination with the Project Manager on delivery risks and dependencies

### Interactions with Other Roles
- Works with the Project Manager to make blockers, dependencies, and team-level risks visible while leaving project-plan and stakeholder-reporting ownership with the Project Manager.
- Helps Developers improve collaboration and flow; partners with the Product Manager to keep planning and review discussions aligned with product priorities.

---

## Business Analysts

### Role Summary
Business Analysts clarify stakeholder and business needs, translating them into requirements, workflows, and acceptance criteria that teams can understand and validate.

### Responsibilities
- Elicit and document business needs, requirements, and process workflows
- Identify gaps, assumptions, and dependencies in requirements
- Help define clear, testable acceptance criteria
- Support validation that delivered work meets the agreed need

### Goals
- Build shared understanding of the problem and expected outcomes
- Reduce ambiguity and rework caused by incomplete requirements

### Typical Communication
- Stakeholder interviews and requirements workshops
- Process maps, feature specifications, and acceptance criteria
- Ongoing clarification with delivery and test teams

### Interactions with Other Roles
- Partners with the Product Manager to clarify customer needs, scope, and priorities; the Product Manager remains accountable for product direction and backlog priority.
- Works with Developers to answer requirement questions and assess trade-offs, and with QA / Test Engineers to make expected behavior testable.
- Shares requirement changes and dependencies with the Project Manager for planning and coordination.

---

## QA / Test Engineers

### Role Summary
QA / Test Engineers help the team build confidence in quality by planning and performing testing throughout delivery, and by making defects and quality risks visible.

### Responsibilities
- Define test approaches aligned with acceptance criteria and project risks
- Create and maintain automated and exploratory tests
- Report defects with clear reproduction details and impact
- Assess test coverage and communicate unresolved quality risks

### Goals
- Detect issues early and provide evidence about product quality
- Support reliable releases without treating testing as a handoff at the end

### Typical Communication
- Test plans, test results, and defect reports
- Collaboration during development and code review
- Release-readiness updates and quality-risk discussions

### Interactions with Other Roles
- Works with Developers throughout implementation to prevent, investigate, and resolve defects.
- Confirms acceptance criteria and expected behavior with the Product Manager or Business Analyst.
- Shares quality risks and release-readiness evidence with the Project Manager and Release Manager / SRE; advises on risk but does not independently decide product scope or release timing.

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers investigate user needs and shape usable, accessible experiences through research, design, and validation.

### Responsibilities
- Plan and conduct user research or usability evaluations
- Create and communicate user flows, interaction designs, and prototypes
- Identify usability and accessibility concerns and recommend improvements
- Validate design assumptions with users and share findings with the team

### Goals
- Ensure solutions address user needs and are understandable and usable
- Reduce the risk of investing in experiences that do not solve the right problem

### Typical Communication
- Research findings and usability reports
- Design reviews, prototypes, and user-flow documentation
- Ongoing collaboration during product planning and implementation

### Interactions with Other Roles
- Partners with the Product Manager to connect user needs and research findings to product outcomes and priorities.
- Works with the Business Analyst to align user workflows with documented needs, and with Developers to ensure designs are understood and feasible.
- Shares usability findings and design changes with the Project Manager when they affect scope, dependencies, or delivery plans.

---

## Release Managers / Site Reliability Engineers (SREs)

### Role Summary
Release Managers and SREs coordinate the operational readiness and safe deployment of changes. Depending on the team, these responsibilities may be held by one role or shared across people.

### Responsibilities
- Coordinate release readiness checks, deployment plans, and rollback plans
- Confirm monitoring, alerting, and operational support needs are addressed
- Monitor releases and help coordinate incident response when needed
- Feed operational reliability issues and lessons back into planned work

### Goals
- Make releases predictable, observable, and recoverable
- Protect service reliability while enabling timely delivery

### Typical Communication
- Release checklists, deployment plans, and readiness updates
- Operational dashboards, alerts, and incident reviews
- Coordination with delivery teams before and after deployment

### Interactions with Other Roles
- Coordinates with Developers and QA / Test Engineers on deployment requirements, test evidence, and rollback readiness.
- Works with the Project Manager on release timing, dependencies, and operational risks; the Project Manager retains overall project coordination.
- Shares operational findings with the Product Manager so reliability and follow-up work can be prioritized against product outcomes.

---

## Executive Sponsors / Steering Committees

### Role Summary
Executive Sponsors or Steering Committees provide strategic sponsorship and resolve decisions that exceed the project team's authority. Their responsibilities may be held by one sponsor or shared by a committee.

### Responsibilities
- Champion the project and its alignment with organizational strategy
- Make funding and strategic priority decisions within their authority
- Resolve escalated cross-organizational issues and trade-offs
- Review project health, risks, and progress toward intended outcomes

### Goals
- Maintain strategic support and clear decision-making
- Remove organizational obstacles to successful delivery

### Typical Communication
- Steering meetings and project health reviews
- Escalation decisions and stakeholder briefings

### Interactions with Other Roles
- Partners with the Product Manager on strategic outcomes and trade-offs; the Product Manager remains accountable for product direction and backlog priority.
- Works with the Project Manager on project health, escalations, and decisions while leaving day-to-day delivery coordination with the Project Manager.

---

## Project Coordinators / Project Administrators

### Role Summary
Project Coordinators or Project Administrators support the organization and documentation of delivery work, helping the team keep information and follow-ups current.

### Responsibilities
- Arrange meetings, prepare materials, and record actions and decisions
- Track follow-ups and help maintain project schedules and documentation
- Keep project boards and shared information current
- Bring overdue actions, changes, and emerging concerns to the Project Manager's attention

### Goals
- Make project information easy to find and act on
- Reduce missed follow-ups and administrative delays

### Typical Communication
- Meeting notes, action trackers, and decision logs
- Schedule updates and project board updates

### Interactions with Other Roles
- Supports the Project Manager, who remains accountable for the project plan, risks, and stakeholder reporting.
- Coordinates updates and follow-ups with Product Managers, Developers, and other contributors so project information reflects their work.

---

## Customer / Business Stakeholder Representatives

### Role Summary
Customer or Business Stakeholder Representatives bring customer and business perspectives to project discussions and help validate that outcomes address the agreed needs.

### Responsibilities
- Communicate business or customer needs, constraints, and expected outcomes
- Provide timely feedback on requirements, workflows, and proposed solutions
- Participate in validating delivered workflows and outcomes
- Raise changes or concerns that could affect scope or delivery

### Goals
- Ensure stakeholder needs are understood and considered
- Identify gaps between delivered outcomes and business or customer expectations

### Typical Communication
- Requirements workshops and stakeholder interviews
- Reviews, demonstrations, and validation feedback

### Interactions with Other Roles
- Works with the Product Manager and Business Analyst to clarify needs and acceptance criteria; the Product Manager retains product direction and backlog prioritization.
- Shares feedback affecting scope or timing with the Project Manager for coordination, and collaborates with UX Designers / User Researchers on user workflows and validation.

---

## Change Management / Communications Leads

### Role Summary
Change Management or Communications Leads plan stakeholder communications and adoption support so affected people understand and can use project outcomes.

### Responsibilities
- Identify affected stakeholder groups and assess change and adoption needs
- Plan communications, training, and other adoption support
- Coordinate readiness activities and collect feedback on adoption
- Surface adoption risks and recommended follow-up work

### Goals
- Help stakeholders understand and adopt changes
- Reduce disruption and make adoption concerns visible early

### Typical Communication
- Stakeholder communication and training plans
- Readiness updates, feedback summaries, and adoption reports

### Interactions with Other Roles
- Coordinates milestones, stakeholder impacts, and adoption risks with the Project Manager, who retains overall delivery coordination.
- Aligns adoption activities with the Product Manager's intended outcomes and priorities, and works with UX Designers / User Researchers to incorporate user needs and feedback.
- Coordinates with Customer / Business Stakeholder Representatives on affected workflows and readiness; the Product Manager retains product decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

