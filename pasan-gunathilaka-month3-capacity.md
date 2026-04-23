# Capacity Planning: Monolith to Microservices Migration

## Project Context

- **Project:** Monolith to Microservices Migration
- **Deadline:** 9 months / 36 weeks
- **Scope:** 8 microservices
- **Target Uptime:** 99.9%
- **Team Size:** 6 engineers
- **Constraint:** Two engineers are only available at 50%

---

## Planning Assumptions

- Sprint length: 2 weeks
- Total project duration: 18 sprints
- Tech Lead is not 100% coding due to planning, reviews, stakeholder communication, and incident coordination
- Two engineers split their time with another project
- Team needs early ramp-up for platform and microservices learning
- Limited test environment will reduce some parallel execution

---

## Team Composition

| Team Member | Role | Availability | Effective FTE | Primary Skills |
|-------------|------|--------------|---------------|----------------|
| Tech Lead | Lead Engineer | 80% | 0.8 | Architecture, reviews, planning |
| Senior Engineer 1 | Backend Engineer | 100% | 1.0 | Backend, integrations |
| Senior Engineer 2 | Backend Engineer | 50% | 0.5 | APIs, service implementation |
| Senior Engineer 3 | Full Stack Engineer | 100% | 1.0 | Full stack, observability |
| Mid Engineer 1 | Frontend / Support Engineer | 100% | 1.0 | UI integration, testing support |
| Mid Engineer 2 | Backend Engineer | 50% | 0.5 | Backend, reporting support |

### Total Effective Capacity
**0.8 + 1.0 + 0.5 + 1.0 + 1.0 + 0.5 = 4.8 FTE**

---

## Capacity Reality

Although the team has 6 people, the real working capacity is closer to **4.8 full-time engineers**.

That is important because:
- planning based on 6 full-time people would be too optimistic
- part-time members add coordination overhead
- the Tech Lead has delivery and communication responsibilities
- migration work includes hidden overhead like monitoring, rollback, release checks, and environment coordination

---

## Historical Velocity Estimate

### Assumed Team Baseline
For a team of this size, a normal fully available velocity might be around:

- **32 story points per sprint**

### Adjustment for Actual Availability
Since the team is effectively 4.8 FTE instead of 6.0 FTE:

- 32 × (4.8 / 6.0) = **25.6 story points per sprint**

### Practical Planned Velocity
To stay realistic, the plan will use:

- **Target velocity: 25 story points per sprint**

---

## Learning Curve Adjustment

Microservices migration has extra complexity in:
- service boundaries
- deployment pipelines
- observability
- distributed debugging
- data ownership
- integration testing

For the first 4 sprints, delivery will likely be slower.

### Expected Velocity by Stage

| Stage | Sprints | Expected Velocity |
|------|---------|-------------------|
| Ramp-up period | Sprints 1-4 | 20-22 points |
| Stable delivery period | Sprints 5-12 | 25-27 points |
| High-risk migration period | Sprints 13-16 | 23-25 points |
| Final stabilization | Sprints 17-18 | 18-22 points |

---

## Project Effort Estimate

### Estimated Story Points by Phase

| Phase | Scope | Story Points | Expected Sprints | Duration |
|------|-------|--------------|------------------|----------|
| Phase 1 | Foundation and Auth Service | 70 | 3 | 6 weeks |
| Phase 2 | User, Product, Order Services | 160 | 6-7 | 12-14 weeks |
| Phase 3 | Payment, Inventory, Notification, Reporting | 140 | 6 | 12 weeks |
| Phase 4 | Final cutover, stabilization, decommission | 50 | 2-3 | 4-6 weeks |
| **Total** | 8 services + migration overhead | **420** | **17-19** | **34-38 weeks** |

---

## Capacity Fit Analysis

### Planned Capacity Over 18 Sprints
- **25 points/sprint × 18 sprints = 450 points**

### Estimated Work
- **420 story points**

### Raw Capacity Position
- 450 available vs 420 estimated = **30-point margin**

At first look, the project appears possible.

### But Real Risks Reduce the Margin
The raw margin is small because it does not fully absorb:
- part-time coordination overhead
- testing environment delays
- release rollback work
- production defect stabilization
- holiday or leave impact
- unknown complexity in service extraction

### Practical Conclusion
The timeline is **possible but tight**.  
It is only realistic if:
- scope stays controlled
- high-risk work is not delayed
- buffer is protected
- rework stays low
- production incidents are minimal

---

## Capacity Gap Risks

### Risk 1: Early Velocity Below Plan
The first few sprints may produce only 20-22 points, which reduces total throughput.

### Risk 2: Transactional Service Complexity
Order, Payment, and Inventory services may take longer than initial estimates.

### Risk 3: Test Environment Bottlenecks
Even if engineers finish coding, shared validation capacity can delay release readiness.

### Risk 4: Split-Team Overhead
Part-time engineers may reduce flow efficiency because of context switching.

---

## Mitigation Options

### Option 1: Keep Current Team and Protect Scope
**Approach:**  
Use strict prioritization, do not expand scope, and protect buffer.

**Impact:**  
Most cost-effective option, but requires disciplined delivery.

**Pros:**
- No extra budget needed
- Good for challenge constraints
- Encourages realistic planning

**Cons:**
- Very little room for extra work
- Sensitive to delays in critical path

**Recommendation:**  
Good baseline option, but needs active monitoring.

---

### Option 2: Add One Contractor or Internal Shared Engineer
**Approach:**  
Add temporary engineering support for 4-6 months, especially for platform or service extraction support.

**Impact:**  
Increase capacity by approximately 0.8 FTE and 6-8 points per sprint.

**Pros:**
- Improves schedule safety
- Reduces pressure on senior engineers
- Helps absorb delays

**Cons:**
- Extra cost
- Onboarding time required

**Recommendation:**  
Best option if leadership wants high confidence on timeline.

---

### Option 3: Reduce Scope
**Approach:**  
Move one lower-priority service, such as Reporting Service, to a later phase after deadline.

**Impact:**  
Reduce effort by about 25-35 points.

**Pros:**
- Protects core business migration
- Reduces final phase risk

**Cons:**
- Project scope no longer fully complete
- Requires stakeholder approval

**Recommendation:**  
Good fallback option if milestones start slipping.

---

### Option 4: Extend Timeline
**Approach:**  
Move final delivery beyond September.

**Impact:**  
Creates more schedule room.

**Pros:**
- Easier on team
- Lower delivery pressure

**Cons:**
- Risks overlap with Black Friday freeze
- Delays business value
- Weakens confidence

**Recommendation:**  
Not preferred unless major risks materialize.

---

## Recommended Capacity Strategy

### Primary Recommendation
Proceed with the plan using current team assumptions, but manage it with:
- **25-point target sprint velocity**
- phase-level buffer
- clear re-planning triggers
- early escalation if milestones slip

### Secondary Recommendation
If by Sprint 4 actual velocity is under plan, request:
- temporary support, or
- scope reduction for one lower-priority service

---

## Sprint-by-Sprint Capacity Plan

### Sprint 1-2: Foundation Setup
| Engineer | Focus | Points |
|----------|-------|--------|
| Tech Lead | Architecture, service boundaries, standards | 5 |
| Senior 1 | CI/CD and deployment pipeline | 6 |
| Senior 2 | Auth Service support | 3 |
| Senior 3 | Monitoring and alerting | 5 |
| Mid 1 | QA support, documentation, UI impact review | 3 |
| Mid 2 | Service template and tooling support | 2 |
| **Total** |  | **24** |

### Sprint 3-4: Auth + Platform Completion
| Engineer | Focus | Points |
|----------|-------|--------|
| Tech Lead | Reviews, rollout planning, runbooks | 5 |
| Senior 1 | Auth Service stabilization | 6 |
| Senior 2 | Traffic cutover support | 3 |
| Senior 3 | Dashboards and production readiness | 6 |
| Mid 1 | Regression validation | 3 |
| Mid 2 | Test automation support | 2 |
| **Total** |  | **25** |

### Sprint 5-8: User and Product Services
| Engineer | Focus | Points |
|----------|-------|--------|
| Tech Lead | Design reviews, dependency coordination | 5 |
| Senior 1 | Product Service | 7 |
| Senior 2 | User Service | 3 |
| Senior 3 | User/Product integration | 6 |
| Mid 1 | Frontend integration and testing | 3 |
| Mid 2 | Reporting data model prep | 2 |
| **Total** |  | **26** |

### Sprint 9-12: Order Service
| Engineer | Focus | Points |
|----------|-------|--------|
| Tech Lead | Transaction flow design, rollback planning | 5 |
| Senior 1 | Order Service core logic | 7 |
| Senior 2 | Order integration support | 3 |
| Senior 3 | Performance and observability | 6 |
| Mid 1 | UI/test coordination | 2 |
| Mid 2 | Reconciliation/report support | 2 |
| **Total** |  | **25** |

### Sprint 13-15: Payment + Inventory
| Engineer | Focus | Points |
|----------|-------|--------|
| Tech Lead | High-risk cutover oversight | 5 |
| Senior 1 | Inventory Service | 6 |
| Senior 2 | Payment Service | 3 |
| Senior 3 | Payment reliability and alerting | 6 |
| Mid 1 | Regression and support readiness | 3 |
| Mid 2 | Inventory/report support | 2 |
| **Total** |  | **25** |

### Sprint 16-18: Notification + Reporting + Final Stabilization
| Engineer | Focus | Points |
|----------|-------|--------|
| Tech Lead | Final cutover, stakeholder comms, risk review | 5 |
| Senior 1 | Reporting stabilization | 5 |
| Senior 2 | Notification support | 2 |
| Senior 3 | System-wide tuning | 5 |
| Mid 1 | Hypercare and support docs | 3 |
| Mid 2 | Reporting and cleanup | 2 |
| **Total** |  | **22** |

---

## Leave and Availability Considerations

| Factor | Impact |
|--------|--------|
| Two half-time engineers | Permanent reduction in throughput |
| Tech Lead non-coding duties | Reduced implementation capacity |
| Environment contention | Delivery blocked even when coding is done |
| Production incidents | Can consume sprint capacity unexpectedly |
| Final stabilization work | Lowers story-point output in last sprints |

---

## Capacity Monitoring Plan

### Weekly / Sprint Tracking
The following will be reviewed every sprint:
- planned vs actual velocity
- actual availability by engineer
- blocker days due to environment or dependencies
- review queue wait time
- carry-over work between sprints
- milestone health

### Core Metrics
| Metric | Target | Warning Trigger |
|--------|--------|-----------------|
| Sprint velocity | 25 points | Below 20 for 2 sprints |
| Carry-over work | <15% | Over 25% for 2 sprints |
| Review wait time | <2 days | Over 3 days average |
| Critical defect count | Downward trend | Increase after cutover |
| Environment blocked days | <2 days/sprint | More than 3 days |

---

## Triggers for Re-Planning

Re-planning is required if any of the below happen:

1. Actual velocity stays below 80% of plan for 2 consecutive sprints
2. Any critical milestone slips by more than 2 weeks
3. A production incident creates major rework
4. Testing environment becomes a sustained bottleneck
5. Scope increases without matching capacity increase

---

## Final Assessment

### Capacity Conclusion
The team can likely deliver this migration in 9 months, but the plan has **limited slack**.

### Key Truth
The biggest mistake would be planning based on **6 people** instead of **4.8 effective FTE**.

### Final Recommendation
Proceed with:
- realistic sprint targets
- strong phase buffers
- strict scope control
- early escalation when velocity drops
- optional temporary support if by Sprint 4 the trend is below plan

This is a manageable delivery plan, but it must be actively led and closely monitored.