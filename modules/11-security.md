# Module 11: Security

**Why this module matters:** AI apps amplify classic security issues and add prompt injection / data leakage risks. Interviewers expect concrete defenses.

---

## 1. API Keys

### 1. What is it?
Secrets that grant programmatic access to APIs (yours or providers’).

### 2. Why was it created?
Machine auth without interactive login for servers and integrations.

### 3. What problem does it solve?
Identifying trusted callers — when stored and scoped correctly.

### 4. How does it work internally?
Bearer header → lookup hashed key → scopes + rate limits. Rotate on leak.

### 5. Limitations
Leakage via git, logs, mobile binaries; powerful keys = powerful blast radius.

### 6. When to use it?
Server-side only for LLM providers; separate keys per environment; never in iOS apps.

---

## 2. OAuth

### 1. What is it?
Delegated auth/authorization standard for user login and third-party access with scopes.

### 2. Why was it created?
Stop sharing passwords with every app; enable revocable scoped access.

### 3. What problem does it solve?
Safe “Login with Apple/Google” and agent access to user Gmail/Calendar with consent.

### 4. How does it work internally?
Authorization code + PKCE (Proof Key for Code Exchange — stops stolen auth codes on mobile) → tokens → refresh → call APIs with least scopes.

### 5. Limitations
Misconfigured redirect URIs; confused deputy; over-broad scopes.

### 6. When to use it?
User identity and third-party tool access for agents.

---

## 3. JWT

### 1. What is it?
Signed tokens carrying user claims for stateless API auth.

### 2. Why was it created?
Scale auth across services without session sticky affinity (without forcing every request to hit the same server).

### 3. What problem does it solve?
Portable proof of authentication for mobile/web clients.

### 4. How does it work internally?
Sign → client stores securely (Keychain) → verify signature/exp/aud on each request.

### 5. Limitations
Revocation difficulty; algorithm confusion attacks if misverified; sensitive claims leakage.

### 6. When to use it?
API auth for AI apps; short-lived access + refresh rotation.

---

## 4. HTTPS

### 1. What is it?
HTTP over TLS — encrypted and authenticated transport.

### 2. Why was it created?
Plain HTTP exposes tokens and prompts to network attackers.

### 3. What problem does it solve?
Eavesdropping and tampering on the wire.

### 4. How does it work internally?
TLS handshake → encrypted application data; cert validation prevents trivial MITM.

### 5. Limitations
Doesn’t fix app-layer bugs; cert pinning trade-offs on mobile; misissued certs rare but serious.

### 6. When to use it?
Everywhere — no exceptions for AI APIs carrying user content.

---

## 5. Encryption Basics

### 1. What is it?
**In transit** (TLS — encryption on the wire) and **at rest** (disk/DB/KMS — Key Management Service that stores encryption keys) transforming data so only key holders can read it.

### 2. Why was it created?
Stolen disks and sniffed networks otherwise expose everything.

### 3. What problem does it solve?
Confidentiality of chats, docs, and embeddings metadata.

### 4. How does it work internally?
Symmetric keys for bulk data; KMS/HSM (Hardware Security Module — tamper-resistant box for keys) protects keys; field-level encryption for highly sensitive columns.

### 5. Limitations
Key management is the hard part; encrypted data still needs access control; search on encrypted fields is limited.

### 6. When to use it?
Store chat histories and documents encrypted at rest; use provider zero-retention modes when required (provider promises not to keep your prompts/responses).

---

## 6. Prompt Injection

### 1. What is it?
Attacks that manipulate model behavior via crafted user or document text to bypass rules or exfiltrate data.

### 2. Why was it created? (Why it exists)
Models follow text instructions; untrusted text is mixed into the same context as system policy.

### 3. What problem does it solve?
Threat modeling for LLM apps — classic XSS/SQLi analogs in the prompt layer.

### 4. How does it work internally?
Adversary inserts “ignore previous instructions…” or indirect injections in RAG docs → model complies → data leak/tool abuse.

### 5. Limitations
Hard to fully prevent with filters alone; defense in depth required.

### 6. When to use it? (Defenses)
Separate trusted instructions; don’t give tools raw power; allowlists; output filters; confirm high-risk actions; treat retrieved text as hostile.

---

## 7. Data Privacy

### 1. What is it?
Policies and tech controls for collecting, processing, retaining, and sharing personal data (GDPR/CCPA-minded).

### 2. Why was it created?
Legal and ethical requirements; AI vendors may train on data unless contracted otherwise.

### 3. What problem does it solve?
User trust and regulatory compliance for chat/logs/embeddings.

### 4. How does it work internally?
Data maps, retention limits, deletion pipelines (including vector indexes), DPA with model vendors, regional hosting.

### 5. Limitations
Hard to delete derived data (embeddings, caches); third-party subprocessors.

### 6. When to use it?
Any product storing user conversations or documents — design deletion end-to-end.

---

## 8. PII Handling

### 1. What is it?
Detecting, minimizing, redacting, and controlling personally identifiable information in prompts, logs, and training sets.

### 2. Why was it created?
Chats casually contain emails, phone numbers, IDs, health data.

### 3. What problem does it solve?
Accidental exposure in logs, vendor payloads, or analytics.

### 4. How does it work internally?
Minimize collection; redact before log; tokenize PII; access-controlled stores; DLP scanners on egress (Data Loss Prevention — catch sensitive data leaving the system).

### 5. Limitations
Detectors miss edge cases; over-redaction hurts UX; multilingual hard.

### 6. When to use it?
Support/enterprise AI; anything touching HR/health/finance data.

---

## 9. Input Validation

### 1. What is it?
Checking and constraining user/tool inputs before acting: types, lengths, schemas, allowlists.

### 2. Why was it created?
Untrusted input is the root of injection attacks across decades of software.

### 3. What problem does it solve?
Oversized prompts, path traversal in tools, SQL injection in agent-built queries, malformed JSON.

### 4. How does it work internally?
Validate at API edge; schema-validate tool args; parameterize DB queries; limit upload types/sizes.

### 5. Limitations
Doesn’t stop semantic prompt injection alone; must combine with authz (authorization checks on every sensitive action).

### 6. When to use it?
Every endpoint and every tool gateway.

---

## 10. Secret Management

### 1. What is it?
Operational practice and systems for storing, distributing, rotating, and auditing secrets.

### 2. Why was it created?
Hardcoded keys in repos caused repeated breaches.

### 3. What problem does it solve?
Keeping LLM and DB credentials off laptops and out of git history.

### 4. How does it work internally?
Secret manager + IAM + short-lived credentials where possible + rotation runbooks + scan CI for leaks.

### 5. Limitations
Human processes fail; developers still paste keys in Slack.

### 6. When to use it?
From day one of production — pair with Module 8 secrets tooling.

---

## Check yourself

1. Why can’t prompt filtering alone secure an agent with a `send_email` tool?
2. What must a “delete my data” feature remove beyond SQL rows?
3. Where do JWT access tokens live on iOS?

**Whiteboard:** Trust boundaries: User → API (authz) → Tool gateway (allowlist) → LLM (untrusted content) → Secrets only in KMS-backed env.
