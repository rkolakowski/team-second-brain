---
id: cloud-native-resilience-patterns
type: knowledge
area: domain
status: needs_review
reviewed_at: null
sources:
  - access: team
    ref: ../../04-Sources/oduri-2025-cloud-native-resilience.pdf
  - access: external
    ref: https://doi.org/10.52783/cana.v32.5958
---
# Cloud-native resilience patterns

Sailesh Oduri, “Engineering Resilience: Cloud-Native Design Patterns for Fault-Tolerant Systems,” *Communications on Applied Nonlinear Analysis* 32(2), 783–800 (2025). [Source PDF](../../04-Sources/oduri-2025-cloud-native-resilience.pdf) · [Publisher record](https://doi.org/10.52783/cana.v32.5958)

## Patterns and evidence

- Circuit breakers stop repeated calls to a failing dependency. Bulkheads isolate resource pools so one failing component does not exhaust capacity across services. Timeouts bound waits, while retries can recover from transient errors.
- Health checks and service discovery help route traffic away from unavailable instances. The paper also discusses failover, replica replacement and autoscaling.
- In §6, Table 1, the author reports 42 seconds mean time to recovery with the resilience patterns enabled versus 208 seconds for the comparison system. Reported p95 response times were 310 ms and 790 ms, respectively. The comparison evaluates several changes together, so the results do not isolate the effect of any individual pattern.

## Relevance to 6G work

The patterns are candidates for reviewing cloud-native components of 6G solutions where dependency failures or recovery delays could interrupt service. The reported measurements come from a simulated Kubernetes e-commerce workload. Applicability to 6G depends on the target workload, latency budget, and failure scenarios. The paper highlights limited fault diversity and experiment duration in §3.4.
