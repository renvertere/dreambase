---
title: <% JSON.stringify(tp.file.title) %>
type: solution-assessment
tags:
  - solution
  - assessment
  - architecture
  - strategy
created: <% tp.date.now("YYYY-MM-DD") %>
status:
owner:
stakeholders:
---

# 🧭 Solution Assessment — <% tp.file.title %>

> Structured evaluation of a proposed solution to address a defined business or technical problem.

---

## 0. Executive Summary

### Recommendation

> State the decision clearly:
> - Approve
> - Reject
> - Conditional Approval

---

### Timeline Summary

| Phase | Duration | Status |
|---|---|---|
| Discovery & Planning | | |
| Initial Implementation | | |
| Controlled Deployment | | |
| Full Adoption | | |

---

### Expected Outcome

#### Business Impact
-

#### Operational Impact
-

#### Risk Reduction
-

#### Strategic Value
-

---

### Cost Summary

| Category | Estimated Cost | Notes |
|---|---|---|
| Infrastructure / Platform | | |
| Operational | | |
| Licensing | | |
| Training | | |

#### Key Cost Drivers

-
-
-

---

### Key Risks

| Risk | Mitigation |
|---|---|
| | |
| | |

---

### Decision Required

> Clearly state:
> - What needs approval
> - Who must approve it
> - What the next action is

---

## 1. Problem Statement

Define the problem or opportunity being addressed.

Include:

- Business context
- Technical context (if relevant)
- Current limitations
- Why action is required

Questions this section should answer:

- What is broken or missing?
- Who is impacted?
- What happens if the problem remains unsolved?

---

## 2. Desired Outcome

Describe the target state the solution should achieve.

Include:

- Operational improvements
- Business impact
- Risk reduction
- Performance improvements

---

## 3. Proposed Solution

Provide a clear narrative description of the proposed solution.

Focus on:

- What the solution does
- How it addresses the problem
- Why this approach was chosen

Avoid vendor or tool bias in this section.

---

## 4. Solution Components

Describe the logical components of the solution, not just technologies.

| Component | Role | Responsibility | Notes |
|---|---|---|---|
| Component A | Function | What it does | Key considerations |
| Component B | Function | What it does | Dependencies |

Components may include:

- Processes
- Platforms
- Tools
- Governance mechanisms
- Operational procedures

---

## 5. Operational Model

Describe how the solution will be operated and maintained.

Include:

- Ownership model
- Operational responsibilities
- Support model
- Monitoring and maintenance approach

Example questions:

- Who owns the system?
- Who responds to failures?
- How are updates deployed?

---

## 6. Benefits Assessment

Describe the value delivered by the solution.

| Benefit Category | Description |
|---|---|
| Operational | |
| Financial | |
| Risk Reduction | |
| Strategic | |

---

## 7. Architectural Principles

List the design principles guiding the solution.

Examples:

- Separation of responsibilities
- Security-first design
- Observability by default
- Automation over manual operations
- Scalability and resilience

---

## 8. Implementation Plan

### Phase 1 — Discovery & Planning

Activities:

- Stakeholder alignment
- Requirements validation
- Architecture design

Deliverables:

- Finalized design
- Implementation plan

Exit Criteria:

- Scope approved
- Design validated

---

### Phase 2 — Initial Implementation

Activities:

- Core solution deployment
- Initial configuration
- Operational validation

Exit Criteria:

- Stable operation
- Functional validation

---

### Phase 3 — Controlled Deployment

Activities:

- Limited production rollout
- Monitoring and validation

Exit Criteria:

- No operational disruptions
- Stable performance

---

### Phase 4 — Full Adoption

Activities:

- Organization-wide rollout
- Documentation and training

Deliverables:

- Operational runbooks
- Onboarding procedures

Exit Criteria:

- Operational ownership established
- Support processes validated

---

## 9. Risk Assessment

| Risk | Impact | Mitigation |
|---|---|---|
| Implementation complexity | | |
| Operational knowledge gap | | |
| Cost growth | | |
| Adoption resistance | | |

---

## 10. Success Criteria

Define measurable indicators of success.

Examples:

- Reduced operational incidents
- Improved system observability
- Faster troubleshooting
- Reduced operational overhead

---

## 11. Reference Materials

List supporting documentation:

- Architecture documentation
- Vendor documentation
- Internal standards
- Best practice guides

---

## 📋 Prompt for Use

> I am going to provide you with a proposed solution, architecture idea, or technical strategy.
> Please convert the information into the Solution Assessment Template.

Guidelines:

- Prioritize the executive summary and timeline visibility
- Identify the problem being solved
- Describe the desired outcome
- Extract the solution components and responsibilities
- Evaluate operational impact
- Build a high-level cost assessment
- Identify benefits and risks
- Structure the implementation plan into phases
- Define measurable success criteria

Output:

Return a fully structured markdown document using this template.
