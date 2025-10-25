# SRE Scenario Questions - Interview Answers

## Scenario 1: Latency increased by 30% after a new deployment. How do you triage and mitigate?

**ANSWER (75 seconds):**

*"First, I'd confirm the correlation - check deployment timeline against latency metrics in Grafana. If they align, that's strong evidence the deployment caused it.*

*Immediate triage: Is this violating SLO? Are users impacted? If yes, I'd initiate rollback immediately while investigating - restore service first, understand root cause later. If not yet violating SLO but trending that way, I'd proceed with investigation but prepare rollback.*

*For investigation, I'd use distributed tracing to see where the 30% extra latency is coming from - database, external API, new code path? Check for new N+1 queries, missing indexes, or inefficient algorithms in the deployment. Look at resource utilization - did CPU or memory spike? Check application logs for new errors or warnings.*

*Parallel actions: isolate the change using canary or feature flags if possible, reduce blast radius to smaller percentage of traffic. Monitor error budget consumption - if burning too fast, rollback is mandatory.*

*Once identified, quick fix options: if database query issue, add index or optimize query. If external API slow, add timeout and fallback. If algorithm inefficiency, rollback and fix properly. Document in incident log.*

*After mitigation, full postmortem: why didn't we catch this in staging? Add performance testing to CI/CD. Why no gradual rollout? Implement better deployment strategy."*

**SYSTEMATIC TRIAGE PROCESS:**

**Phase 1: Immediate Assessment (0-5 minutes)**
```
1. Confirm Correlation
   ├─ Check deployment time: 10:00 AM
   ├─ Check latency spike: 10:05 AM
   └─ Strong correlation → likely cause

2. Assess Impact
   ├─ Current P95 latency: 650ms (was 500ms)
   ├─ SLO: P95 < 500ms
   ├─ ERROR: Violating SLO ❌
   └─ Decision: PREPARE FOR ROLLBACK

3. Check Blast Radius
   ├─ 100% of traffic on new version
   ├─ Error rate: Normal (no increase)
   ├─ But latency affecting all users
   └─ High urgency
```

**Phase 2: Quick Investigation (5-15 minutes)**
```
4. Distributed Tracing Analysis
   Request Timeline (P95):
   ├─ API Gateway: 50ms (unchanged)
   ├─ Auth Service: 80ms (unchanged)
   ├─ Business Logic: 120ms (+80ms) ← PROBLEM!
   ├─ Database Query: 300ms (+100ms) ← PROBLEM!
   └─ Response: 100ms (unchanged)

5. Identify Root Cause
   └─ Database: New query pattern in deployment
      ├─ EXPLAIN shows table scan (no index)
      ├─ New feature added user filtering
      └─ Missing index on users.preferences column

6. Resource Check
   ├─ CPU: 65% (unchanged)
   ├─ Memory: 70% (unchanged)
   ├─ Database connections: Normal
   └─ Not a resource exhaustion issue
```

**Phase 3: Decision & Action (15-20 minutes)**
```
7. Evaluate Options
   
   Option A: Rollback (Safe, Fast)
   ├─ Pros: Immediate restoration (5 min)
   ├─ Cons: Lose new feature
   └─ Time to restore: 5 minutes

   Option B: Quick Fix (Risky, Fast)
   ├─ Add database index
   ├─ Pros: Keep new feature
   ├─ Cons: Might not fully solve it
   └─ Time to implement: 10 minutes

   Option C: Partial Rollback (Balanced)
   ├─ Use feature flag to disable new filtering
   ├─ Pros: Keep most of deployment
   ├─ Cons: Feature unavailable
   └─ Time to implement: 2 minutes

8. Decision: Option C (Feature Flag)
   ├─ Disable new feature via flag
   ├─ Latency returns to normal
   ├─ Fix index issue properly
   └─ Re-enable after testing
```

**Phase 4: Resolution & Follow-up**
```
9. Immediate Fix
   10:20 AM: Feature flag disabled
   10:22 AM: Latency back to P95 = 500ms
   10:25 AM: Verify metrics stable

10. Proper Fix (Next Day)
   ├─ Add composite index on users.preferences
   ├─ Test in staging with production load
   ├─ Verify P95 < 450ms with new feature
   ├─ Deploy during low-traffic window
   └─ Re-enable feature flag

11. Postmortem Actions
   ├─ Why missed in staging?
   │  └─ Add: Load testing with production data volume
   ├─ Why no gradual rollout?
   │  └─ Add: Mandatory canary for backend changes
   ├─ Why no database review?
   │  └─ Add: DBA review for schema/query changes
   └─ Why no performance regression test?
      └─ Add: Automated performance tests in CI
```

**KEY DECISION FACTORS:**

| Factor | Rollback | Quick Fix | Feature Flag |
|--------|----------|-----------|--------------|
| Time to restore | 5 min | 10 min | 2 min |
| Risk level | Low | Medium | Low |
| Feature impact | Lost | Kept | Temporarily lost |
| **Best when:** | SLO violated badly | Near SLO limit | SLO violated slightly |

**COMMUNICATION DURING INCIDENT:**
```
10:15 AM: "Investigating 30% latency increase post-deployment"
10:20 AM: "Root cause identified: missing database index. 
           Disabling new feature via flag to restore performance"
10:25 AM: "Latency restored to normal. Working on proper fix"
11:00 AM: "Incident resolved. Postmortem scheduled for tomorrow"
```

---

## Scenario 2: Error budget for the quarter is exhausted — what actions would you take?

**ANSWER (60 seconds):**

*"Error budget exhausted means we've used all our allowed unreliability for the quarter - we must shift focus entirely to reliability until we rebuild the budget.*

*Immediate actions: freeze all feature deployments. Only emergency fixes and reliability improvements allowed. Communicate this clearly to stakeholders - explain we're out of budget and must prioritize stability. This isn't punishment, it's the policy we agreed to.*

*Analyze what consumed the budget: review incidents from the quarter, identify patterns. Was it one big outage or death by a thousand cuts? Which services contributed most? This tells us where to focus.*

*Create reliability sprint: prioritize fixing the biggest contributors. Add monitoring for gaps we found, improve runbooks for common issues, add automated remediation, implement missing alerting, reduce manual toil that causes errors. Focus on preventing the incidents that burned our budget.*

*Track recovery: monitor error budget daily. As reliability improves and we have incident-free days, budget regenerates. Once we've rebuilt 50% buffer, we can cautiously resume feature work with stricter testing and gradual rollouts.*

*This is error budgets working as designed - forcing hard conversations about reliability versus velocity based on data, not opinions."*

**ERROR BUDGET EXHAUSTED RESPONSE:**

**Understanding the Situation:**
```
Error Budget Analysis:
├─ SLO: 99.9% availability
├─ Error Budget: 0.1% = 43.2 minutes/month
├─ Q1 Budget: 129.6 minutes (3 months)
├─ Consumed: 135 minutes
├─ Status: EXHAUSTED (-5.4 minutes) ❌

How Was It Spent?
├─ Incident 1 (Jan 15): Database failover - 45 min
├─ Incident 2 (Feb 3): Deployment bug - 35 min
├─ Incident 3 (Feb 28): Cache failure - 25 min
├─ Incident 4 (Mar 10): Network issue - 15 min
└─ Multiple small incidents: 15 min
```

**Immediate Actions (Day 1):**
```
1. Feature Freeze
   ├─ Stop all non-critical deployments
   ├─ No new features until budget recovers
   ├─ Only allowed: Security fixes, reliability work
   └─ Communicate to all teams

2. Stakeholder Communication
   Email to Leadership:
   "Our service has exhausted its Q1 error budget. Per 
   our SLO policy, we're implementing a feature freeze 
   to focus on reliability improvements. We had 4 major 
   incidents this quarter totaling 135 minutes of downtime 
   vs our 129.6 minute budget.
   
   Actions:
   - Feature freeze effective immediately
   - Dedicated reliability sprint next 2 weeks
   - Root cause fixes for all major incidents
   - Budget recovery estimated: 4-6 weeks
   
   This is our agreed policy working as designed."

3. Team Alignment
   ├─ Emergency all-hands meeting
   ├─ Explain error budget concept
   ├─ Review incidents that consumed budget
   ├─ Plan reliability sprint
   └─ Set clear recovery goals
```

**Analysis Phase (Days 2-3):**
```
4. Incident Pattern Analysis
   
   Root Causes:
   ├─ Database issues: 45 min (33% of budget)
   │  └─ Poor failover testing
   ├─ Deployment bugs: 35 min (26%)
   │  └─ Insufficient testing, no canary
   ├─ Infrastructure: 40 min (30%)
   │  └─ Cache, network issues
   └─ Multiple small: 15 min (11%)
      └─ Alerting gaps, manual errors

   Contributing Factors:
   ├─ Rushed deployments (3 incidents)
   ├─ Inadequate testing (2 incidents)
   ├─ Missing monitoring (2 incidents)
   ├─ Manual processes (1 incident)
   └─ Insufficient redundancy (1 incident)

5. Prioritization Matrix
   High Impact Actions:
   ├─ Implement canary deployments (prevents 60 min)
   ├─ Improve database failover (prevents 45 min)
   ├─ Add pre-deployment testing (prevents 35 min)
   └─ Automated cache failover (prevents 25 min)
```

**Reliability Sprint (Weeks 1-2):**
```
6. Sprint Planning
   
   Week 1 Focus:
   ├─ Fix database failover procedure
   │  ├─ Automated testing of failover
   │  ├─ Improved monitoring
   │  └─ Updated runbooks
   ├─ Implement canary deployments
   │  ├─ 5% → 25% → 50% → 100%
   │  └─ Automated rollback on errors
   └─ Add missing monitoring
      ├─ Cache health metrics
      ├─ Database replication lag
      └─ Network latency tracking

   Week 2 Focus:
   ├─ Enhance testing in CI/CD
   │  ├─ Integration test suite
   │  ├─ Performance regression tests
   │  └─ Load testing automation
   ├─ Implement auto-remediation
   │  ├─ Cache failover automation
   │  ├─ Stuck process detection/restart
   │  └─ Disk cleanup automation
   └─ Update all runbooks
      └─ Test each runbook procedure

7. Progress Tracking
   Daily Standup Focus:
   ├─ What reliability work completed?
   ├─ Error budget regeneration rate
   ├─ Blockers to reliability work
   └─ Risk assessment for any changes
```

**Budget Recovery Tracking:**
```
8. Monitor Budget Regeneration
   
   Week 1: 
   ├─ Incident-free days: 5/7
   ├─ Small incident: 3 minutes
   ├─ Budget regenerated: +40.8 min
   ├─ Current status: +35.4 min (27% of quarterly)
   
   Week 2:
   ├─ Incident-free days: 7/7
   ├─ Budget regenerated: +43.2 min
   ├─ Current status: +78.6 min (61% of quarterly)
   
   Week 3:
   ├─ Incident-free days: 7/7
   ├─ Budget regenerated: +43.2 min
   ├─ Current status: +121.8 min (94% of quarterly)
   
   Week 4:
   ├─ Incident-free days: 6/7
   ├─ Small incident: 5 minutes
   ├─ Budget regenerated: +38.2 min
   ├─ Current status: +160 min (123% of quarterly) ✅

9. Resume Feature Work
   Conditions Met:
   ✅ Budget > 50% of quarterly (64.8 min buffer)
   ✅ All major incident fixes deployed
   ✅ Automated testing in place
   ✅ Canary deployment operational
   ✅ Monitoring gaps filled
   
   Gradual Resume:
   ├─ Week 5: Low-risk features only
   ├─ Week 6: Normal feature velocity
   └─ Ongoing: Stricter deployment standards
```

**New Policies to Prevent Recurrence:**
```
10. Enhanced Deployment Standards
    
    Before Any Production Deployment:
    ✅ Full test suite passes (unit + integration)
    ✅ Performance regression test passes
    ✅ Security scan clean
    ✅ Load tested in staging
    ✅ Runbook updated
    ✅ Rollback plan documented
    ✅ Deploy during business hours (not Friday/late night)
    ✅ Canary deployment (mandatory for backend)
    ✅ SRE approval for high-risk changes

11. Proactive Monitoring
    ├─ Error budget burn rate alerts
    ├─ Weekly error budget review
    ├─ Monthly reliability metrics review
    └─ Predictive alerts (trending toward issues)

12. Continuous Improvement
    ├─ Quarterly chaos engineering exercises
    ├─ Monthly DR testing
    ├─ Biweekly reliability working group
    └─ Annual SLO review and adjustment
```

**Communication Throughout:**
```
Week 1 Update:
"Reliability sprint in progress. Database failover 
improvements complete and tested. Canary deployment 
framework 60% complete. No new incidents this week. 
Error budget regenerating: +40.8 min."

Week 2 Update:
"Canary deployments operational. All monitoring gaps 
filled. Two weeks incident-free. Budget at 61% of 
quarterly allocation. On track for feature work 
resumption in 2 weeks."

Week 4 Update:
"Error budget restored to 123% of quarterly allocation. 
All reliability improvements complete and validated. 
Resuming feature work with enhanced deployment standards. 
Thank you for supporting the reliability sprint."
```

**Key Principles:**
- ✅ Error budget policy is enforced strictly
- ✅ Focus shifts entirely to reliability when exhausted
- ✅ Use data to identify highest-impact improvements
- ✅ Track budget recovery transparently
- ✅ Resume features only when budget restored
- ✅ Implement preventive measures
- ✅ Communicate clearly with stakeholders

**This is NOT punishment** - it's the policy working as designed to balance velocity and reliability through data-driven decisions.

---

## Scenario 3: How would you design a multi-region failover strategy for a stateless web service?

**ANSWER (75 seconds):**

*"For a stateless web service, multi-region failover is straightforward since there's no data consistency issues to worry about.*

*Architecture: deploy the service to at least two geographic regions - say US-East and US-West. Both regions are active-active, serving traffic simultaneously using DNS-based load balancing with health checks. Route53 or similar routes users to the closest healthy region for latency optimization.*

*Each region is independently capable of handling 100% of traffic, so we size for N+1 redundancy - if one region fails, the other handles all load. Within each region, deploy across 3 availability zones with auto-scaling behind load balancers.*

*Health checks at multiple levels: Route53 checks regional endpoints every 30 seconds. If a region fails health checks, DNS automatically routes all traffic to the healthy region. Recovery is automatic when the failed region comes back online.*

*For deployment safety, use rolling updates within regions but stagger regional deployments - deploy to one region, monitor for 30 minutes, then deploy to the second. This way a bad deployment only affects one region initially.*

*Monitoring is key: track request routing by region, error rates by region, and cross-region latency. Alert if one region is degraded or if cross-region traffic patterns are abnormal."*

**MULTI-REGION FAILOVER ARCHITECTURE:**

**High-Level Design:**
```
                    [Users Worldwide]
                           ↓
              [Global DNS - Route53/CloudDNS]
                 (Latency/Geoproximity Routing)
                    /              \
                   /                \
      [US-EAST-1 Region]      [US-WEST-2 Region]
      (Active - 50% traffic)  (Active - 50% traffic)
            ↓                        ↓
    [Regional Health Check]  [Regional Health Check]
    (Every 30 seconds)       (Every 30 seconds)
            ↓                        ↓
    [Application Load Balancer] [Application Load Balancer]
            ↓                        ↓
    [Auto-Scaling Groups]      [Auto-Scaling Groups]
    ├─ AZ-1a: 2-10 instances   ├─ AZ-1a: 2-10 instances
    ├─ AZ-1b: 2-10 instances   ├─ AZ-1b: 2-10 instances
    └─ AZ-1c: 2-10 instances   └─ AZ-1c: 2-10 instances
```

**DNS-Based Failover Configuration:**
```
Route53 Health Checks:
├─ Primary: US-East-1
│  ├─ Endpoint: https://api.example.com/health
│  ├─ Check interval: 30 seconds
│  ├─ Failure threshold: 3 consecutive failures
│  ├─ Regions: us-east-1a, us-east-1b, us-east-1c
│  └─ String matching: "OK" in response
│
└─ Secondary: US-West-2
   ├─ Endpoint: https://api-west.example.com/health
   ├─ Check interval: 30 seconds
   ├─ Failure threshold: 3 consecutive failures
   ├─ Regions: us-west-2a, us-west-2b, us-west-2c
   └─ String matching: "OK" in response

Routing Policy:
├─ Normal Operation: Geoproximity routing
│  ├─ US users → closest region (lower latency)
│  ├─ EU users → EU region (if exists) or US-East
│  └─ APAC users → US-West (closer)
│
└─ Failure Scenario:
   ├─ US-East fails health check
   ├─ DNS TTL: 60 seconds (fast failover)
   ├─ All traffic routed to US-West
   └─ Automatic return when US-East healthy
```

**Regional Architecture Details:**
```
Each Region Contains:

┌─────────────────────────────────────┐
│  REGION: US-East-1                  │
├─────────────────────────────────────┤
│  CloudFront CDN (Static Assets)     │
│         ↓                            │
│  Application Load Balancer           │
│    - Health checks: /health         │
│    - Drain time: 300 seconds        │
│         ↓                            │
│  Auto-Scaling Groups                │
│  ├─ Min: 6 (2 per AZ)               │
│  ├─ Desired: Auto-scaled            │
│  ├─ Max: 30 (10 per AZ)             │
│  └─ Scale on: CPU > 70%, Requests   │
│         ↓                            │
│  Container Service                  │
│  ├─ Docker images (same version)    │
│  ├─ Config via Parameter Store      │
│  └─ Secrets via Secrets Manager     │
│         ↓                            │
│  Shared Services (Regional)         │
│  ├─ Redis Cache (Multi-AZ)          │
│  └─ ElasticSearch (Multi-AZ)        │
│         ↓                            │
│  Global Services (Cross-Region)     │
│  ├─ DynamoDB Global Tables          │
│  ├─ S3 Cross-Region Replication     │
│  └─ RDS Read Replica (if needed)    │
└─────────────────────────────────────┘

Capacity Planning:
- Each region sized for 100% of global traffic
- N+1 redundancy (lose 1 region, continue)
- Tested monthly with regional failover drills
```

**Health Check Implementation:**
```python
# Application health endpoint
@app.route('/health')
def health_check():
    checks = {
        'status': 'healthy',
        'region': 'us-east-1',
        'timestamp': datetime.utcnow().isoformat(),
        'checks': {}
    }
    
    # Check critical dependencies
    try:
        # Redis health
        redis_client.ping()
        checks['checks']['redis'] = 'healthy'
    except:
        checks['checks']['redis'] = 'unhealthy'
        checks['status'] = 'unhealthy'
    
    try:
        # Database connectivity
        db.execute('SELECT 1')
        checks['checks']['database'] = 'healthy'
    except:
        checks['checks']['database'] = 'unhealthy'
        checks['status'] = 'unhealthy'
    
    # Return appropriate status code
    if checks['status'] == 'healthy':
        return jsonify(checks), 200
    else:
        return jsonify(checks), 503

# Deep health check for internal monitoring
@app.route('/health/deep')
def deep_health_check():
    # More comprehensive checks
    # - Disk space
    # - Memory available
    # - Dependent service health
    # - Recent error rates
    # Used for internal alerting, not DNS failover
    pass
```

**Failover Scenarios:**

**Scenario 1: Entire Region Failure**
```
Event: AWS US-East-1 region outage
Timeline:
├─ T+0:00 - Region becomes unavailable
├─ T+0:30 - First health check fails
├─ T+1:00 - Second health check fails
├─ T+1:30 - Third health check fails
├─ T+2:00 - DNS marks region unhealthy
├─ T+2:00 - New requests route to US-West only
├─ T+3:00 - DNS caches expire (60s TTL)
├─ T+3:00 - 100% traffic on US-West
└─ Impact: 2-3 minutes of degraded service

User Experience:
- Some requests timeout/fail (2-3 minutes)
- Then all requests route to US-West
- Slightly higher latency for East coast users
- Service remains available

Automatic Recovery:
- US-East comes back online
- Health checks pass
- DNS marks region healthy again
- Traffic gradually returns (latency-based routing)
```

**Scenario 2: Partial Region Degradation**
```
Event: US-East-1 experiencing high latency
Timeline:
├─ T+0:00 - Latency increases to 2 seconds
├─ T+0:00 - Health checks still pass (200 OK)
├─ T+0:00 - But elevated error rates detected
├─ T+1:00 - Internal monitoring alerts
├─ T+2:00 - Manual decision to drain region
├─ T+2:00 - Update health endpoint to return 503
├─ T+2:30 - DNS health checks fail
├─ T+5:00 - Traffic migrated to US-West
└─ Investigation proceeds without user impact
```

**Scenario 3: Bad Deployment**
```
Event: Deployment with bug to US-East-1
Timeline:
├─ T+0:00 - Deploy to US-East-1 (canary)
├─ T+0:05 - Error rate increases to 5%
├─ T+0:05 - Automatic rollback triggered
├─ T+0:08 - Previous version restored
├─ T+0:10 - Error rate returns to normal
└─ Impact: 5 minutes, only US-East-1 affected

Note: US-West still on old version (staged deployment)
Bad deployment doesn't affect both regions
```

**Deployment Strategy (Safe Multi-Region):**
```
Regional Deployment Order:

Step 1: Deploy to US-East-1 (Primary)
├─ Canary: 5% of US-East traffic
├─ Monitor: 15 minutes
├─ Progressive: 25%, 50%, 100%
└─ Time: ~1 hour

Step 2: Soak Period
├─ Monitor US-East for 30-60 minutes
├─ Check error rates, latency, resource usage
└─ Verify no regressions

Step 3: Deploy to US-West-2 (Secondary)
├─ Same canary process
├─ Monitor: 15 minutes per stage
└─ Time: ~1 hour

Total Deployment Time: 2.5-3 hours
Blast Radius: Limited to one region max
```

**Monitoring & Alerting:**
```
Key Metrics:

Per Region:
├─ Request rate (rps)
├─ Error rate (%)
├─ P95/P99 latency
├─ CPU/Memory utilization
└─ Health check status

Cross-Region:
├─ Traffic distribution (should be ~50/50)
├─ Cross-region latency
├─ Failover events
└─ DNS query patterns

Alerts:
├─ Region health check failing
├─ Unbalanced traffic (>70% to one region)
├─ Cross-region latency spike
├─ Auto-scaling hitting limits
└─ Multiple AZs down in one region
```

**Testing Strategy:**
```
Monthly Failover Drills:

Test 1: Graceful Failover
├─ Mark US-East health endpoint unhealthy
├─ Verify traffic shifts to US-West
├─ Verify no errors during transition
├─ Restore US-East, verify traffic rebalances
└─ Duration: 30 minutes

Test 2: Regional Deployment
├─ Deploy test version to one region
├─ Verify traffic continues during deploy
├─ Verify canary rollout works
└─ Duration: 2 hours

Test 3: Disaster Simulation
├─ Terminate all instances in one region
├─ Verify auto-scaling recovers
├─ Measure time to recovery
└─ Duration: 1 hour

Chaos Engineering:
├─ Random instance termination
├─ Network latency injection
├─ Partial AZ failures
└─ Continuous (automated)
```

**Cost Optimization:**
```
Cost Considerations:
├─ Running 2x capacity (both regions at 100%)
├─ But provides:
│  ├─ Zero-downtime deployments
│  ├─ Regional disaster recovery
│  ├─ Lower latency globally
│  └─ Higher availability

Optimization Strategies:
├─ Use auto-scaling (only pay for actual usage)
├─ Spot instances for non-critical workloads
├─ Right-size instances based on actual usage
└─ Reserved instances for baseline capacity
```

**Best Practices Summary:**
- ✅ Active-active for zero-downtime failover
- ✅ Each region handles 100% capacity (N+1)
- ✅ DNS-based routing with health checks
- ✅ Short DNS TTL (60s) for fast failover
- ✅ Multi-AZ within each region
- ✅ Staged deployments (one region at a time)
- ✅ Comprehensive health checks
- ✅ Automated failover and recovery
- ✅ Regular failover testing
- ✅ Monitoring at all levels

**Expected SLO Achievement:**
- Single region failure: 99.99% availability
- With proper implementation: 99.995%+ achievable
- RTO (Recovery Time Objective): 2-3 minutes
- RPO (Recovery Point Objective): 0 (stateless)

---

## Interview Tips for Scenario Questions

### What Interviewers Assess:
- **Systematic thinking** (not random troubleshooting)
- **Prioritization** (what to do first)
- **Communication** (keeping stakeholders informed)
- **Trade-offs** (understanding pros/cons of options)
- **Learning** (improving after incidents)

### Strong Answer Structure:
1. **Clarify** the situation (ask questions if needed)
2. **Assess** impact and urgency
3. **Triage** systematically (not randomly)
4. **Decide** on action with reasoning
5. **Execute** with monitoring
6. **Follow-up** with improvements

### Good Phrases to Use:
- "First, I'd confirm..."
- "My immediate priority would be..."
- "I'd check metrics to see..."
- "The trade-off here is..."
- "For long-term prevention..."
- "I'd communicate to stakeholders that..."

### Avoid These Responses:
- ❌ "I'd just rollback" (without investigation)
- ❌ "I'd SSH in and check" (not scalable)
- ❌ "I'd panic" (not helpful!)
- ❌ Jumping to solutions without assessment
- ❌ Ignoring user impact
- ❌ Not mentioning communication

### Demonstrate These Skills:
- ✅ Methodical troubleshooting
- ✅ Using data/metrics to guide decisions
- ✅ Considering multiple options
- ✅ Prioritizing user impact
- ✅ Clear communication
- ✅ Learning from incidents
- ✅ Thinking about prevention

### Practice Scenarios:
Prepare answers for these common scenarios:
1. Service degradation after deployment
2. Database running out of space
3. Traffic spike (10x normal)
4. Security vulnerability discovered
5. Third-party API outage
6. Network partition between services
7. Memory leak causing OOM kills
8. Certificate expiration
9. DDoS attack
10. Data corruption detected

### Time Management:
- **1 minute**: Clarify and assess
- **2-3 minutes**: Explain approach systematically
- **1 minute**: Follow-up and learnings
- **Total**: 4-5 minutes max per scenario

Remember: There's rarely one "right" answer. Show your thinking process, consider trade-offs, and explain your reasoning. The journey matters more than the destination!