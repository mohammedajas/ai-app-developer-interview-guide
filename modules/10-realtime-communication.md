# Module 10: Real-time Communication

**Why this module matters:** Streaming tokens is the UX signature of LLM apps. Know transport trade-offs and failure modes cold.

---

## 1. Polling

### 1. What is it?
Client repeatedly asks the server “any update?” on an interval.

### 2. Why was it created?
Simplest way to check for new data over plain HTTP without special protocols.

### 3. What problem does it solve?
Getting updates when you can’t maintain a push connection.

### 4. How does it work internally?
Timer → `GET /status` → if ready, fetch result; else wait and repeat.

### 5. Limitations
Latency equals interval; wastes requests; poor for token streaming.

### 6. When to use it?
Job completion checks (“embedding finished?”), not live token UI.

---

## 2. Long Polling

### 1. What is it?
Client requests; server holds the connection until an event exists or timeout, then client immediately reconnects.

### 2. Why was it created?
Reduce empty polling while staying on basic HTTP.

### 3. What problem does it solve?
Near-realtime updates without WebSockets.

### 4. How does it work internally?
`GET /events` blocks → event arrives → response → client opens next long poll.

### 5. Limitations
More complex than SSE; connection churn; still awkward for high-frequency token streams.

### 6. When to use it?
Legacy environments or constrained proxies; prefer SSE/WebSockets for new LLM UIs.

---

## 3. Server-Sent Events (SSE)

### 1. What is it?
Standardized HTTP streaming of discrete events from server to client (`text/event-stream` — the content type browsers expect for SSE).

### 2. Why was it created?
Official browser-friendly server push simpler than WebSockets for one-way streams.

### 3. What problem does it solve?
Efficient token/event delivery over HTTP.

### 4. How does it work internally?
Long-lived response; events separated by blank lines; auto-reconnect in browsers (`EventSource` — the built-in JS API for SSE); mobile uses URLSession streaming.

### 5. Limitations
Unidirectional; HTTP/1.1 connection limits; some CDNs buffer unless configured; binary awkward.

### 6. When to use it?
Default for LLM token streaming to web/mobile via your backend.

---

## 4. WebSockets

### 1. What is it?
Full-duplex persistent connection (both sides send anytime) for continuous bidirectional messages.

### 2. Why was it created?
Interactive apps needed low-overhead messaging both ways.

### 3. What problem does it solve?
Cancel, typing, presence, and tokens on one channel.

### 4. How does it work internally?
HTTP upgrade → framed messages → app protocol; heartbeats detect dead peers.

### 5. Limitations
Infra complexity; sticky LB (load balancer keeps you on one server); firewalls; reconnect state machines.

### 6. When to use it?
Collaborative editors, multiplayer, voice agent control channels, heavy duplex needs (lots of two-way traffic).

---

## 5. Streaming Tokens

### 1. What is it?
Forwarding model tokens to the client as they’re generated for progressive rendering.

### 2. Why was it created?
Full-buffer LLM responses feel slow even when total time is similar.

### 3. What problem does it solve?
Time-to-first-token UX.

### 4. How does it work internally?
Provider stream → your server remaps/filters → SSE/WS to client → UI append; support cancel → abort upstream.

### 5. Limitations
Partial tool-call JSON; mid-stream errors; reordering if multiple streams.

### 6. When to use it?
Consumer chat and copilots — expected by default now.

---

## 6. Backpressure

### 1. What is it?
Slowing producers when consumers can’t keep up (client/UI/network slower than token rate) — like telling a firehose to ease up so the bucket doesn’t overflow.

### 2. Why was it created?
Unbounded buffers blow memory and hide real throughput limits.

### 3. What problem does it solve?
Server OOM or huge queues when mobile UI stalls.

### 4. How does it work internally?
TCP windowing helps; app-level: bounded buffers, drop/coalesce UI updates, pause reading upstream when buffer full (apply backpressure so memory doesn’t explode).

### 5. Limitations
Hard across multiple hops; naive drop loses data; must define policy.

### 6. When to use it?
High-throughput streams, voice, or when clients are flaky — mention in senior realtime discussions.

---

## 7. Connection Lifecycle

### 1. What is it?
States of a realtime connection: connect, authenticate, active, idle timeout, reconnect, close/cancel.

### 2. Why was it created?
Mobile networks drop constantly; apps need resilient session semantics.

### 3. What problem does it solve?
Half-open connections (one side thinks it’s connected, the other doesn’t), duplicate streams, and orphaned LLM calls costing money.

### 4. How does it work internally?
On start: auth + run ID; on disconnect: cancel upstream generation; on reconnect: resume or show partial; heartbeats; explicit client cancel.

### 5. Limitations
Resume of token streams is nontrivial; exactly-once hard; must idempotently finalize messages in DB (safe if finalize runs twice — same end state).

### 6. When to use it?
Always design cancel-on-dismiss and finalize-on-complete for chat streams.

---

## Check yourself

1. Why is polling a bad fit for token streaming?
2. What LB setting breaks SSE?
3. What should happen to the OpenAI request when the user taps Stop?

**Whiteboard:** Sequence: Client SSE connect → API starts provider stream → user cancels → both connections abort → message saved as partial.
