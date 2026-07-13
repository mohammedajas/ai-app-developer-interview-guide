# Module 3: Backend Development

**Why this module matters:** LLM keys and business logic belong on a server. Interviewers expect you to build a thin, secure API around model calls.

---

## 1. HTTP Basics

### 1. What is it?
The protocol of the web: clients send requests (method, URL, headers, body); servers return status codes and responses.

### 2. Why was it created?
Needed a simple, universal way for browsers and servers to exchange documents — later generalized to APIs.

### 3. What problem does it solve?
Without a shared request/response protocol, every system would invent incompatible networking.

### 4. How does it work internally?
TCP connection (usually) → client sends request line + headers + optional body → server handles → response with status (200, 404, 500…) → connection reuse via keep-alive/HTTP/2 (keep the connection open to avoid reconnecting every time).

### 5. Limitations
Stateless by default (the server doesn’t remember you between requests unless you send cookies/tokens); verbose; must pair with TLS for security (HTTPS — encrypted HTTP).

### 6. When to use it?
Literally every REST/JSON backend and most LLM provider calls.

---

## 2. REST APIs

### 1. What is it?
A style of HTTP APIs using resources and verbs: `GET /chats`, `POST /chats`, `GET /chats/:id`, etc., typically JSON.

### 2. Why was it created?
SOAP/RPC stacks were heavy (older, more verbose remote-call styles). REST leveraged HTTP semantics for simpler public APIs.

### 3. What problem does it solve?
Predictable, cacheable, loosely coupled interfaces between mobile/web clients and servers.

### 4. How does it work internally?
Map URLs to resources; use status codes correctly; versioning via path/header; document schemas (OpenAPI).

### 5. Limitations
Awkward for realtime streaming (often need SSE/WebSockets); over-fetch/under-fetch vs GraphQL; inconsistent “REST-ish” designs in the wild.

### 6. When to use it?
CRUD for users, chats, documents, API keys metadata — the non-streaming parts of an AI app.

---

## 3. Request/Response Lifecycle

### 1. What is it?
The full path of a call: accept → authenticate → validate → business logic (maybe LLM) → persist → respond → log.

### 2. Why was it created?
Teams needed a shared mental model to place middleware (shared code that runs before/after every request), auth, and observability correctly.

### 3. What problem does it solve?
Bugs happen when people put API keys in the wrong layer or skip validation before expensive LLM calls.

### 4. How does it work internally?
Gateway/load balancer → app server → middleware chain → handler → DB/LLM → serialize JSON → client. Errors short-circuit (stop early and return) with proper codes.

### 5. Limitations
Long LLM calls block workers if you don’t go async/streaming; timeouts must be tuned end-to-end.

### 6. When to use it?
Design reviews and debugging — narrate the lifecycle in system design interviews.

---

## 4. JSON

### 1. What is it?
A text data format of objects, arrays, strings, numbers, booleans, null — the lingua franca of APIs.

### 2. Why was it created?
XML was verbose. JSON was simpler for JavaScript-era web apps and stuck for everyone.

### 3. What problem does it solve?
Language-neutral structured data interchange.

### 4. How does it work internally?
Serialize structs → UTF-8 text → parse on the other side. Schema enforced by your validators / OpenAPI / JSON Schema.

### 5. Limitations
No dates/binary native types; large payloads; floating point quirks; easy to accept unexpected fields if you don’t validate.

### 6. When to use it?
Request/response bodies, LLM structured outputs, config, event payloads.

---

## 5. Async Programming

### 1. What is it?
Writing code that doesn’t block a thread while waiting on I/O (HTTP to OpenAI, DB, Redis).

### 2. Why was it created?
Servers spend most time waiting. Threads-per-request don’t scale as well as event loops / async-await for I/O-bound LLM apps.

### 3. What problem does it solve?
One slow LLM call shouldn’t freeze your entire process’s capacity.

### 4. How does it work internally?
`async/await` yields at I/O; event loop resumes on completion. Parallelize independent calls with gather/Promise.all carefully.

### 5. Limitations
Harder debugging; CPU-bound work still blocks; cancellation and backpressure (slow the producer when the consumer can’t keep up) need care with streams.

### 6. When to use it?
Any backend that calls LLMs, vector DBs, or external APIs concurrently.

---

## 6. FastAPI or Express.js

### 1. What is it?
Popular web frameworks: **FastAPI** (Python, typed, async-friendly) and **Express** (Node.js, minimal, huge ecosystem).

### 2. Why was it created?
To make defining routes, middleware, and validation productive without a full enterprise framework.

### 3. What problem does it solve?
Boilerplate HTTP servers slow teams down; frameworks standardize structure.

### 4. How does it work internally?
Declare routes → middleware → handlers. FastAPI uses Pydantic models; Express uses middleware functions. Both can stream responses.

### 5. Limitations
Framework choice ≠ architecture. You still design auth, queues, and observability yourself.

### 6. When to use it?
FastAPI when the AI stack is Python (LangChain-ish tooling, scientific libs). Express/Nest when the org is TypeScript-first. Either is fine for interviews if you know the lifecycle.

---

## 7. Middleware

### 1. What is it?
Reusable request pipeline steps: logging, CORS, auth, rate limiting, that wrap handlers.

### 2. Why was it created?
Cross-cutting concerns (needs that apply to many routes, like logging or auth) shouldn’t be copy-pasted into every route.

### 3. What problem does it solve?
Inconsistent auth/logging across endpoints.

### 4. How does it work internally?
Onion model: each middleware calls `next()` (or returns a response). Order matters (e.g. parse body before validate).

### 5. Limitations
Too many layers obscure control flow; blocking middleware hurts streaming latency.

### 6. When to use it?
Auth, request IDs, metrics, IP allowlists, attaching user context for LLM audit logs.

---

## 8. Environment Variables

### 1. What is it?
Configuration injected via the process environment (`PORT`, `DATABASE_URL`, `OPENAI_API_KEY`) instead of hardcoding.

### 2. Why was it created?
Same code must run in dev/stage/prod with different configs without rebuilding binaries for every secret.

### 3. What problem does it solve?
Committed secrets and brittle machine-specific configs.

### 4. How does it work internally?
OS/env files / secret managers populate `process.env` / `os.environ` at startup; app reads them once.

### 5. Limitations
Easy to forget in deployment; `.env` files get committed by mistake; no type safety unless you validate at boot.

### 6. When to use it?
All deployable services — validate required env vars on startup and fail fast.

---

## 9. API Keys

### 1. What is it?
Secret tokens that authenticate a client to an API (your API or OpenAI’s).

### 2. Why was it created?
Simple machine auth without full user OAuth for server-to-server calls.

### 3. What problem does it solve?
Identifying and authorizing programmatic access.

### 4. How does it work internally?
Key sent in header (`Authorization: Bearer ...`) → server hashes/looks up key → checks scopes/rate limits. Provider keys must stay on server.

### 5. Limitations
Easily leaked in mobile apps, GitHub, logs. Hard to attribute to humans; rotation is operational work.

### 6. When to use it?
Server→LLM providers; server→internal services. Never ship provider keys in iOS apps.

---

## 10. Authentication

### 1. What is it?
Proving who the caller is (user or service) before serving protected resources.

### 2. Why was it created?
Open APIs on the internet get abused; user data must be gated.

### 3. What problem does it solve?
Anonymous access to private chats, documents, and paid LLM usage.

### 4. How does it work internally?
Credentials (password, OTP, OAuth token, API key) → verify → establish session or JWT → authorize actions.

### 5. Limitations
Auth ≠ authorization (auth = who you are; authorization = what you’re allowed to do). Broken object-level auth (IDOR — Insecure Direct Object Reference: guessing `/chats/123` to open someone else’s chat) is common in chat apps (`/chats/123` belonging to someone else).

### 6. When to use it?
Any multi-user AI product storing history or personal docs.

---

## 11. JWT

### 1. What is it?
JSON Web Token: a signed (sometimes encrypted) compact token carrying claims (`sub` = subject/user id, `exp` = expiry, roles).

### 2. Why was it created?
Scale auth across stateless servers without a shared session DB on every request (though sessions still have merits).

### 3. What problem does it solve?
Mobile/web clients need a portable proof of login for APIs.

### 4. How does it work internally?
Server signs payload with secret/private key → client stores token → sends on each request → server verifies signature and expiry.

### 5. Limitations
Hard to revoke before expiry without a blocklist; large tokens; secrets must be protected; don’t put sensitive PII in claims.

### 6. When to use it?
SPA/mobile → API auth for AI apps. Pair with short expiry + refresh tokens.

---

## 12. OAuth

### 1. What is it?
Delegated authorization standard: “Log in with Google” / allow an app limited access without sharing passwords.

### 2. Why was it created?
Password sharing with third parties was unsafe and unscalable.

### 3. What problem does it solve?
Third-party access and social login with user consent and scoped permissions.

### 4. How does it work internally?
Redirect to identity provider → user consents → auth code → your backend exchanges code for tokens → create session/JWT.

### 5. Limitations
Implementation pitfalls (CSRF — Cross-Site Request Forgery: tricking a logged-in browser into calling your API — on redirects, insecure redirect URIs); complexity for simple apps.

### 6. When to use it?
Consumer apps needing Google/Apple/GitHub login; integrations that read Gmail/Calendar as tools for agents.

---

## 13. CORS

### 1. What is it?
Browser security mechanism controlling which origins can call your API from JavaScript.

### 2. Why was it created?
Browsers needed to stop malicious sites from reading responses from other sites using a user’s cookies.

### 3. What problem does it solve?
Cross-site request abuse from browser JS (not a substitute for real auth).

### 4. How does it work internally?
Browser sends `Origin`; server replies with `Access-Control-Allow-*`; preflight `OPTIONS` (a quick “am I allowed?” check before the real request) for non-simple requests.

### 5. Limitations
Doesn’t apply to mobile native apps or server-to-server; misconfig (`*`) with credentials is dangerous.

### 6. When to use it?
When a web frontend on another domain calls your AI backend. iOS URLSession doesn’t use CORS.

---

## 14. Logging

### 1. What is it?
Recording structured events about requests, errors, latency, token usage, and tool calls.

### 2. Why was it created?
Distributed systems are opaque without telemetry; AI adds nondeterminism (same input can yield different outputs) you must debug.

### 3. What problem does it solve?
“It hallucinated for one user” with no trace is unfixable.

### 4. How does it work internally?
Emit JSON logs with request_id, user_id, model, tokens, latency; ship to a log stack; scrub PII/secrets.

### 5. Limitations
Logging full prompts can leak sensitive data and explode cost/storage; GDPR concerns.

### 6. When to use it?
Always in production — especially around LLM input/output metadata (not necessarily raw content).

---

## 15. Deployment

### 1. What is it?
Getting your backend running reliably in a hosted environment with networking, secrets, scaling, and rollouts.

### 2. Why was it created?
Code on a laptop isn’t a product. Users need uptime and HTTPS URLs.

### 3. What problem does it solve?
Reproducible releases beyond “it works on my machine.”

### 4. How does it work internally?
Build artifact (container/zip) → platform (Cloud Run, Lambda, ECS, Fly, Railway) → env/secrets → health checks → reverse proxy/TLS.

### 5. Limitations
Cold starts (first request is slow because the server just woke up), region latency to LLM providers, misconfigured timeouts for long generations.

### 6. When to use it?
As soon as others use the app — prefer platforms that support streaming-friendly timeouts.

---

## Check yourself

1. Why must OpenAI keys live on the backend?
2. Where does rate limiting sit in the request lifecycle?
3. CORS vs JWT — which problem does each solve?

**Whiteboard:** Client → API Gateway → Auth middleware → `/chat` handler → LLM provider → DB save → streamed response.
