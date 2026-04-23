# Project Risk Assessment
## Project Context

- **Project:** Monolith to Microservices Migration
- **Scope:** Decompose monolith into 8 microservices
- **Target Uptime:** 99.9% during migration
- **Deadline:** 9 months
- **Team:** 6 engineers
- **Constraints:**
  - Black Friday freeze in November
  - Two engineers are only available at 50%
  - Limited testing environment capacity

---

## Risk Register

### Risk 1: Data Consistency During Migration
**Category:** Technical  
**Probability:** High (4/5)  
**Impact:** Critical (5/5)  
**Risk Score:** 20 (Critical)

**Description:**  
During incremental migration, the monolith and new microservices may temporarily hold overlapping data responsibilities. If synchronization is not handled correctly, customer, order, inventory, or payment data may become inconsistent.

**Indicators:**
- Data mismatch between old and new systems
- Reconciliation failures
- Duplicate or missing records
- Customer complaints about incorrect orders or balances

**Mitigation Strategies:**
1. **Primary:** Use strangler pattern with clear domain boundaries
   - Owner: Tech Lead
   - Timeline: Before first production cutover
   - Cost: 2 weeks engineering effort

2. **Secondary:** Add reconciliation jobs and data validation reports
   - Owner: Senior Engineer 1
   - Timeline: Before each service go-live
   - Cost: 1 week per service

3. **Secondary:** Use feature flags and rollback routing
   - Owner: Senior Engineer 2
   - Timeline: Before each service release
   - Cost: 1 week shared effort

**Contingency Plan:**
1. Pause further migration activity
2. Route affected traffic back to the monolith
3. Run reconciliation scripts
4. Correct data discrepancies
5. Resume migration only after validation

---

### Risk 2: Production Downtime During Cutover
**Category:** Operational  
**Probability:** Medium (3/5)  
**Impact:** Critical (5/5)  
**Risk Score:** 15 (High)

**Description:**  
Incorrect routing, deployment failures, infrastructure issues, or service crashes during cutover could threaten the required 99.9% uptime.

**Indicators:**
- Increased 5xx errors
- Alerts from monitoring dashboards
- Failed health checks
- Sudden drop in successful transactions

**Mitigation Strategies:**
1. **Primary:** Blue-green or canary deployment for service cutovers
   - Owner: Tech Lead
   - Timeline: Phase 1
   - Cost: 2 weeks

2. **Secondary:** Define rollback runbooks for every production release
   - Owner: DevOps / Tech Lead
   - Timeline: Before first production migration
   - Cost: 3 days

3. **Secondary:** Add service health checks, readiness probes, and alerting
   - Owner: Senior Engineer 3
   - Timeline: Phase 1
   - Cost: 1 week

**Contingency Plan:**
1. Trigger rollback immediately
2. Route traffic to last stable version
3. Communicate incident to stakeholders
4. Perform root cause analysis before retry

---

### Risk 3: Team Knowledge Gaps in Microservices and Infrastructure
**Category:** Resource  
**Probability:** High (4/5)  
**Impact:** High (4/5)  
**Risk Score:** 16 (Critical)

**Description:**  
The team may have limited experience with service decomposition, distributed systems, observability, container orchestration, or deployment automation. This could slow delivery and increase defects.

**Indicators:**
- Frequent design rework
- Slow reviews and implementation
- Increased dependence on a few senior members
- Delays in infrastructure setup

**Mitigation Strategies:**
1. **Primary:** Run short architecture and platform workshops during Phase 1
   - Owner: Tech Lead
   - Timeline: Weeks 1-4
   - Cost: 4 half-day sessions

2. **Secondary:** Pair programming on first two services
   - Owner: Tech Lead + Seniors
   - Timeline: Weeks 3-10
   - Cost: Planned in sprint capacity

3. **Secondary:** Create service templates, standards, and checklists
   - Owner: Tech Lead
   - Timeline: Weeks 2-5
   - Cost: 1 week

**Contingency Plan:**
1. Reassign complex work to experienced engineers
2. Reduce parallel service extraction
3. Bring short-term external support if needed
4. Re-plan timeline based on actual velocity

---

### Risk 4: Third-Party Integration Failures
**Category:** Integration  
**Probability:** Medium (3/5)  
**Impact:** High (4/5)  
**Risk Score:** 12 (High)

**Description:**  
Some parts of the monolith may integrate with payment gateways, notifications, reporting tools, or external vendor APIs. These integrations may fail or behave differently after extraction into services.

**Indicators:**
- API timeout increase
- Failed webhooks
- Retry queue growth
- Error spikes after deployment

**Mitigation Strategies:**
1. **Primary:** Inventory all third-party integrations early
   - Owner: Tech Lead
   - Timeline: Weeks 1-3
   - Cost: 3 days

2. **Secondary:** Build contract tests and sandbox validation
   - Owner: Senior Engineer 1
   - Timeline: Before each integration service release
   - Cost: 1 week per major integration

3. **Secondary:** Add retry handling and circuit breaker patterns
   - Owner: Senior Engineer 2
   - Timeline: During service implementation
   - Cost: Shared effort

**Contingency Plan:**
1. Fall back to monolith-owned integration temporarily
2. Disable non-critical downstream calls
3. Notify support and product teams of degraded functionality
4. Patch and re-release after verification

---

### Risk 5: Performance Degradation After Service Extraction
**Category:** Technical  
**Probability:** Medium (3/5)  
**Impact:** High (4/5)  
**Risk Score:** 12 (High)

**Description:**  
Breaking the monolith into services introduces network calls, message passing, and additional infrastructure. Poorly designed boundaries or synchronous dependencies may increase latency.

**Indicators:**
- API latency increase
- Higher infrastructure resource usage
- Slow page loads
- Increased timeout rate

**Mitigation Strategies:**
1. **Primary:** Define service boundaries carefully to reduce chatty calls
   - Owner: Tech Lead
   - Timeline: Before implementation of each service
   - Cost: Included in design work

2. **Secondary:** Add performance baselines and load testing
   - Owner: Senior Engineer 3
   - Timeline: Before and after each major cutover
   - Cost: 1 week per phase

3. **Secondary:** Introduce caching and async communication where suitable
   - Owner: Senior Engineer 1
   - Timeline: During service build
   - Cost: Shared effort

**Contingency Plan:**
1. Route traffic back to monolith for affected flows
2. Optimize hotspots and remove unnecessary cross-service calls
3. Add caching or queue-based processing
4. Re-test before re-enabling traffic

---

### Risk 6: Limited Testing Environment Capacity
**Category:** Environment  
**Probability:** High (4/5)  
**Impact:** Medium (3/5)  
**Risk Score:** 12 (High)

**Description:**  
A limited shared testing environment may block parallel validation, integration testing, and performance testing, causing release delays.

**Indicators:**
- Teams waiting for environment access
- Conflicting deployments
- Test instability
- Late defect discovery

**Mitigation Strategies:**
1. **Primary:** Reserve environment windows and publish a test schedule
   - Owner: Tech Lead
   - Timeline: Start of Phase 2
   - Cost: Low

2. **Secondary:** Use lightweight ephemeral environments where possible
   - Owner: DevOps / Senior Engineer 3
   - Timeline: Phase 1-2
   - Cost: 1-2 weeks setup

3. **Secondary:** Prioritize automated test coverage for critical paths
   - Owner: All engineers
   - Timeline: Ongoing
   - Cost: Built into sprint work

**Contingency Plan:**
1. Reorder work to reduce environment contention
2. Move low-risk validation to lower environments or mocks
3. Delay non-critical releases
4. Escalate infrastructure constraint if timeline is affected

---

### Risk 7: Capacity Reduction Due to Part-Time Team Members
**Category:** Delivery  
**Probability:** High (4/5)  
**Impact:** High (4/5)  
**Risk Score:** 16 (Critical)

**Description:**  
Two team members are only available at 50%, which reduces effective team throughput and increases coordination overhead.

**Indicators:**
- Sprint spillovers
- Delayed code reviews
- Unfinished platform tasks
- Key milestones slipping

**Mitigation Strategies:**
1. **Primary:** Plan using actual FTE instead of headcount
   - Owner: Tech Lead
   - Timeline: Initial planning
   - Cost: None

2. **Secondary:** Assign part-time engineers to stable, well-bounded work
   - Owner: Tech Lead
   - Timeline: Throughout project
   - Cost: None

3. **Secondary:** Protect senior engineer time for architecture and reviews
   - Owner: Engineering Manager
   - Timeline: Ongoing
   - Cost: Management alignment

**Contingency Plan:**
1. De-scope lower priority services
2. Request temporary contractor or internal support
3. Extend non-critical milestones if needed
4. Reduce parallel migration streams

---

### Risk 8: Black Friday Freeze and Timeline Compression
**Category:** Schedule  
**Probability:** Medium (3/5)  
**Impact:** High (4/5)  
**Risk Score:** 12 (High)

**Description:**  
Although the planned deadline is before November, any material delay could push final cutover or stabilization into the Black Friday freeze window, where deployments are restricted.

**Indicators:**
- Milestones slipping by 2+ weeks
- Buffer being consumed too early
- Incomplete stabilization by end of Q3
- High unresolved defect count near final phase

**Mitigation Strategies:**
1. **Primary:** Finish production cutovers before the freeze window
   - Owner: Tech Lead
   - Timeline: By end of September
   - Cost: Included in plan

2. **Secondary:** Keep a dedicated stabilization buffer in the final phase
   - Owner: Tech Lead
   - Timeline: Built into schedule
   - Cost: 4 weeks project buffer

3. **Secondary:** Escalate early if 2 milestones slip
   - Owner: Tech Lead
   - Timeline: Ongoing
   - Cost: None

**Contingency Plan:**
1. Freeze new migrations before Black Friday
2. Run monolith and extracted services in stable hybrid mode
3. Move remaining migrations after freeze
4. Rebaseline plan and communicate impact

---

## Risk Matrix

| Probability \ Impact | Low (1-2) | Medium (3) | High (4) | Critical (5) |
|----------------------|-----------|------------|----------|--------------|
| **Very Likely (5)**  |           |            |          |              |
| **Likely (4)**       |           | Risk 6     | Risk 3, Risk 7 | Risk 1 |
| **Possible (3)**     |           |            | Risk 4, Risk 5, Risk 8 | Risk 2 |
| **Unlikely (2)**     |           |            |          |              |
| **Rare (1)**         |           |            |          |              |

---

## Risk Monitoring Plan

| Risk | Review Frequency | Owner | Escalation Trigger |
|------|------------------|-------|--------------------|
| Data consistency | Daily during cutovers | Tech Lead | Any reconciliation failure |
| Downtime during cutover | Per release + daily during release window | Tech Lead | SLA breach or sustained 5xx spike |
| Knowledge gaps | Weekly | Tech Lead / EM | Repeated rework or design bottlenecks |
| Third-party integrations | Per integration milestone | Senior Engineer 1 | External API failures or contract mismatch |
| Performance degradation | Weekly during active migration | Senior Engineer 3 | Latency or error budget breach |
| Test environment constraint | Twice weekly | Tech Lead | Blocked testing for more than 2 days |
| Capacity shortfall | Sprint review | Tech Lead / EM | Velocity below 80% target for 2 sprints |
| Freeze/timeline pressure | Weekly from Phase 3 onward | Tech Lead | Any 2-week milestone slip |

---

## Risk Response Approach

- **Critical risks** require immediate mitigation and active tracking
- **High risks** require named owners and mitigation actions in the plan
- **Medium risks** are monitored with prepared response actions
- **Low risks** are documented and reviewed periodically

---

## Summary

- **Critical Risks:** 3
- **High Risks:** 5
- **Medium Risks:** 0
- **Total Risks Logged:** 8
- **Highest Priority Areas:**
  - Data consistency
  - Team knowledge gaps
  - Effective capacity
  - Uptime during cutover

## Overall Assessment

This migration is feasible within 9 months, but only if the team:
- uses realistic capacity assumptions
- starts platform work early
- limits parallel cutovers
- keeps strong rollback and monitoring in place
- protects buffer time for stabilization

The biggest success factor is not just building services, but controlling operational risk while keeping the business running safely.