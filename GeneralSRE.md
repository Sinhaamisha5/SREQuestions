# General SRE Questions - Interview Answers

## 1. Can you describe your current or most recent role and your responsibilities as an SRE?

**ANSWER (45 seconds):**

*"I'm an SRE managing a large-scale OpenStack IaaS platform - about 5,000 VMs across 500 hosts serving 200 development teams. My work splits into three areas: First, operations - I'm on-call one week per month, handling incidents and maintaining our 99.9% uptime SLO. Second, automation - I build tools in Golang and Python to reduce toil. Recently built a Kubernetes operator that cut our scaling time by 60%. Third, capacity planning - monthly reviews, load testing before launches, and working with teams on architecture. I also collaborate cross-functionally with developers on service design and with vendors on support."*

---

## 2. How do you define the difference between DevOps and SRE?

**ANSWER (35 seconds):**

*"DevOps is the philosophy - breaking down silos, automating, deploying frequently. SRE is Google's prescriptive implementation of DevOps with specific practices. The key differences: SRE uses error budgets to balance reliability and velocity, targets less than 50% time on toil, and makes decisions based on SLOs and metrics. Think of DevOps as 'what to do' and SRE as 'how to do it' with concrete frameworks. In practice, I apply SRE principles - I maintain SLOs, track error budgets, and use data to drive reliability decisions."*

**KEY POINTS:**
- DevOps = philosophy/culture
- SRE = specific implementation with frameworks
- Error budgets are unique to SRE
- SRE has quantifiable targets (< 50% toil)
- Both focus on reliability through automation

---

## 3. What's the most challenging incident or outage you've handled?

**ANSWER (60 seconds):**

*"A Ceph storage cluster cascading failure affecting 1,500 VMs. Started Friday evening with latency spiking from 50ms to 2 seconds. I quickly identified three OSDs were down due to OOM from a memory leak in the version we'd just upgraded to. The challenge was the cluster was auto-rebalancing, causing more failures.*

*I stopped the bleeding by disabling auto-rebalancing, restarted failed OSDs, and got us stabilized. Then executed a planned rollback during a 3 AM maintenance window. Total resolution: 6 hours with no data loss.*

*Key learnings: our testing didn't catch this because we didn't load test at production scale. We implemented memory monitoring for OSDs, created detailed rollback procedures, and changed our policy to upgrade only 20% of the cluster first, then monitor for 72 hours before proceeding. Six months later, we successfully upgraded using the new process with zero incidents."*

**STAR BREAKDOWN:**
- **Situation**: Ceph cluster cascading failure, 1,500 VMs impacted
- **Task**: Stabilize, prevent further degradation, restore service
- **Action**: Disabled auto-rebalancing, restarted OSDs, planned rollback
- **Result**: 6 hours to resolution, zero data loss, improved processes

**KEY TAKEAWAYS:**
- Test at production scale
- Monitor critical resources (memory for OSDs)
- Phased rollouts (20% first, monitor, then proceed)
- Documented rollback procedures
- Blameless postmortem led to improvements

---

## Interview Tips for General Questions

### Structure Your Answers:
1. **Direct answer** (5-10 seconds)
2. **Key details** (30-45 seconds)
3. **Example/impact** (15-20 seconds)
4. **Learning** (5-10 seconds)

### Use STAR Method for Incidents:
- **S**ituation: What was happening?
- **T**ask: What was your responsibility?
- **A**ction: What did you do?
- **R**esult: What was the outcome?

### Numbers That Matter:
- Scale: # of VMs, hosts, users, requests/sec
- Impact: % improvement, $ saved, time reduced
- SLOs: Uptime %, error budgets, latency targets
- Timeline: Minutes to detect, hours to resolve

### Don't Say:
- ❌ "I'm a team player"
- ❌ "I'm passionate about technology"
- ❌ "I work hard"
- ❌ Generic statements without examples

### Do Say:
- ✅ Specific metrics and scale
- ✅ Technical details naturally
- ✅ Business impact of your work
- ✅ What you learned from failures
- ✅ Cross-functional collaboration examples