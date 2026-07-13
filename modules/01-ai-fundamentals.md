# Module 1: AI Fundamentals

**Why this module matters:** Interviewers assume you can explain how LLM apps work end-to-end — tokens, context, prompts, RAG, embeddings — without confusing research ML with product engineering.

---

## 1. AI vs Machine Learning vs Deep Learning vs Generative AI

### 1. What is it?
**AI** is the broad goal of machines doing tasks that look intelligent. **Machine Learning (ML)** is AI that learns patterns from data instead of only hand-written rules. **Deep Learning (DL)** is ML using multi-layer neural networks. **Generative AI** is AI that creates new content (text, images, code, audio) rather than only classifying or predicting a label.

### 2. Why was it created?
Rule-based systems could not scale to messy real-world language and vision. ML automated pattern discovery; deep learning unlocked better performance on unstructured data; generative models made creation (not just classification) commercially useful.

### 3. What problem does it solve?
Hand-coding every rule fails for language, vision, and preference. These layers let systems generalize from examples and produce flexible outputs for products.

### 4. How does it work internally?
AI ⊃ ML ⊃ DL ⊃ (many) generative models. Classic ML fits a model to features. DL learns features via layers of weighted transforms trained with gradient descent. Generative models (e.g. LLMs, diffusion) learn a distribution and sample new outputs conditioned on input.

### 5. Limitations
Buzzwords get mixed in interviews. Generative AI can be wrong, biased, expensive, and hard to control. Deep learning needs data, compute, and careful evaluation.

### 6. When to use it?
Use the right level in conversation: say “we call an LLM API” (product), not “we invented a new deep learning architecture” (research), unless you did. Use generative AI for drafting, chat, summarization, coding help; use classical ML when you need calibrated scores or tabular prediction.

---

## 2. What is a Large Language Model (LLM)?

### 1. What is it?
An LLM is a neural network trained on huge text corpora to predict the next token — which makes it good at generating and transforming language.

### 2. Why was it created?
Earlier NLP systems needed separate models for each task (translate, classify, extract). Scaling transformer language models showed one model could handle many tasks via prompts.

### 3. What problem does it solve?
Building a custom NLP pipeline per feature is slow. LLMs give a general language engine you can steer with instructions and examples.

### 4. How does it work internally?
Text → tokenizer → token IDs → transformer layers (attention + feed-forward) → probability distribution over next token → sample/decode → repeat. Chat models are further aligned (instruction tuning / RLHF-style methods) to follow user intent.

### 5. Limitations
No guaranteed truth, limited knowledge cutoff (unless connected to tools/RAG), context length limits, cost/latency, and sensitivity to prompt wording.

### 6. When to use it?
Chatbots, copilots, summarization, extraction, rewriting, routing, code assistance — especially when requirements change faster than you can train custom models.

---

## 3. Tokens

### 1. What is it?
Tokens are the chunks of text (subwords, words, punctuation) the model actually reads and writes. Billing and context limits are measured in tokens, not characters.

### 2. Why was it created?
Fixed vocabularies of whole words break on rare words and languages. Subword tokenization balances vocabulary size with flexibility.

### 3. What problem does it solve?
Models need a finite vocabulary. Tokens let them represent almost any string as a sequence of known pieces.

### 4. How does it work internally?
A tokenizer (e.g. BPE) splits text into IDs. `"ChatGPT"` might be 1–3 tokens depending on the tokenizer. Output is also generated token-by-token.

### 5. Limitations
Token counts ≠ word counts. Code, non-English text, and weird Unicode can use more tokens. Different providers tokenize differently.

### 6. When to use it?
Estimate cost/latency, truncate prompts, set `max_tokens`, and design chunk sizes for RAG. Always measure with the provider’s tokenizer when precision matters.

---

## 4. Context Window

### 1. What is it?
The maximum number of tokens the model can consider at once (input + output combined, depending on API).

### 2. Why was it created?
Transformers attend over a sequence; hardware and architecture impose a length limit. Larger windows were built so apps can pass long docs and chat history.

### 3. What problem does it solve?
Without a window concept, you’d assume infinite memory. The window defines what the model can “see” in one call.

### 4. How does it work internally?
You send messages/docs as tokens. If you exceed the limit, the API errors or you must truncate/summarize/retrieve. Attention cost grows with sequence length (roughly), so long context is slower/costlier.

### 5. Limitations
Bigger window ≠ perfect recall of every detail. “Lost in the middle” effects, higher cost, and still no permanent memory across sessions unless you store it.

### 6. When to use it?
Short chat: small window is fine. Long PDFs or multi-hour threads: large-context models, or RAG + summarization of history.

---

## 5. Prompt Engineering

### 1. What is it?
Designing instructions, examples, and format constraints so the model reliably does what you want.

### 2. Why was it created?
Same model, wildly different quality depending on wording. Teams needed a craft for steering behavior without retraining.

### 3. What problem does it solve?
Vague prompts produce vague answers. Structured prompts improve accuracy, style, and parseability.

### 4. How does it work internally?
You shape the input distribution: role, task, constraints, few-shot examples, output schema. Techniques include chain-of-thought-style reasoning prompts, delimiters, and tool-use instructions.

### 5. Limitations
Brittle across model versions; long prompts cost money; “clever prompts” don’t replace retrieval, validation, or evals.

### 6. When to use it?
Always for production LLM features. Invest more when quality is inconsistent, outputs must be structured, or safety constraints matter.

---

## 6. System Prompt vs User Prompt vs Assistant Prompt

### 1. What is it?
**System:** developer/app instructions (persona, rules, tools). **User:** the human’s message. **Assistant:** the model’s prior replies (and sometimes scripted examples). Together they form the chat transcript.

### 2. Why was it created?
Chat APIs needed a way to separate durable app policy from turn-by-turn user content and model history.

### 3. What problem does it solve?
Without roles, it’s hard to keep “always answer as a support bot in JSON” separate from the user’s latest question.

### 4. How does it work internally?
The API concatenates role-tagged messages into one context. The model continues as `assistant`. Some providers weight system instructions specially; treat that as product-specific.

### 5. Limitations
Users can still try to override system rules (prompt injection). Very long histories dilute instructions. Not all models honor system prompts equally.

### 6. When to use it?
System for product rules and tool policy; user for the query; assistant for multi-turn continuity and few-shot dialogues.

---

## 7. Temperature, Top-p, Max Tokens

### 1. What is it?
Decoding controls: **Temperature** scales randomness; **Top-p (nucleus)** samples from the smallest set of tokens whose probabilities sum to *p*; **Max tokens** caps how long the reply can be.

### 2. Why was it created?
Greedy decoding is deterministic but dull/repetitive; unbounded generation can ramble and burn budget. Controllable sampling gives a creativity ↔ reliability dial.

### 3. What problem does it solve?
Need factual extraction sometimes, brainstorming other times, and always a cost/latency ceiling on output length.

### 4. How does it work internally?
Model outputs logits → softmax probabilities → sampling policy picks next token until stop or max tokens. Higher temperature flattens the distribution; top-p truncates the long tail.

### 5. Limitations
Temperature/top-p interact; high creativity increases hallucination risk. Max tokens can cut mid-sentence if you don’t plan structure.

### 6. When to use it?
Low temperature (or deterministic settings) for extraction/classification/JSON; moderate for chat; higher for ideation. Always set max tokens thoughtfully.

---

## 8. Hallucinations

### 1. What is it?
Confidently generated content that is false, unverifiable, or not grounded in provided sources.

### 2. Why was it created? (Why does it happen?)
Models optimize for plausible next tokens, not truth databases. Alignment makes them helpful/confident even when unsure.

### 3. What problem does it solve?
Naming the failure mode helps teams design mitigations (RAG, citations, validators) instead of blindly trusting fluent text.

### 4. How does it work internally?
If evidence isn’t in context (or tools), the model still fills gaps from training priors. Fluency ≠ factuality.

### 5. Limitations
You can’t fully eliminate hallucinations with prompting alone. Detection is hard; partial truths are sneakier than nonsense.

### 6. When to use it? (When to worry / mitigate)
High-stakes domains (medical, legal, finance, billing). Mitigate with RAG + citations, tool calls to systems of record, schema validation, and human review.

---

## 9. Fine-tuning vs RAG

### 1. What is it?
**Fine-tuning:** further train (or adapt) model weights on your examples. **RAG:** retrieve relevant docs at query time and put them in the prompt.

### 2. Why was it created?
Companies needed domain behavior and private knowledge. Fine-tuning teaches style/format/skills; RAG attaches up-to-date facts without retraining.

### 3. What problem does it solve?
Base models lack your docs and may not match your tone/workflow. These two patterns cover knowledge vs behavior gaps differently.

### 4. How does it work internally?
Fine-tune: dataset of input→output → update weights (full or parameter-efficient). RAG: index docs → embed/search → stuff chunks into context → generate grounded answer.

### 5. Limitations
Fine-tuning is slower, costlier, stale for fast-changing facts, and can overfit. RAG fails if retrieval misses; context limits apply; both need evals.

### 6. When to use it?
**RAG** for knowledge that changes or is private docs. **Fine-tune** for consistent style, tool formats, or domain dialect when prompting isn’t enough. Often combine: RAG for facts + light tuning/prompting for behavior.

---

## 10. Embeddings

### 1. What is it?
Numeric vectors that represent meaning of text (or images) so similar meanings land near each other in vector space.

### 2. Why was it created?
Keyword search misses synonyms and paraphrases. Dense vectors enable semantic similarity.

### 3. What problem does it solve?
“How do I reset my password?” should match “forgot login credentials” even with different words.

### 4. How does it work internally?
An embedding model maps text → fixed-size vector. Similarity is often cosine similarity or dot product. You store vectors in a vector DB for nearest-neighbor search.

### 5. Limitations
Not perfect understanding; domain jargon may need better models or hybrid search. Vectors aren’t explanations; bad chunking → bad embeddings.

### 6. When to use it?
Semantic search, RAG retrieval, clustering, deduplication, recommendation of similar tickets/docs.

---

## 11. Semantic Search

### 1. What is it?
Search by meaning using embeddings (and sometimes hybrid lexical signals), not only exact keywords.

### 2. Why was it created?
Users don’t type perfect keywords. Support and knowledge bases needed intent-aware retrieval.

### 3. What problem does it solve?
Keyword-only search returns irrelevant exact matches and misses paraphrases.

### 4. How does it work internally?
Query → embedding → nearest neighbors in the index → optional re-rank → return docs/chunks.

### 5. Limitations
Can retrieve “kind of related” noise; struggles with exact IDs, SKUs, error codes — hence hybrid search with BM25/keywords.

### 6. When to use it?
Help centers, internal wiki search, RAG corpora, similar-issue finding in customer support.

---

## 12. Vector Database

### 1. What is it?
A database optimized to store vectors and run fast similarity search (ANN — approximate nearest neighbor) at scale, often with metadata filters.

### 2. Why was it created?
Traditional SQL isn’t built for high-dimensional nearest-neighbor search over millions of embeddings.

### 3. What problem does it solve?
Need low-latency “find top-k similar chunks” for RAG and semantic search in production.

### 4. How does it work internally?
Index structures (HNSW, IVF, etc.) approximate nearest neighbors. You upsert `{id, vector, metadata}` and query by vector + filters.

### 5. Limitations
Extra infra/cost; approximate results; operational complexity; still need good chunking and embedding choice. Some teams use Postgres `pgvector` instead of a separate DB.

### 6. When to use it?
Production RAG, personalized retrieval, large document corpora. For tiny prototypes, in-memory arrays may suffice.

---

## 13. Retrieval-Augmented Generation (RAG)

### 1. What is it?
A pattern: retrieve relevant information, then generate an answer conditioned on that retrieved context (plus the user question).

### 2. Why was it created?
LLMs hallucinate and go stale. Teams needed grounded answers from private/current docs without constant fine-tuning.

### 3. What problem does it solve?
“Answer from *our* knowledge base” with citations and fresher facts than the model’s training cut-off.

### 4. How does it work internally?
Ingest → chunk → embed → index → (at query) embed query → retrieve top-k → build prompt with chunks → LLM answers → optionally cite sources. (Deep dive in Module 5.)

### 5. Limitations
Garbage retrieval → garbage answers. Chunking, ranking, and prompt design dominate quality. Adds latency and pipeline complexity.

### 6. When to use it?
Customer support bots over docs, internal Q&A, policy assistants, codebase question-answering — anywhere answers must track a document corpus.

---

## Check yourself

1. When would you choose RAG over fine-tuning?
2. Why can a 200k context window still fail on a long PDF Q&A task?
3. What do temperature and max tokens control in a chat product?
4. Why do tokens matter more than characters for cost?

**Whiteboard:** Draw a one-box RAG flow: User → Embed → Vector DB → Prompt + LLM → Answer.
