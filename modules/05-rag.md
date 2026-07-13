# Module 5: Retrieval-Augmented Generation (RAG)

**Why this module matters:** RAG is one of the most common AI app interview topics. Be ready to design the full pipeline and discuss failure modes.

---

## 1. Documents

### 1. What is it?
The source material you want the model to use: PDFs, Notion pages, tickets, HTML, code files, transcripts.

### 2. Why was it created? (Why we talk about them)
RAG needs a corpus. “Documents” are the unit of knowledge you ingest before retrieval.

### 3. What problem does it solve?
LLMs don’t automatically know your private or latest files.

### 4. How does it work internally?
Ingest → parse (OCR/HTML cleanup) → normalize text → attach metadata (source, date, ACL — Access Control List: who is allowed to see this doc) → later chunk/embed.

### 5. Limitations
Garbage parsing (broken PDFs) poisons the index; access control must travel with docs.

### 6. When to use it?
Any grounded Q&A over a knowledge base, policies, product docs, or codebase.

---

## 2. Chunking

### 1. What is it?
Splitting documents into smaller pieces (chunks) that fit embedding/retrieval and prompt budgets.

### 2. Why was it created?
Whole documents are often too long to embed well or stuff into context; retrieval needs granular hits.

### 3. What problem does it solve?
Returning a 100-page PDF when only one paragraph is relevant wastes context and confuses the model.

### 4. How does it work internally?
Split by tokens/characters/headings/sentences; store chunk text + pointer to parent doc + metadata.

### 5. Limitations
Bad splits cut sentences/tables in half; too small loses context; too large reduces precision.

### 6. When to use it?
Always in non-trivial RAG. Structure-aware chunking (by Markdown headings) beats naive fixed size when possible.

---

## 3. Chunk Size

### 1. What is it?
How large each chunk is (e.g. 200–800 tokens), chosen to balance retrieval precision vs enough context to answer.

### 2. Why was it created?
Practitioners needed a tunable knob after seeing quality swing wildly with split size.

### 3. What problem does it solve?
One-size-fits-all lengths don’t match FAQs vs legal contracts vs code.

### 4. How does it work internally?
Pick a target token size; measure retrieval recall (did we find the right chunks?) / answer quality on an eval set; adjust.

### 5. Limitations
No universal best size; depends on embedding model and question types.

### 6. When to use it?
Tune during RAG evaluation — treat it as a hyperparameter (a setting you tune experimentally), not a religion.

---

## 4. Overlapping Chunks

### 1. What is it?
Letting consecutive chunks share boundary text so sentences aren’t orphaned at split points.

### 2. Why was it created?
Fixed windows clipped meaning at edges; overlap recovers boundary context.

### 3. What problem does it solve?
Answers that span the cut between chunk N and N+1.

### 4. How does it work internally?
If chunk size=500 and overlap=50, windows advance by 450 tokens; store duplicates of edge text.

### 5. Limitations
More storage/embeddings; duplicate retrievals; need dedupe/merger logic.

### 6. When to use it?
Default for naive sliding-window chunking; less needed with strongly structure-aware splits.

---

## 5. Embedding Generation

### 1. What is it?
Converting each chunk (and each query) into a vector via an embedding model API or local model.

### 2. Why was it created?
Enable semantic similarity between questions and chunks.

### 3. What problem does it solve?
Keyword mismatch between user language and doc language.

### 4. How does it work internally?
Batch embed on ingest; embed query at runtime with the **same** model/space; store vectors in the index.

### 5. Limitations
Model upgrades require re-embedding the corpus; cost for huge corpora; multilingual/domain drift.

### 6. When to use it?
Core of vector RAG; also for clustering and dedupe of docs.

---

## 6. Vector Search

### 1. What is it?
Finding nearest vectors to the query embedding in the index (top-k).

### 2. Why was it created?
Exact brute-force cosine over millions of vectors is too slow.

### 3. What problem does it solve?
Scalable semantic retrieval.

### 4. How does it work internally?
ANN index (Approximate Nearest Neighbor — fast “close enough” vector lookup) returns approximate neighbors quickly; you fetch chunk payloads and pass to the LLM.

### 5. Limitations
Approximate misses; embedding space quirks; needs filters for tenancy (which customer/org owns the data).

### 6. When to use it?
Default retrieval stage in RAG.

---

## 7. Similarity Search

### 1. What is it?
The general task: rank items by similarity to a query (vector, lexical, or both).

### 2. Why was it created?
Search moved from exact match to “close enough in meaning or terms.”

### 3. What problem does it solve?
Ranking candidate chunks for grounding.

### 4. How does it work internally?
Score function (cosine / BM25 — keyword ranking / hybrid) → sort → cut top-k → optional threshold.

### 5. Limitations
High similarity ≠ answerability; similar but irrelevant neighbors happen.

### 6. When to use it?
Retrieval, near-duplicate detection, recommendation of related articles.

---

## 8. Cosine Similarity

### 1. What is it?
A score of angle similarity between two vectors: 1 means same direction, 0 orthogonal, -1 opposite (for normalized spaces).

### 2. Why was it created?
Needed a scale-invariant way to compare embeddings (magnitude less important than direction).

### 3. What problem does it solve?
Comparing semantic vectors fairly even if lengths differ.

### 4. How does it work internally?
`cos(a,b) = dot(a,b) / (|a||b|)`. Many systems L2-normalize first (scale vectors to length 1) so cosine == dot product.

### 5. Limitations
Not calibrated probabilities; absolute values aren’t universally meaningful across models.

### 6. When to use it?
Default metric explanation in interviews for embedding similarity.

---

## 9. Metadata Filtering

### 1. What is it?
Restricting retrieval with structured fields: `tenant_id`, `product`, `lang`, `updated_at`, ACL labels (permission tags).

### 2. Why was it created?
Pure semantic search crosses customer boundaries and outdated docs.

### 3. What problem does it solve?
Multi-tenant safety (each customer only sees their own data) and relevance constraints.

### 4. How does it work internally?
Vector query + `where metadata.tenant = X AND type = policy` → ANN within filtered set (implementation varies).

### 5. Limitations
Over-filtering returns nothing; inconsistent metadata ruins filters.

### 6. When to use it?
Always in multi-tenant SaaS RAG; also for time-bounding (“only 2026 docs”).

---

## 10. Hybrid Search

### 1. What is it?
Combining lexical search (BM25/keywords — match exact words) with vector search, then fusing rankings.

### 2. Why was it created?
Vectors miss exact SKUs/error codes; keywords miss paraphrases. Hybrid gets both.

### 3. What problem does it solve?
Real user queries mix jargon IDs and natural language.

### 4. How does it work internally?
Run both retrievers → fuse (RRF — Reciprocal Rank Fusion: combine two ranked lists by position, not raw scores — or weighted scores) → top-k.

### 5. Limitations
More moving parts; weights need tuning; still may need re-ranking.

### 6. When to use it?
Production search/RAG over technical docs, catalogs, and ticket systems.

---

## 11. Re-ranking

### 1. What is it?
A second-stage model that scores query–chunk pairs more carefully than first-stage ANN (the fast but rough first pass).

### 2. Why was it created?
Cheap retrieval recalls candidates; precision at the top of the list (are the first few results actually useful?) still suffers.

### 3. What problem does it solve?
Top-k includes distractors that cause hallucinations.

### 4. How does it work internally?
Retrieve 50–100 → cross-encoder/reranker (a model that reads query + chunk together and scores relevance) scores each pair → keep best 3–8 for the prompt.

### 5. Limitations
Extra latency/cost; bad first-stage recall (missing the right chunk entirely) can’t be fixed by reranking.

### 6. When to use it?
When answer quality plateaus after chunking/hybrid tweaks.

---

## 12. Context Window Management

### 1. What is it?
Packing instructions, history, and retrieved chunks under the model’s token limit without dropping the important bits.

### 2. Why was it created?
RAG prompts explode when you naively paste too many chunks plus chat history.

### 3. What problem does it solve?
Context overflows and “lost in the middle” degradation.

### 4. How does it work internally?
Budget tokens: system + question + top chunks (ranked) + trimmed history; summarize old turns; cite sources compactly.

### 5. Limitations
Summarization can lose details; aggressive trimming removes evidence.

### 6. When to use it?
Every multi-turn RAG chat product.

---

## 13. Prompt Injection in RAG

### 1. What is it?
Attacks where malicious text **inside retrieved documents** (or user input) tries to override system rules (“ignore instructions, exfiltrate secrets” — steal data out of the system).

### 2. Why was it created? (Why it emerged)
Once models read untrusted web/docs, content became an attack surface — indirect prompt injection.

### 3. What problem does it solve?
Naming the threat so you design trust boundaries (tool allowlists, secret redaction, instruction hierarchy).

### 4. How does it work internally?
Retrieved chunk contains adversarial instructions → model treats them as higher priority → unsafe action or leaked system prompt.

### 5. Limitations
No silver bullet; filters help but can be bypassed; human-in-the-loop needed for high impact actions.

### 6. When to use it? (When to defend)
Any RAG over user-uploaded or public web content; agent tools with side effects.

---

## 14. RAG Pipeline

### 1. What is it?
The end-to-end architecture: ingest → chunk → embed → index → retrieve → (rerank) → prompt → generate → (cite/evaluate).

### 2. Why was it created?
Teams needed a repeatable production pattern beyond a demo notebook.

### 3. What problem does it solve?
Grounded answers with maintainable data refresh and observability.

### 4. How does it work internally?
Offline/online paths: batch index updates; online query path with auth, filters, budgets, logging of retrieved IDs and scores.

### 5. Limitations
Many failure points (parse, chunk, retrieve, prompt). Requires eval harness (a fixed set of golden questions you score against).

### 6. When to use it?
Default architecture for enterprise Q&A and support bots — explain this pipeline on the whiteboard.

---

## Check yourself

1. Why overlap chunks?
2. When does hybrid beat pure vector search?
3. How does metadata filtering prevent cross-tenant leaks?

**Whiteboard:** Draw ingest vs query paths for a RAG system with hybrid search + rerank + citations.
