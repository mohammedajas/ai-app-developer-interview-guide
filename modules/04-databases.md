# Module 4: Databases

**Why this module matters:** AI apps still need relational data (users, chats) plus vector storage for RAG. Interviewers probe both.

---

## 1. SQL Basics

### 1. What is it?
Structured Query Language for defining and querying relational tables with `SELECT`, `INSERT`, `UPDATE`, `DELETE`, joins, and constraints.

### 2. Why was it created?
Needed a declarative way to work with structured business data with strong consistency and relationships.

### 3. What problem does it solve?
Ad-hoc file storage doesn’t handle concurrency, integrity, or complex queries well.

### 4. How does it work internally?
You declare tables/relations; the engine plans queries (indexes, joins) and executes transactions with ACID properties (Atomic, Consistent, Isolated, Durable — either the whole change sticks or none of it does) in classic RDBMS (relational databases).

### 5. Limitations
Awkward for unstructured blobs and pure vector search (extensions help); schema migrations take discipline.

### 6. When to use it?
Users, subscriptions, chat threads, message metadata, permissions — the system of record.

---

## 2. PostgreSQL

### 1. What is it?
A powerful open-source relational database widely used in production, with rich SQL, JSON support, and extensions like `pgvector` (stores embedding vectors inside Postgres for similarity search).

### 2. Why was it created?
To be a reliable, standards-oriented RDBMS for serious applications.

### 3. What problem does it solve?
Need one battle-tested DB for transactional app data (and often vectors too).

### 4. How does it work internally?
Client connects → SQL → planner/executor → MVCC storage (Multi-Version Concurrency Control — readers don’t block writers by seeing a snapshot of rows). Extensions add types/indexes (vectors, full text).

### 5. Limitations
You operate it (or pay a host); very large pure-vector workloads may prefer specialized vector DBs; tuning matters at scale.

### 6. When to use it?
Default DB for AI app backends; great when you want SQL + `pgvector` in one system.

---

## 3. CRUD Operations

### 1. What is it?
Create, Read, Update, Delete — the four basic persistence operations for records.

### 2. Why was it created?
A simple mental model mapping to HTTP verbs and UI forms.

### 3. What problem does it solve?
Standardizes how apps manage entities like chats and documents.

### 4. How does it work internally?
`INSERT`/`SELECT`/`UPDATE`/`DELETE` with primary keys; validate ownership in the app layer.

### 5. Limitations
CRUD isn’t workflow; AI features often need append-only message logs, soft deletes, and audit trails.

### 6. When to use it?
Admin of users/docs; saving conversation state; managing API customer records.

---

## 4. Database Indexes

### 1. What is it?
Data structures (usually B-trees) that speed up lookups/filters/sorts at the cost of write overhead and storage.

### 2. Why was it created?
Full table scans don’t scale as data grows.

### 3. What problem does it solve?
Slow `WHERE user_id = ?` or `ORDER BY created_at` on large tables.

### 4. How does it work internally?
Index stores ordered keys → row pointers. Query planner may use index scans. Vector indexes (HNSW — a graph index for fast approximate nearest-neighbor search) are different structures for ANN (Approximate Nearest Neighbor).

### 5. Limitations
Too many indexes slow writes; wrong indexes don’t help; must match query patterns.

### 6. When to use it?
Foreign keys you filter on (`user_id`), chronology columns, unique constraints, and vector ANN indexes for embeddings.

---

## 5. Redis

### 1. What is it?
In-memory data store used as cache, rate-limit counter, session store, pub/sub, and lightweight queue.

### 2. Why was it created?
Disk-backed DBs are too slow for extremely hot, simple data access patterns.

### 3. What problem does it solve?
Millisecond reads for repeated data; coordination primitives for distributed apps.

### 4. How does it work internally?
Key-value structures (strings, hashes, lists, sorted sets) in memory; optional persistence/replication; TTL (Time To Live — auto-delete after N seconds) for expiry.

### 5. Limitations
Memory cost; data loss risk if used as sole source of truth without persistence strategy; not a replacement for Postgres.

### 6. When to use it?
Cache LLM responses, store rate-limit buckets, session data, job queues, ephemeral agent state.

---

## 6. Caching

### 1. What is it?
Storing expensive-to-compute results so repeat requests are cheap/fast.

### 2. Why was it created?
CPU, LLM, and DB work are costly; many requests repeat.

### 3. What problem does it solve?
Identical prompts hitting a paid LLM repeatedly; hot DB reads.

### 4. How does it work internally?
Key = hash(prompt, model, params) → lookup → on miss compute/store with TTL. Layers: client, CDN, Redis, HTTP cache headers.

### 5. Limitations
Stale data; cache stampedes (many requests miss at once and all recompute the same expensive thing); privacy (don’t cache personalized sensitive answers broadly); invalidation is hard.

### 6. When to use it?
FAQ-like prompts, embedding of unchanged docs, repeated tool results, config flags.

---

## 7. Vector Databases

### 1. What is it?
Specialized stores for embedding vectors + metadata with similarity search APIs.

### 2. Why was it created?
RAG and semantic search needed scalable ANN beyond naive cosine loops.

### 3. What problem does it solve?
“Top-k similar chunks” at low latency over millions of vectors.

### 4. How does it work internally?
Upsert vectors (insert or update) → build ANN index → query by vector + metadata filter → return IDs/scores/payloads (the stored chunk text/metadata).

### 5. Limitations
Ops overhead; approximate results; vendor differences; still need object storage/SQL for source docs.

### 6. When to use it?
Production RAG corpora larger than “fits in memory,” multi-tenant filtered retrieval.

---

## 8. Pinecone

### 1. What is it?
A managed vector database service popular in RAG prototypes and production.

### 2. Why was it created?
Teams wanted vector search without operating HNSW clusters themselves.

### 3. What problem does it solve?
Fast path to scalable similarity search with cloud APIs.

### 4. How does it work internally?
Create index → upsert vectors with metadata → query → manage namespaces for multi-tenancy patterns (keeping each customer’s data logically separated).

### 5. Limitations
Cost; less flexible than self-hosted for exotic needs; data residency considerations.

### 6. When to use it?
When you want managed vector infra quickly and are fine with a SaaS dependency.

---

## 9. Supabase Vector

### 1. What is it?
Vector search via Supabase/Postgres (`pgvector`) integrated with Supabase’s auth, storage, and APIs.

### 2. Why was it created?
Many apps already on Supabase wanted RAG without a second vendor.

### 3. What problem does it solve?
Unify relational data, auth, and embeddings in one Postgres-backed stack.

### 4. How does it work internally?
Store embeddings in a column → create vector index → similarity query in SQL / RPC; combine with Row Level Security (RLS — database rules that restrict which rows each user can see).

### 5. Limitations
At very large scale, dedicated vector DBs may outperform; you must understand Postgres tuning.

### 6. When to use it?
Startups already on Supabase; moderate-scale RAG with strong need for SQL joins + RLS.

---

## 10. Weaviate

### 1. What is it?
Open-source vector database with rich modeling, hybrid search, and optional modular vectorizers.

### 2. Why was it created?
To provide a flexible, developer-friendly vector search engine beyond a pure black-box SaaS.

### 3. What problem does it solve?
Need hybrid (BM25 — keyword relevance scoring — + vector) search and schema’d objects with vectors attached.

### 4. How does it work internally?
Objects/classes with properties → vector index → query GraphQL/REST with filters and hybrid fusion.

### 5. Limitations
Self-hosting ops or cloud cost; learning curve for schema/modules.

### 6. When to use it?
When hybrid search and open-source control matter; multi-modal or complex object graphs.

---

## Check yourself

1. What belongs in Postgres vs a vector DB?
2. Why index `user_id` on a messages table?
3. When is Redis the wrong source of truth?

**Whiteboard:** Users/Chats in Postgres; chunk embeddings in Pinecone/pgvector; Redis in front for rate limits + cache.
