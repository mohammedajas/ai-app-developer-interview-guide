# Module 12: Production Engineering

**Why this module matters:** Shipping AI is easy; running it reliably and affordably is the job. This module is classic SRE thinking applied to LLMs.

---

## 1. Error Handling

### 1. What is it?
Systematic detection, classification, user messaging, and recovery for failures across your stack and model providers.

### 2. Why was it created?
LLM apps fail in new ways: content filters, context overflow, partial streams, tool timeouts.

### 3. What problem does it solve?
Cryptic failures and inconsistent UX when things break.

### 4. How does it work internally?
Map errors → retryable/user/fatal; return stable error codes; log with run IDs; never leak upstream stack traces.

### 5. Limitations
Overly generic errors frustrate users; overly detailed errors leak info.

### 6. When to use it?
Every production path — especially streaming finalization.

---

## 2. Retry Logic

### 1. What is it?
Controlled re-attempts for transient failures (temporary blips) with backoff/jitter (wait longer each time, plus a little randomness) and caps.

### 2. Why was it created?
Provider 429/5xx and network blips are normal.

### 3. What problem does it solve?
Unnecessary user-facing errors on flaky dependencies.

### 4. How does it work internally?
Exponential backoff + jitter; retry budget; idempotency keys for side-effecting tools (a unique key so “charge once” stays once even if retried).

### 5. Limitations
Amplifies outages if unbounded; duplicates work without idempotency (without “safe to retry” guarantees).

### 6. When to use it?
LLM HTTP clients and queue workers — standard interview answer with jitter.

---

## 3. Circuit Breakers

### 1. What is it?
A switch that stops calling a failing dependency for a cool-down period after error thresholds trip (like a fuse that opens so you don’t keep frying the circuit).

### 2. Why was it created?
Retrying a down service makes outages worse (retry storms — stampedes of retries) and burns threads/money.

### 3. What problem does it solve?
Cascading failure when the LLM provider or a tool is sick.

### 4. How does it work internally?
Closed → calls flow; Open → fail fast / fallback; Half-open → probe (try a few calls to see if recovery started); based on error rate/latency.

### 5. Limitations
Bad thresholds flap; fallbacks must be real; shared breakers need careful scoping per dependency.

### 6. When to use it?
Multi-provider setups and critical tool gateways under load.

---

## 4. Rate Limiting

### 1. What is it?
Enforcing quotas per user/tenant/IP/route to protect cost and capacity.

### 2. Why was it created?
One abusive client can exhaust provider TPM and your budget.

### 3. What problem does it solve?
Fair usage and spend caps.

### 4. How does it work internally?
Token buckets in Redis (a rate-limit algorithm: you spend tokens from a bucket that slowly refills); separate limits for chat vs agent vs embed; return clear 429s.

### 5. Limitations
Distributed clocks; legitimate bursty users; UX communication.

### 6. When to use it?
Public AI APIs and expensive agent endpoints.

---

## 5. Token Usage Monitoring

### 1. What is it?
Measuring prompt/completion tokens per request, feature, model, and tenant.

### 2. Why was it created?
Tokens ≈ money and capacity; finance needs attribution.

### 3. What problem does it solve?
Unknown burn rate and inability to charge/chargeback customers.

### 4. How does it work internally?
Log usage from API responses; aggregate dashboards; anomaly alerts (sudden 10×).

### 5. Limitations
Estimates vs billed; images/audio units differ; streaming must tally at end.

### 6. When to use it?
From first production traffic — tie to product analytics.

---

## 6. Cost Monitoring

### 1. What is it?
Tracking $ spend across models/providers/features with budgets and alerts.

### 2. Why was it created?
Surprise bills are a rite of passage for naive LLM launches.

### 3. What problem does it solve?
Financial control and unit economics visibility.

### 4. How does it work internally?
Price tables × usage; daily budgets; kill switches; per-tenant spend limits.

### 5. Limitations
Price changes; reserved capacity complexity; incomplete tagging.

### 6. When to use it?
Always — pair engineering metrics with finance alerts.

---

## 7. Analytics

### 1. What is it?
Product analytics for AI features: retention, message volume, thumbs up/down, task success, latency UX.

### 2. Why was it created?
Model evals ≠ product success; need user behavioral signal.

### 3. What problem does it solve?
Knowing whether the feature helps users, not just whether it returns 200.

### 4. How does it work internally?
Event instrumentation; funnels; cohort analysis (compare groups of users over time); join with quality labels.

### 5. Limitations
Privacy; vanity metrics; sparse feedback.

### 6. When to use it?
Guiding prompt/model changes with evidence.

---

## 8. Feature Flags

### 1. What is it?
Runtime toggles to enable/disable features or routes for subsets of users without redeploying.

### 2. Why was it created?
Shipping risky AI changes needs gradual rollout and instant kill.

### 3. What problem does it solve?
Bad prompts/models reaching 100% of users immediately.

### 4. How does it work internally?
Flag service → percentage rollout → target by tenant; switch model/prompt version.

### 5. Limitations
Flag debt; inconsistent UX; testing matrix explosion.

### 6. When to use it?
New agent tools, prompt versions, model upgrades.

---

## 9. A/B Testing

### 1. What is it?
Controlled experiments comparing variants (prompt A/B, model A/B) on metrics.

### 2. Why was it created?
Opinions about prompts are cheap; data is better.

### 3. What problem does it solve?
Shipping regressions disguised as “improvements.”

### 4. How does it work internally?
Random assignment → measure success/latency/cost/thumbs → statistical decision → roll out winner.

### 5. Limitations
Nondeterminism needs larger samples; novelty effects; metric choice matters.

### 6. When to use it?
Meaningful prompt/model changes with enough traffic.

---

## 10. Versioning

### 1. What is it?
Explicit versions for prompts, tools schemas, models, and APIs so changes are traceable and roll-backable.

### 2. Why was it created?
“What changed?” is unanswerable without versions when quality drops.

### 3. What problem does it solve?
Reproducibility and safe rollbacks.

### 4. How does it work internally?
Store `prompt_version`, `model_id` on each run; changelog; migrate tool schemas carefully.

### 5. Limitations
Discipline required; too many versions confuse.

### 6. When to use it?
Any production prompt — treat prompts as code.

---

## 11. Model Fallback

### 1. What is it?
Automatically switching to another model/provider when the primary fails or is throttled.

### 2. Why was it created?
Single-vendor dependency is an availability risk.

### 3. What problem does it solve?
Hard downtime during provider incidents.

### 4. How does it work internally?
Try primary → on timeout/429/5xx → secondary model with adapted prompts → mark degraded mode in UI/metrics (still working, but on a weaker/backup path).

### 5. Limitations
Behavior differences; tool-calling parity; cost surprises on fallback.

### 6. When to use it?
SLA-sensitive products; mention in system design interviews.

---

## 12. Caching Strategies

### 1. What is it?
Policies for what to cache, for how long, and how to invalidate — exact, semantic, partial (embeddings, retrieval).

### 2. Why was it created?
Repeat work dominates AI cost centers.

### 3. What problem does it solve?
Paying repeatedly for identical or near-identical generations.

### 4. How does it work internally?
Exact hash cache for deterministic settings; cache embeddings by content hash; cache retrieval by doc version; short TTL (Time To Live) for personalized answers.

### 5. Limitations
Stale knowledge; privacy leakage across tenants if keys omit `user_id`; semantic false positives.

### 6. When to use it?
High-traffic FAQ, shared docs, embed-once pipelines — always key caches by tenant.

---

## Check yourself

1. What’s the difference between a retry and a circuit breaker?
2. Why version prompts like code?
3. How do feature flags + A/B tests work together on a model upgrade?

**Whiteboard:** Production chat path with rate limit → circuit breaker → primary/fallback models → usage metrics → flag-controlled prompt version.
