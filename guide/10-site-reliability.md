# 10 — Site Reliability Engineering

> "Hope is not a strategy."  
> — Google SRE Handbook

## The Mental Model

Site Reliability Engineering answers the fundamental tension in software: **developers want to ship fast, operations want stability.** SRE resolves this by making reliability a *measurable, tradeable resource.*

The core insight: **100% reliability is the wrong target.** Users can't tell the difference between 99.99% and 100% uptime — but the engineering cost between them is astronomical. Instead, you set a reliability *budget* and spend it deliberately on velocity.

## The SLI → SLO → SLA Chain

These three concepts form the foundation:

**SLI (Service Level Indicator):** A measurement of your service's behavior.
*"What are we measuring?"*

```
Examples:
- Request latency (p99 of successful requests)
- Error rate (% of requests returning 5xx)
- Throughput (successful requests per second)
- Availability (% of minutes the service was reachable)
```

**SLO (Service Level Objective):** A target value for an SLI.
*"How good should it be?"*

```
Examples:
- p99 latency < 300ms
- Error rate < 0.1%
- Availability > 99.9% (8.76 hours downtime per year)
```

**SLA (Service Level Agreement):** A contract with consequences for missing SLOs.
*"What happens if we fail?"*

```
Examples:
- If availability drops below 99.9%, customers get service credits
- This is a business agreement, not a technical one
```

**Critical insight:** Your SLO should be **stricter than your SLA.** If your SLA promises 99.9%, your SLO should target 99.95%. The gap is your safety margin.

## Why It Matters

Without SLOs:
- "Is the system reliable enough?" becomes an opinion fight
- Every incident is either "the sky is falling" or "it's fine"
- Teams optimize for things users don't care about
- Deployments feel risky because there's no framework for acceptable risk

With SLOs:
- Reliability is a number, not a feeling
- You know exactly how much risk budget you have left
- Deployments are data-driven: "We have 45 minutes of error budget remaining this month"
- Trade-offs become explicit: "Shipping this feature burns 2 hours of error budget"

## Patterns

### Pattern 1: Error Budgets

```
SLO: 99.9% availability
Monthly budget: 0.1% = 43.2 minutes of allowed downtime

Week 1: 2 minutes downtime (budget remaining: 41.2 min)
Week 2: 0 minutes (budget remaining: 41.2 min)
Week 3: 15 minutes from a bad deploy (budget remaining: 26.2 min)
Week 4: Budget is healthy → safe to keep shipping

vs.

Week 3: 40 minutes from a bad deploy (budget remaining: 1.2 min)
Week 4: FREEZE → focus on reliability, no new features
```

Error budgets make the cost of unreliability concrete. When the budget is spent, velocity stops. This creates a natural incentive for both developers (write reliable code) and management (don't force risky shortcuts).

### Pattern 2: Choosing the Right SLIs

Not everything matters equally. Choose SLIs based on **user experience**:

```
Good SLIs (user-facing):
✅ "Can users load the dashboard in < 2 seconds?"
✅ "Do API calls succeed without errors?"
✅ "Can users complete a purchase end-to-end?"

Bad SLIs (infrastructure-focused):
❌ "Is CPU below 80%?" (users don't care about your CPU)
❌ "Is the pod running?" (a running pod can still serve errors)
❌ "Is disk usage below 70%?" (operational concern, not user concern)
```

### Pattern 3: Meaningful SLO Targets

```
Availability  | Annual Downtime | Monthly Downtime
99%           | 3.65 days       | 7.3 hours
99.9%         | 8.76 hours      | 43.2 minutes
99.95%        | 4.38 hours      | 21.6 minutes
99.99%        | 52.6 minutes    | 4.32 minutes
99.999%       | 5.26 minutes    | 25.9 seconds

Each additional "9" roughly 10x the engineering cost.
Choose based on user impact, not ego.
```

### Pattern 4: Incident Response Framework

```
Severity Levels:
  SEV1: Revenue-impacting, user-facing outage → All hands, 15-min updates
  SEV2: Degraded service, workaround exists → On-call + backup, 30-min updates
  SEV3: Minor issue, limited impact → On-call addresses during business hours
  SEV4: Cosmetic / non-urgent → Ticket, normal sprint

For each incident:
  1. Detect (observability → alerting)
  2. Triage (severity classification)
  3. Mitigate (stop the bleeding — rollback, scale, failover)
  4. Resolve (fix the root cause)
  5. Review (blameless postmortem within 48 hours)
```

### Pattern 5: Blameless Postmortems

```markdown
## Incident: Order Processing Failure
**Date:** 2026-01-15  
**Duration:** 37 minutes  
**Impact:** ~2,400 orders failed to process  
**Error Budget Impact:** 37 of 43.2 minutes consumed  

### Timeline
- 14:02 — Deploy v2.3.1 begins rolling out
- 14:08 — Error rate exceeds 5% threshold, alert fires
- 14:11 — On-call acknowledges, begins investigation
- 14:18 — Root cause identified: new validation rejects valid orders
- 14:22 — Rollback initiated
- 14:27 — Rollback complete, errors return to baseline
- 14:39 — All queued orders reprocessed successfully

### Root Cause
New input validation in v2.3.1 rejected order amounts with
more than 2 decimal places. ~12% of orders have 3+ decimal
places due to currency conversion.

### What Went Well
- Alert fired within 6 minutes
- Rollback process worked smoothly

### What Went Wrong  
- No test cases for currency-converted amounts
- Staging environment didn't have realistic order data

### Action Items
- [ ] Add test cases for currency edge cases (owner: team)
- [ ] Seed staging with production-like data samples (owner: platform)
- [ ] Add pre-deploy canary that processes sample orders (owner: team)
```

**Key principle:** Postmortems blame processes, not people. "The deploy process didn't catch this" — not "Alice broke production."

## Anti-Patterns

### ❌ Targeting 100% Availability

```
100% availability means:
- Zero deploys (deploys risk downtime)
- Zero changes (changes risk bugs)
- Zero progress (progress requires change)
If you're not failing occasionally, you're not moving fast enough.
```

### ❌ Heroics Over Process

```
"Bob stayed up all night and fixed it!"
Translation: Your system requires human sacrifice to function.
Fix the process. Don't celebrate burnout.
```

### ❌ Alerting Without SLOs

```
200 alerts → 50 are noise → team ignores alerts → real incident missed
Start with SLOs. Alert when error budget burn rate is unsustainable.
One meaningful alert beats fifty noisy ones.
```

## Exercises

### Exercise 1: Define Your SLOs
For your most important service, define 2-3 SLIs and set SLO targets. What data do you need to measure them? Can you measure them today?

### Exercise 2: Error Budget Calculation
Calculate your error budget for last month. How much did you actually use? Would you have been in budget freeze? Does your team even know?

### Exercise 3: Postmortem Practice
Write a blameless postmortem for your last incident (even a small one). Share it with the team. Does everyone agree on root cause and action items?

---

**Key takeaway:** Reliability is not a virtue — it's a resource. Measure it, budget it, and spend it deliberately. The goal isn't to never fail. It's to fail within your budget while shipping as fast as possible.

## References

1. Beyer, B. et al. (2016). *Site Reliability Engineering*. O'Reilly / Google. [Free Online](https://sre.google/sre-book/table-of-contents/).
2. Google. "Service Level Objectives." [SRE Book Ch. 4](https://landing.google.com/sre/book/chapters/service-level-objectives.html).
3. Fong-Jones, L. & Vargo, S. "SLIs, SLOs, SLAs, oh my!" [Cloud Next Talk](https://www.youtube.com/watch?v=tEylFyxbDLE).
4. Bryant Butow, T. "Site Reliability Engineering for Kubernetes." [Blog](https://tammybutow.medium.com/site-reliability-engineering-for-kubernetes-b52877c70fb7).
5. Sanabria, M. "Introduction to Terraform - A Practical Approach." [YouTube](https://www.youtube.com/watch?v=H0EQR3LGRz0).

---

← [Prev: Kubernetes Fundamentals](09-kubernetes-fundamentals.md) | [Table of Contents](../README.md)
