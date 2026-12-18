# 🧠 System Design Document

## 1. Problem Statement
- What problem are we solving?
- Who are the users?
- What is success?

## 2. Requirements
### Functional
- Core features
- Integrations
- User flows

### Non-Functional
- Performance targets (latency, throughput)
- Availability SLA
- Security & compliance
- Cost constraints

---

## 3. Fundamentals

- Read patterns:
  - Frequency?
  - Size?
  - Consistency needs?

- Write patterns:
  - Frequency?
  - Batch or realtime?
  - Latency tolerance?

- Source of truth:
  - Which service/store owns the data?

- Consistency vs availability:
  - Choose: strong / eventual
  - Why?

- Writer model:
  - Single writer?
  - Multi-writer?
  - Conflict strategy?

---

## 4. Architecture

- Communication style:
  - Synchronous or asynchronous?

- Work coordination:
  - Queue required?
  - Cron job sufficient?

- Compute vs storage separation:
  - Yes / No
  - Why?

- Service type:
  - Stateless?
  - Stateful?

- API contracts:
  - Versioning strategy?
  - Backward compatibility plan?

- High-level diagram
  - Components
  - Data flow

---

## 5. Reliability

- Failure scenarios:
  - What breaks?
  - Impact?

- Retry logic:
  - Implemented?
  - Idempotent?

- Alerting model:
  - Symptoms or root causes?

- Timeouts and circuit breakers:
  - Configured?
  - Values documented?

- Backup and recovery:
  - RPO?
  - RTO?

---

## 6. Scaling

- Read scaling strategy:
  - Caching?
  - Replication?
  - Indexing?

- Write scaling strategy:
  - Sharding?
  - Partitioning?
  - Queue buffering?

- Capacity planning:
  - Current traffic
  - 10x traffic test

- Hot path analysis:
  - Critical path identified?
  - Optimizations listed?

---

## 7. Observability

- Logging:
  - Sufficient for prod debugging?
  - PII-safe?

- Tracing:
  - Cross-service tracing enabled?

- Metrics:
  - What defines "healthy"?
  - SLOs?

- Debug strategy:
  - Feature flags?
  - Toggle without redeploy?

---

## 8. Security

- Authentication
- Authorization
- Data encryption (at rest & in transit)
- Secrets management

---

## 9. Risks & Tradeoffs

- Known risks
- Technical debt choices
- Alternatives considered

---

## 10. Testing Strategy

- Unit tests
- Integration tests
- Load tests
- Chaos testing (if needed)

---

## 11. Deployment Plan

- Environments:
  - Dev / Staging / Prod

- Rollout strategy:
  - Blue/green?
  - Canary?

---

## 12. Maintenance & Operations

- Runbooks
- On-call procedures
- Incident response
