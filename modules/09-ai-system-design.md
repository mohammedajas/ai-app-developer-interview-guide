# Module 9: AI System Design

**Why this module matters:** Senior interviews ask you to design chat, search, and agent systems with scale, cost, and reliability in mind.

---

## 1. AI Chat Architecture

### 1. What is it?
End-to-end design of a chat product: clients, API, auth, history store, LLM provider, streaming, moderation, and analytics.

### 2. Why was it created?
ChatGPT-like UX became the default AI interface; teams needed a reference architecture.

### 3. What problem does it solve?
Turning a model API into a multi-user product with memory, safety, and billing.

### 4. How does it work internally?
Client sends message → authz (authorization check — is this user allowed?) → load history/summary → call LLM (stream) → persist messages → moderate → meter tokens.

### 5. Limitations
History growth, cost, provider outages, abuse; must design truncation and fallbacks.

### 6. When to use it?
Default design question: “Design ChatGPT for X.”

---

## 2. AI Search Architecture

### 1. What is it?
System design for semantic/hybrid search often feeding RAG: crawl/ingest, index, query service, ranking, UI.

### 2. Why was it created?
Keyword search wasn’t enough for natural-language enterprise search.

### 3. What problem does it solve?
Finding the right doc/chunk fast and securely across large corpora.

### 4. How does it work internally?
Ingest pipeline → chunk/embed → vector+lexical indexes → query service with ACL filters (Access Control List — only return docs the user may see) → optional answer generation layer.

### 5. Limitations
Freshness lag, ACL bugs (wrong permissions → data leak or empty results), eval difficulty, cost of re-embedding.

### 6. When to use it?
“Design Google for company docs” / “AI help center search.”

---

## 3. AI Agent Architecture

### 1. What is it?
Design for tool-using agents: orchestrator, tool gateway, state store, queue, policy engine, observability.

### 2. Why was it created?
Agents need more than a single HTTP handler — long-running, side-effectful workflows.

### 3. What problem does it solve?
Reliable automation with audits and human approvals.

### 4. How does it work internally?
API starts run → worker loop → tool calls via gateway (authz, timeouts) → persist events → notify client → terminate with caps (max steps / max time).

### 5. Limitations
Complexity; partial failures; harder SLAs than simple chat.

### 6. When to use it?
“Design an AI ops agent / coding agent / support agent.”

---

## 4. Scalability

### 1. What is it?
Ability to handle growth in users, data, and QPS while meeting latency/cost goals.

### 2. Why was it created?
Successful AI features create traffic spikes and token bills that naive architectures can’t absorb.

### 3. What problem does it solve?
Single-server designs falling over under load.

### 4. How does it work internally?
Stateless app tier + scaled workers + partitioned data + caches + queues + provider quota management.

### 5. Limitations
Premature scaling wastes time; LLM provider quotas often bottleneck before your CPU does.

### 6. When to use it?
Discuss bottlenecks honestly: usually LLM RPM/TPM and DB writes first.

---

## 5. Horizontal Scaling

### 1. What is it?
Adding more machines/instances behind a load balancer instead of one bigger box (vertical).

### 2. Why was it created?
Vertical scaling hits hardware ceilings; cloud makes many small instances easy.

### 3. What problem does it solve?
More concurrent chat streams and embed jobs.

### 4. How does it work internally?
Stateless services replicate; shared Redis/DB; sticky sessions (pin a user to one server) only if required (prefer avoid).

### 5. Limitations
Shared DB becomes bottleneck; distributed complexity; session affinity issues with WebSockets.

### 6. When to use it?
Default scaling story for API tiers in interviews.

---

## 6. Load Balancer

### 1. What is it?
A proxy distributing traffic across healthy instances (L4/L7).

### 2. Why was it created?
Clients shouldn’t hardcode one server; need health checks and TLS termination.

### 3. What problem does it solve?
Even load and failover (automatically route traffic away from unhealthy instances) across app instances.

### 4. How does it work internally?
DNS → LB → least-conn/round-robin → instance; health checks remove bad nodes; may buffer — watch streaming (buffers can delay SSE token delivery).

### 5. Limitations
Misconfigured idle timeouts kill SSE; WebSockets need special support.

### 6. When to use it?
Any multi-instance public API.

---

## 7. Caching

### 1. What is it?
(See Module 4.) In system design: multi-layer caches for prompts, embeddings, retrieved chunks, HTTP responses.

### 2. Why was it created?
LLM calls dominate cost/latency budgets.

### 3. What problem does it solve?
Repeated identical work under load.

### 4. How does it work internally?
Edge/CDN for static; Redis for hot keys; semantic cache (reuse answers for *similar* prompts, not only exact matches) carefully for non-personalized queries.

### 5. Limitations
Stale answers; privacy; semantic cache false hits (wrong answer reused because prompts “looked” similar).

### 6. When to use it?
FAQ bots, repeated doc embeddings, tool result memoization.

---

## 8. Queue Systems

### 1. What is it?
Message queues/streams (SQS, Pub/Sub, Kafka, Redis streams) decoupling producers from consumers.

### 2. Why was it created?
Synchronous request paths can’t absorb spikes or long jobs (re-embed 1M docs).

### 3. What problem does it solve?
Backpressure (slow producers when consumers can’t keep up), retries, and async fan-out for ingest and agent runs.

### 4. How does it work internally?
Producer enqueues job → workers pull → process → ack (acknowledge success); dead-letter queues for poison messages (jobs that keep failing get parked for inspection).

### 5. Limitations
At-least-once delivery (a job might be delivered more than once) ⇒ idempotency required (safe to process twice without double side effects); operational complexity.

### 6. When to use it?
Document ingest, batch embeddings, long agent workflows, offline evaluations.

---

## 9. Monitoring

### 1. What is it?
Tracking system health metrics: latency, error rate, saturation, queue depth, token usage.

### 2. Why was it created?
You can’t fix what you can’t see — especially with nondeterministic models.

### 3. What problem does it solve?
Silent quality/latency regressions.

### 4. How does it work internally?
Emit metrics → dashboards/alerts (p95 time-to-first-token, 429 rate, cost/day).

### 5. Limitations
Vanity metrics; alert fatigue; missing product-quality metrics (thumbs down).

### 6. When to use it?
Always in production AI systems.

---

## 10. Logging

### 1. What is it?
(See Module 3.) System-design angle: correlated traces across gateway, worker, tool, provider.

### 2. Why was it created?
Multi-service AI stacks need forensic debugging.

### 3. What problem does it solve?
“Which tool result caused this bad answer?”

### 4. How does it work internally?
Structured logs + request/run IDs; sample raw prompts if legally allowed.

### 5. Limitations
PII; storage cost; over-logging sensitive content.

### 6. When to use it?
Every design — mention scrubbing and retention.

---

## 11. Observability

### 1. What is it?
The combo of metrics, logs, and traces — plus AI-specific signals (retrieval scores, eval pass rates).

### 2. Why was it created?
Classic monitoring missed “answers got worse after prompt change.”

### 3. What problem does it solve?
End-to-end visibility from user action to model/tools.

### 4. How does it work internally?
OpenTelemetry traces (standard distributed tracing — follow one request across services) spanning client→API→LLM; prompt/version tags; quality eval jobs.

### 5. Limitations
Tooling cost; privacy; noisy traces.

### 6. When to use it?
When discussing production readiness of AI features.

---

## 12. Cost Optimization

### 1. What is it?
Architecture choices that minimize $ per successful outcome (model routing, caching, RAG packing, batch APIs).

### 2. Why was it created?
AI COGS can dominate SaaS margins.

### 3. What problem does it solve?
Unbounded frontier-model usage.

### 4. How does it work internally?
Cascade models (cheap first, expensive if needed); cache; shorter contexts; cheaper embeddings; batch offline; per-tenant budgets.

### 5. Limitations
Complexity vs savings; quality regressions.

### 6. When to use it?
Always include a cost paragraph in AI system designs.

---

## 13. Rate Limiting

### 1. What is it?
Protecting your API and respecting provider quotas with token buckets / sliding windows (algorithms that allow bursts but cap average rate) per user/tenant.

### 2. Why was it created?
Abuse and accidental loops can bankrupt you overnight.

### 3. What problem does it solve?
Fairness and spend control under shared capacity.

### 4. How does it work internally?
Gateway checks Redis counters → 429 with `Retry-After`; separate limits for expensive routes (agent runs).

### 5. Limitations
Distributed limiters are tricky; UX must explain limits.

### 6. When to use it?
Any public AI endpoint.

---

## 14. Retry Strategies

### 1. What is it?
Policies for re-attempting failed calls: exponential backoff (wait 1s, 2s, 4s…), jitter (add a little randomness so retries don’t sync up), idempotency keys, capped attempts.

### 2. Why was it created?
Transient 429/5xx are common with LLM providers.

### 3. What problem does it solve?
Flaky networks causing user-visible failures.

### 4. How does it work internally?
Retry only retryable errors; jittered backoff; don’t retry non-idempotent side effects without keys (e.g. don’t charge twice).

### 5. Limitations
Retry storms (everyone retries at once and worsens the outage); amplifying outages; duplicate tool side effects.

### 6. When to use it?
Provider calls and queue consumers — mention jitter in interviews.

---

## 15. Fault Tolerance

### 1. What is it?
Continuing to serve (possibly degraded — reduced features/quality) when parts fail: timeouts, circuit breakers (stop calling a sick dependency for a cool-down), fallbacks, multi-provider.

### 2. Why was it created?
Dependencies fail; AI products still need a story.

### 3. What problem does it solve?
Total outage when one model vendor blips.

### 4. How does it work internally?
Deadlines everywhere; fallback model; cached answers for FAQs; queue absorb spikes; graceful error UX.

### 5. Limitations
Fallback quality drop; split-brain complexity; consistent UX hard.

### 6. When to use it?
Always discuss degradation modes in senior designs.

---

## Check yourself

1. What’s usually the real bottleneck: your CPU or provider TPM?
2. Why sticky sessions hurt horizontal scaling for WebSockets?
3. Name three cost controls in a chat architecture.

**Whiteboard:** Design “AI support chat with RAG” including queues for ingest, streaming path, and multi-provider fallback.
