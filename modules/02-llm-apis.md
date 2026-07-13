# Module 2: LLM APIs

**Why this module matters:** AI app roles expect you to call provider APIs safely: chat, streaming, tools, structured outputs, multimodal, and cost/error controls.

---

## 1. OpenAI API

### 1. What is it?
HTTP APIs (and SDKs) to call OpenAI models for chat, embeddings, images, audio, etc., authenticated with an API key.

### 2. Why was it created?
To productize GPT models so developers could build apps without hosting GPUs or training models.

### 3. What problem does it solve?
Running foundation models yourself is expensive and operationally hard. The API is a managed inference service (you send input; they run the model and return output).

### 4. How does it work internally?
Your backend sends JSON (model, messages, params) over HTTPS → OpenAI runs inference → returns completion (or a stream of events). Usage is metered by tokens/images/minutes.

### 5. Limitations
Vendor lock-in risk, rate limits, data residency/policy constraints, model behavior changes over time, cost at scale.

### 6. When to use it?
Default choice for many chat/RAG/agent prototypes and production apps when OpenAI quality/ecosystem fits.

---

## 2. Anthropic Claude API

### 1. What is it?
Anthropic’s API for Claude models — strong at long context, careful instruction following, and tool use — via Messages API style requests.

### 2. Why was it created?
To offer frontier models with a safety-oriented training philosophy and a clean developer API for assistants/agents.

### 3. What problem does it solve?
Teams want alternative providers for quality, pricing, reliability, or policy reasons — multi-vendor strategy.

### 4. How does it work internally?
Similar pattern: messages + system prompt + tools → HTTPS → streamed or full response. Features include large context windows and structured tool calling.

### 5. Limitations
Different APIs/params than OpenAI; ecosystem tooling may lag; still subject to hallucinations and rate limits.

### 6. When to use it?
Long-document analysis, coding agents, apps that prefer Claude’s style/safety profile, or failover (automatically switch to another provider when one fails) from another vendor.

---

## 3. Google Gemini API

### 1. What is it?
Google’s generative API for Gemini models, often strong multimodal (text + image + video + audio) and Google Cloud integration.

### 2. Why was it created?
Google productized Gemini for developers across Google AI Studio / Vertex AI for apps and enterprise.

### 3. What problem does it solve?
Need multimodal generation/understanding and/or GCP-native deployment, IAM (Identity and Access Management — who can access which cloud resources), and data controls.

### 4. How does it work internally?
Send contents (parts: text/file/inline data) to generateContent (or stream). Vertex adds enterprise networking, keys, and monitoring.

### 5. Limitations
API surface differs (AI Studio vs Vertex); regional availability; multimodal payloads (the data you send in the request body) can be large/expensive.

### 6. When to use it?
Apps already on GCP, multimodal pipelines, or competitive bake-offs against OpenAI/Anthropic.

---

## 4. Chat Completion API

### 1. What is it?
The standard “messages in, assistant message out” endpoint pattern used by most LLM chat products.

### 2. Why was it created?
Completion-of-a-prompt was awkward for multi-turn chat. Role-based messages matched product UIs.

### 3. What problem does it solve?
Managing conversation state as structured turns instead of one giant raw string you manually format.

### 4. How does it work internally?
Client sends `messages: [{role, content}, ...]` plus model/params → model continues as assistant → returns message (and optionally tool calls).

### 5. Limitations
You must manage history growth (truncate/summarize). Stateless APIs (each call stands alone — no built-in memory of past calls) don’t remember past calls unless you resend history.

### 6. When to use it?
Almost every chatbot, copilot, and agent turn.

---

## 5. Streaming Responses

### 1. What is it?
Receiving the model output incrementally (token/event chunks) instead of waiting for the full completion.

### 2. Why was it created?
Full responses feel slow. Streaming improves perceived latency in chat UIs.

### 3. What problem does it solve?
Users staring at a spinner for 10–30 seconds abandon the product.

### 4. How does it work internally?
Server sends chunked HTTP / SSE events (Server-Sent Events — a one-way stream of updates from server to client) as tokens are generated; client appends to the UI. Connection stays open until done or cancelled.

### 5. Limitations
Harder error handling mid-stream; clients must assemble partial JSON for tool calls; proxies can buffer and kill the UX.

### 6. When to use it?
Consumer chat, coding copilots, any UX where time-to-first-token matters. (See Modules 7 and 10.)

---

## 6. Function Calling

### 1. What is it?
A way for the model to return a structured request to run a function/tool (name + arguments) instead of only natural language.

### 2. Why was it created?
LLMs needed a reliable bridge to calendars, DBs, CRMs, and calculators without brittle regex parsing of free text.

### 3. What problem does it solve?
“Book a flight” requires real APIs. Function calling makes tool use machine-readable.

### 4. How does it work internally?
You declare tool schemas (a description of allowed names and argument shapes) → model may respond with `tool_call` → your backend executes → you send tool results back as messages → model continues.

### 5. Limitations
Models can call wrong tools or invent args; you must validate schemas and authorize actions; extra round-trips add latency.

### 6. When to use it?
Agents, assistants that read/write business systems, retrieval tools, calculators, browser tools.

---

## 7. Structured Outputs (JSON Mode)

### 1. What is it?
API features that constrain the model to produce valid JSON (sometimes matching a strict schema).

### 2. Why was it created?
Apps need deterministic parsing. Free-form prose breaks downstream code.

### 3. What problem does it solve?
Fragile “please return JSON” prompting that still wraps markdown fences or drops commas.

### 4. How does it work internally?
Provider constrains decoding to a grammar/schema (rules for what characters/fields are allowed), or strongly biases toward JSON object output. Your app `JSON.parse`s safely.

### 5. Limitations
Schemas can be limited; overly complex schemas fail; still verify business rules (JSON valid ≠ correct).

### 6. When to use it?
Extraction, routing, form-filling, evaluators, any pipeline step that feeds typed code.

---

## 8. Vision API

### 1. What is it?
Multimodal chat where you send images (URLs or base64) plus text; the model describes, extracts, or reasons about visuals.

### 2. Why was it created?
Many tasks are visual: receipts, UI screenshots, diagrams, ID documents (with care).

### 3. What problem does it solve?
Separate OCR (Optical Character Recognition — reading text from images) + rules pipelines are brittle. Vision LLMs handle varied layouts with language instructions.

### 4. How does it work internally?
Image is encoded/processed into the model’s multimodal context with your prompt; answer is text (or tool calls).

### 5. Limitations
Cost/latency higher; privacy risks; can misread small text; not a certified medical/legal vision system.

### 6. When to use it?
Expense apps reading receipts, bug reports from screenshots, accessibility descriptions, warehouse label reading (with validation).

---

## 9. Image Generation API

### 1. What is it?
APIs that create or edit images from text prompts (and sometimes reference images).

### 2. Why was it created?
Demand for on-demand creative assets without designers for every variant.

### 3. What problem does it solve?
Stock photos and manual design don’t scale for personalized/marketing variants.

### 4. How does it work internally?
Diffusion/transformer image models sample pixels guided by a text embedding of the prompt (diffusion = start from noise and gradually turn it into an image); API returns image bytes/URLs.

### 5. Limitations
Brand inconsistency, policy blocks, copyright concerns, unpredictable layouts/text rendering.

### 6. When to use it?
Marketing mockups, avatar generation, product concepting — with human review for brand-critical assets.

---

## 10. Audio APIs (Speech-to-Text, Text-to-Speech)

### 1. What is it?
**STT:** audio → text. **TTS:** text → spoken audio. Sometimes realtime voice APIs combine both with an LLM.

### 2. Why was it created?
Voice is a natural interface for mobile and accessibility; typing isn’t always possible.

### 3. What problem does it solve?
Manual transcription doesn’t scale; robotic legacy TTS sounded bad for consumer products.

### 4. How does it work internally?
STT models map waveforms to tokens/text; TTS maps text to audio waveforms/vocoders. You upload/stream audio or receive audio bytes.

### 5. Limitations
Accents/noise errors; PII (Personally Identifiable Information — data that can identify a person) in recordings; latency for realtime voice; storage/compliance costs.

### 6. When to use it?
Voice notes → tasks, call center assist, read-aloud accessibility, hands-free mobile assistants.

---

## 11. Token Counting

### 1. What is it?
Measuring how many tokens your prompt and completion use — for limits, billing, and truncation logic.

### 2. Why was it created?
Providers bill and enforce limits in tokens. Developers needed local or API-side estimates before sending.

### 3. What problem does it solve?
Surprise bills and hard context overflows.

### 4. How does it work internally?
Use the model family’s tokenizer (library or API). Count prompt tokens + max completion budget ≤ context window.

### 5. Limitations
Estimates can drift across model versions; images/audio have different costing units.

### 6. When to use it?
Pre-flight checks, RAG packing, history summarization triggers, cost dashboards.

---

## 12. Rate Limiting

### 1. What is it?
Provider (and your own) caps on requests per minute (RPM), tokens per minute (TPM — how many tokens you may send/receive per minute), etc.

### 2. Why was it created?
Protect shared inference capacity and prevent runaway spend/abuse.

### 3. What problem does it solve?
One noisy client shouldn’t take down the service for everyone.

### 4. How does it work internally?
API returns 429 with retry hints; you backoff (wait longer between retries), queue, or shed load (reject some traffic on purpose). You should also rate-limit per user in your app.

### 5. Limitations
Bursty traffic still fails; quotas vary by tier; naive retries amplify outages (retry storms — everyone retries at once and makes the outage worse).

### 6. When to use it?
Always design for it in production: queues, caching, exponential backoff (wait 1s, then 2s, then 4s…), user-level budgets.

---

## 13. Error Handling

### 1. What is it?
Detecting, classifying, and recovering from API failures: 401, 429, 5xx, timeouts, content filters, malformed tool args.

### 2. Why was it created?
Distributed LLM calls fail in more ways than a local function call — networks, safety filters, overload.

### 3. What problem does it solve?
Silent failures and cryptic UI errors destroy trust in AI features.

### 4. How does it work internally?
Map status codes → retryable vs not; log request IDs; fall back to another model/provider; show user-safe messages; never leak stack traces/keys.

### 5. Limitations
Not all errors are retryable (bad request, auth). Content policy blocks need product policy, not blind retries.

### 6. When to use it?
Every production integration — treat the LLM like an unreliable microservice.

---

## 14. Cost Optimization

### 1. What is it?
Engineering practices to reduce $ per successful user outcome: smaller models, shorter prompts, caching, routing, batching.

### 2. Why was it created?
LLM features can be 10–100× more expensive than classic API calls if unconstrained.

### 3. What problem does it solve?
Margins die when every keystroke hits a frontier model with a huge system prompt.

### 4. How does it work internally?
Tactics: prompt compression, RAG instead of stuffing entire corpora, cache identical requests, cascade (try a cheap model first, escalate to an expensive one only if needed), lower max tokens, reuse embeddings.

### 5. Limitations
Over-optimizing hurts quality; caching stale answers; cascades add complexity.

### 6. When to use it?
From the first production spike onward — especially high-traffic chat and embedding-heavy RAG.

---

## Check yourself

1. Why stream from your backend to mobile instead of calling the LLM directly from the client?
2. What’s the difference between JSON mode and “ask for JSON in the prompt”?
3. Name three cost levers besides “use a cheaper model.”

**Whiteboard:** Sequence diagram of function calling: User → LLM → tool_call → Your API → tool result → LLM → final answer.
