# Reliability & System Design Questions - Interview Answers

## 1. What are the key SLOs, SLIs, and SLAs in your current environment? How do you measure them?

**ANSWER (75 seconds):**

*"For our VM provisioning service: Our SLI is the actual measurement - percentage of successful VM creates, calculated as successful requests divided by total requests over a 30-day window. We measure this from OpenStack Nova API logs in Prometheus.*

*Our SLO is the target - 99.9% of VM creation requests must succeed, giving us a 0.1% error budget, which is about 43 minutes of failures per month. For latency, our SLO is P95 under 5 minutes, P99 under 10 minutes.*

*We don't have external SLAs, but internally we commit to 99.9% monthly uptime to product teams. We measure this with Grafana dashboards showing real-time SLI values and error budget consumption. We alert on burn rate - if we're consuming more than 2% of our error budget per day, we get paged.*

*We use error budgets to balance velocity - if we have budget, we deploy more aggressively. If we've consumed budget, we freeze features and focus on reliability. Last quarter we had an incident that burned 60% of our budget in one day, so we immediately froze non-critical deployments and prioritized fixes."*

**KEY DEFINITIONS:**
- **SLI** = Service Level Indicator (what you measure)
- **SLO** = Service Level Objective (internal target)
- **SLA** = Service Level Agreement (contractual commitment)

**EXAMPLE METRICS:**
```
Availability SLI: (successful_requests / total_requests) × 100
Latency SLI: P95 latency from API call to VM ACTIVE state
Error Budget: 1 - SLO = 0.001 = 43.2 minutes/month
```

---

## 2. Suppose your service has 99.9% uptime SLO — what's maximum downtime per month?

**ANSWER (45 seconds):**

*"99.9% means 0.1% downtime allowed. For a 30-day month, that's 30 times 24 times 60 equals 43,200 minutes total. Multiply by 0.001 gives 43.2 minutes per month, or about 8.76 hours per year.*

*This shapes our operations significantly - if deployments cause 2 minutes of downtime, we can only afford about 21 deployments per month. A 30-minute maintenance window consumes 70% of our monthly budget. This is why we use rolling deployments and blue-green strategies to avoid downtime. We also implement an error budget policy - above 50% remaining, normal velocity; below 25%, we freeze features and focus on reliability."*

**QUICK REFERENCE:**
| Availability | Downtime/Month | Downtime/Year |
|--------------|----------------|---------------|
| 99% | 7.2 hours | 3.65 days |
| 99.9% | 43.2 minutes | 8.76 hours |
| 99.95% | 21.6 minutes | 4.38 hours |
| 99.99% | 4.3 minutes | 52.6 minutes |
| 99.999% | 26 seconds | 5.26 minutes |

---

## 3. How do you design a highly available system on cloud (AWS/GCP/Azure)?

**ANSWER (75 seconds):**

*"I design HA using multiple layers of redundancy. Start with multi-region deployment - active-active if possible, with geographic separation. Within each region, deploy across 3 availability zones for fault isolation.*

*For the compute layer, use auto-scaling groups with minimum 2 instances per AZ behind load balancers with health checks. Keep applications stateless. For databases, use managed services like RDS with multi-AZ synchronous replication - 30-second automatic failover. Add read replicas for scale. Use distributed caching like ElastiCache with replication across AZs.*

*Key principles: eliminate single points of failure at every layer, fail fast with aggressive timeouts, implement circuit breakers, and design for failure as the default state. For monitoring, use multi-window burn rate alerts and have runbooks for every failure scenario.*

*The goal is surviving an entire AZ failure with minimal impact - maybe reduced capacity but core functionality remains. For payment systems or mission-critical services, I'd target 99.99% availability with active-active multi-region and automatic DNS failover."*

**HA ARCHITECTURE LAYERS:**
```
Users
  ↓
Global DNS (Route53/Cloud DNS) - Health-based routing
  ↓
Region 1 (Primary)          Region 2 (Secondary)
  ↓                              ↓
Load Balancer               Load Balancer
  ↓                              ↓
Auto-Scaling Groups         Auto-Scaling Groups
├─ AZ-1: 2-10 instances    ├─ AZ-1: 2-10 instances
├─ AZ-2: 2-10 instances    ├─ AZ-2: 2-10 instances
└─ AZ-3: 2-10 instances    └─ AZ-3: 2-10 instances
  ↓                              ↓
Cache (Redis Cluster)       Cache Replica
  ↓                              ↓
RDS Multi-AZ                RDS Read Replica
```

**KEY PRINCIPLES:**
- Multi-region for disaster recovery
- Multi-AZ for high availability
- Stateless applications
- Managed services for data layer
- Health checks everywhere
- Automatic failover
- Circuit breakers for dependencies

---

## 4. Describe how you'd handle graceful degradation during a partial outage

**ANSWER (75 seconds):**

*"Graceful degradation is about maintaining core functionality when dependencies fail. I categorize features into tiers - critical must work, important can degrade, nice-to-have can fail silently.*

*Implementation uses circuit breakers and fallback strategies. For example, if our recommendation service fails, circuit breaker opens after 5 failures, we fall back to cached recommendations, then popular items, then category suggestions. For inventory checks, if the service is down, we optimistically assume items are available but show a warning.*

*For critical services like payment processing that can't degrade, we queue orders for later processing and tell users payment is pending. For non-critical services like email notifications, we queue them for retry when the service recovers.*

*I also implement bulkhead patterns - separate thread pools per dependency so one failing service doesn't exhaust all resources. And we test this regularly with chaos engineering - randomly killing services to verify fallbacks work.*

*Real example: when our payment processor went down for 2 hours, we queued 1,847 orders instead of failing them. When Stripe recovered, we processed 97% successfully. Saved $450K in revenue and only got 23 complaints versus potentially thousands."*

**FEATURE TIERS:**
- **Tier 1 - Critical**: Core functionality (checkout, payment)
- **Tier 2 - Important**: Enhanced features (recommendations, inventory status)
- **Tier 3 - Nice-to-have**: Non-essential (email, analytics, reviews)

**FALLBACK STRATEGIES:**
```
Recommendation Service:
  Primary → Service API
  Fallback 1 → Cached recommendations
  Fallback 2 → Popular items
  Fallback 3 → Category suggestions

Payment Service (Critical):
  Primary → Process immediately
  Fallback → Queue for later, notify user

Email Service (Non-critical):
  Primary → Send immediately
  Fallback → Queue for batch processing
```

---

## 5. What's your approach to capacity planning and scaling (horizontal vs vertical)?

**ANSWER (75 seconds):**

*"I do monthly capacity reviews with a data-driven approach. First, gather current utilization - we track compute, storage, and network usage. Second, analyze growth trends using 90-day historical data with seasonal adjustments. Third, forecast 6 months out with 20% buffer for spikes and known events like product launches.*

*We maintain 70-80% utilization as optimal - at 80% we start procurement, at 85% we expedite, above 90% is emergency. Hardware lead time is 8-12 weeks, so we plan ahead.*

*For horizontal versus vertical scaling: horizontal for stateless workloads - web servers, APIs, containers. It's cheaper, more resilient, and cloud-native with auto-scaling. Vertical for stateful workloads like databases where you need ACID guarantees. The decision matrix: if it can be load-balanced and partitioned, scale horizontally.*

*For auto-scaling, I use multi-metric triggers - CPU, memory, queue depth, and response time - not just CPU alone. Set aggressive scale-up policies but conservative scale-down to prevent flapping. Pre-scale before known events like Black Friday.*

*Cost optimization through right-sizing - we analyze 30-day usage patterns and recommend smaller instances for over-provisioned workloads. Mix spot instances for non-critical workloads to save 70%."*

**HORIZONTAL VS VERTICAL:**

| Factor | Horizontal (Scale Out) | Vertical (Scale Up) |
|--------|----------------------|---------------------|
| **Use Case** | Stateless apps, APIs | Databases, stateful apps |
| **Availability** | High (redundancy) | Lower (single instance) |
| **Cost** | Lower (commodity) | Higher (premium hardware) |
| **Complexity** | Higher (distributed) | Lower (simpler) |
| **Limits** | Nearly unlimited | Hardware limits |
| **Downtime** | None (rolling) | Usually required |

**CAPACITY THRESHOLDS:**
- **70-80%**: Optimal utilization
- **80%**: Start hardware procurement
- **85%**: Expedite orders
- **90%+**: Emergency - immediate action

---

## 6. How do you evaluate trade-offs between cost, reliability, and latency?

**ANSWER (75 seconds):**

*"It's a triangle - you can optimize for two, but the third suffers. I start with business context: what's downtime cost, what's acceptable latency, and what's the budget. Then prioritize based on impact.*

*For a payment service with $700 per minute downtime cost, reliability is priority one. I'd build multi-region active-active, 5x redundancy, 99.99% target. Extra cost is $100K monthly, but prevents $315K in downtime annually - clear ROI.*

*For an internal admin tool used by 50 employees during business hours, cost is priority. Single instance, 99% availability, 1-2 second latency is fine. Costs $500 monthly versus $50K for high availability we don't need.*

*For a social media feed, latency drives engagement so that's priority. Use aggressive CDN caching, eventual consistency is acceptable, brief outages less damaging than slow feeds. Users tolerate stale data if it loads instantly.*

*I quantify decisions: each additional nine of availability costs 2-3x more. Going from 99.9% to 99.99% means 43 minutes to 4 minutes downtime per month but costs 8-10x more. The question is: does the business justify that cost? I use downtime cost calculations to make data-driven trade-offs."*

**THE TRADE-OFF TRIANGLE:**
```
         RELIABILITY
            /\
           /  \
          /    \
         /      \
        /________\
    COST          LATENCY

You can optimize any two:
• High reliability + Low latency = High cost
• High reliability + Low cost = Higher latency  
• Low latency + Low cost = Lower reliability
```

**DECISION EXAMPLES:**

**Payment Service:**
- Priority: Reliability > Latency > Cost
- Architecture: Multi-region, 5x redundancy, 99.99%
- Cost: $150K/month
- ROI: Prevents $315K downtime annually

**Internal Admin Tool:**
- Priority: Cost > Latency > Reliability
- Architecture: Single instance, 99% uptime
- Cost: $500/month
- Rationale: Low business impact

**Social Media Feed:**
- Priority: Latency > Reliability > Cost
- Architecture: CDN, eventual consistency, 99.9%
- Cost: $80K/month
- Rationale: Fast feeds drive engagement

**AVAILABILITY COST MULTIPLIERS:**
- 99% → 99.9%: 2-3x cost increase
- 99.9% → 99.99%: 3-4x cost increase
- 99.99% → 99.999%: 3-5x cost increase