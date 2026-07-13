# Module 8: Cloud

**Why this module matters:** You’ll deploy AI backends serverless or containerized, store blobs, and manage secrets. Interviewers expect practical cloud literacy.

---

## 1. Serverless

### 1. What is it?
Running code without managing servers directly — platform scales functions/containers for you, often pay-per-use.

### 2. Why was it created?
Most APIs are idle; paying for always-on VMs wasted money and ops time.

### 3. What problem does it solve?
Undifferentiated heavy lifting (routine ops work that isn’t your product’s unique value) of patching, scaling, capacity planning for spiky AI traffic.

### 4. How does it work internally?
Upload function/container → events/HTTP trigger → platform provisions compute → runs → scales to zero (shuts down when idle — sometimes).

### 5. Limitations
Cold starts, max execution time, streaming/timeout pitfalls, local stateful assumptions break (serverless instances shouldn’t rely on files/memory surviving between calls).

### 6. When to use it?
Chat APIs with variable load, webhooks, async jobs (with care for long LLM calls).

---

## 2. AWS Lambda

### 1. What is it?
Amazon’s serverless functions product, integrated with API Gateway, IAM, SQS, etc.

### 2. Why was it created?
AWS customers wanted event-driven compute without EC2 babysitting.

### 3. What problem does it solve?
Scalable glue code and APIs in the AWS ecosystem.

### 4. How does it work internally?
Zip/container image → Lambda service invokes in sandboxes → logs to CloudWatch → concurrency limits apply.

### 5. Limitations
15-minute max (classic), cold starts, payload limits; streaming responses need specific setups; VPC cold start pain.

### 6. When to use it?
AWS-centric backends, async post-processing, fan-out workers for embedding jobs.

---

## 3. Firebase Functions

### 1. What is it?
Google/Firebase serverless functions tightly tied to Firebase Auth, Firestore, and mobile clients.

### 2. Why was it created?
Mobile developers needed backend logic without standing up separate infra.

### 3. What problem does it solve?
Securely mediating LLM calls for Firebase apps; reacting to Firestore writes.

### 4. How does it work internally?
Deploy JS/TS functions → HTTPS/callable/triggers → runs on Cloud Functions → secrets via env/secret manager.

### 5. Limitations
Vendor coupling; cold starts; long-running streams/timeouts; cost surprises at scale.

### 6. When to use it?
MVPs already on Firebase Auth/Firestore needing a thin AI proxy.

---

## 4. Cloud Storage

### 1. What is it?
Managed object storage for files: uploads, model artifacts, user documents, generated images/audio.

### 2. Why was it created?
Files don’t belong in relational DBs as huge blobs for most apps.

### 3. What problem does it solve?
Durable, scalable binary storage with URLs and lifecycle policies.

### 4. How does it work internally?
Buckets/containers → objects keyed by path → IAM/signed URLs (temporary links that grant access without making the file public) → CDN optional.

### 5. Limitations
Not a filesystem; eventual listing semantics vary; you must design access control carefully.

### 6. When to use it?
RAG source files, user attachments, TTS audio, export dumps.

---

## 5. S3

### 1. What is it?
Amazon S3 — the dominant object store API many tools speak (even non-AWS via S3-compatible APIs).

### 2. Why was it created?
AWS needed infinitely scalable durable object storage as a building block.

### 3. What problem does it solve?
Cheap durable blobs with versioning, encryption, lifecycle, event notifications.

### 4. How does it work internally?
PUT/GET objects; events can trigger Lambda (e.g. new PDF → ingest RAG pipeline).

### 5. Limitations
Cost of LIST/GET patterns; public bucket misconfigs are classic breaches.

### 6. When to use it?
Default file layer on AWS; event-driven document ingestion for RAG.

---

## 6. Secrets Management

### 1. What is it?
Storing and rotating credentials (API keys, DB passwords) outside source code — AWS Secrets Manager, GCP Secret Manager, Vault, etc.

### 2. Why was it created?
Env vars in plain text and secrets in Git caused endless incidents.

### 3. What problem does it solve?
Centralized, audited, rotatable secrets with least-privilege access.

### 4. How does it work internally?
Secret stored encrypted → runtime IAM role fetches → injected to process; rotation policies optional.

### 5. Limitations
Still need tight IAM; apps can leak secrets via logs; local dev ergonomics.

### 6. When to use it?
All production LLM API keys and DB credentials — non-negotiable.

---

## 7. Docker Basics

### 1. What is it?
Packaging an app with its dependencies into a portable container image.

### 2. Why was it created?
“Works on my machine” failed across servers; VMs were heavy.

### 3. What problem does it solve?
Reproducible deploys for AI backends with Python/Node deps.

### 4. How does it work internally?
Dockerfile → image layers → run container with isolated FS/network; orchestrate with ECS/K8s/Cloud Run.

### 5. Limitations
Large images (ML deps); security scanning needed; not a substitute for good config management.

### 6. When to use it?
Almost every modern backend deploy path; local parity with prod.

---

## 8. CI/CD Basics

### 1. What is it?
Continuous Integration / Continuous Delivery: automatically test and deploy on every change.

### 2. Why was it created?
Manual releases were slow and error-prone.

### 3. What problem does it solve?
Catching regressions early; shipping safely and often.

### 4. How does it work internally?
Push → pipeline (lint/test/build image) → deploy staging → prod with approvals; run eval smoke tests for prompts if possible.

### 5. Limitations
Flaky tests; AI evals are nondeterministic and need special handling; secrets in CI must be locked down.

### 6. When to use it?
Any team shipping an AI API beyond a hackathon.

---

## 9. Infrastructure as Code (basic understanding)

### 1. What is it?
Defining cloud resources in code/config (Terraform, CloudFormation, Pulumi) instead of click-ops.

### 2. Why was it created?
Manual consoles drift and can’t be reviewed/reproduced.

### 3. What problem does it solve?
Repeatable environments and auditable infra changes.

### 4. How does it work internally?
Declare desired state → tool plans diff → applies API calls to cloud → state file tracks resources (a record of what infra already exists).

### 5. Limitations
Learning curve; state locking; dangerous applies; overkill for tiny prototypes.

### 6. When to use it?
When infra must be reviewed like code — VPCs, buckets, Lambdas, IAM for AI platforms.

---

## Check yourself

1. Why can Lambda timeouts break LLM streaming?
2. Where should OpenAI keys live in AWS?
3. How does S3 event → Lambda help a RAG ingest pipeline?

**Whiteboard:** Mobile → API Gateway/Cloud Run → LLM → S3 for docs → queue → embed workers → vector DB.
