# Module 7: Mobile AI

**Why this module matters:** With an iOS background, expect questions on streaming chat UX, offline/on-device inference, and how mobile talks to AI backends.

---

## 1. Streaming UI

### 1. What is it?
Updating the chat interface token-by-token (or chunk-by-chunk) as the model generates.

### 2. Why was it created?
Waiting for full responses feels broken on mobile; streaming matches ChatGPT-class UX.

### 3. What problem does it solve?
Perceived latency and user anxiety during long generations.

### 4. How does it work internally?
Network stream → parse chunks on background queue → append to message model → main-thread UI update (SwiftUI/`UITableView`) with throttling.

### 5. Limitations
Jank if you re-render too aggressively; partial markdown/code hard to format live; cancellation complexity.

### 6. When to use it?
Any consumer chat experience on iOS/Android.

---

## 2. Server-Sent Events (SSE)

### 1. What is it?
A simple HTTP one-way stream where the server pushes `text/event-stream` events (the MIME type for SSE — Server-Sent Events) to the client.

### 2. Why was it created?
Needed lighter-than-WebSocket server→client push over plain HTTP for updates and tokens.

### 3. What problem does it solve?
Streaming tokens without a full duplex protocol (duplex = both sides can talk at once).

### 4. How does it work internally?
Client opens GET/POST; server writes `data: {...}\n\n` chunks; client event parser fires callbacks until `[DONE]`.

### 5. Limitations
Mostly unidirectional; some proxies buffer; mobile networking quirks; reconnection logic needed.

### 6. When to use it?
LLM token streaming from your backend to the app — common production choice. (Deep dive in Module 10.)

---

## 3. WebSockets

### 1. What is it?
Persistent bidirectional TCP-based channel between client and server after HTTP upgrade.

### 2. Why was it created?
Chat/games needed low-latency duplex messaging (two-way, continuous) beyond request/response.

### 3. What problem does it solve?
Client events (cancel, typing, tool confirmations) interleaved with server token streams.

### 4. How does it work internally?
Handshake → framed messages both ways → app-level protocol for chat events.

### 5. Limitations
Harder infra (sticky sessions — keep a user pinned to one server — and scaling); overkill if you only need server→client tokens.

### 6. When to use it?
Realtime collaboration, voice agents, or when client must push often during a session.

---

## 4. Optimistic UI

### 1. What is it?
Updating the UI as if an action succeeded before the server confirms (then reconcile).

### 2. Why was it created?
Mobile networks are slow; apps feel snappier if they don’t wait for round-trips.

### 3. What problem does it solve?
Laggy taps on send, reactions, title renames, etc.

### 4. How does it work internally?
Insert local user message immediately → fire network → on failure mark error/rollback; correlate with server IDs.

### 5. Limitations
Complex conflict resolution; double messages if retries aren’t idempotent (safe to retry: doing it twice has the same effect as once).

### 6. When to use it?
Sending chat messages, edits, and non-destructive toggles — carefully for payments/side effects.

---

## 5. Chat UI Architecture

### 1. What is it?
Client architecture for message lists: models, diffable data sources, pagination, streaming bubble, attachments, error states.

### 2. Why was it created?
Naive `reloadData()` chat apps collapse under streaming + history.

### 3. What problem does it solve?
Smooth scrolling, correct ordering, and maintainable state as messages mutate.

### 4. How does it work internally?
Single source of truth store (e.g. observable view model) → message cells by ID → paginate older messages upward → isolate streaming message updates.

### 5. Limitations
Markdown/code rendering is hard; accessibility and Dynamic Type matter; large histories need disk cache.

### 6. When to use it?
Any serious mobile AI chat product — treat chat as a first-class feature module.

---

## 6. Background Tasks

### 1. What is it?
iOS/Android mechanisms to continue limited work when the app isn’t foregrounded (uploads, sync, processing).

### 2. Why was it created?
Users leave apps; OS still allows controlled background execution.

### 3. What problem does it solve?
Finishing audio upload/transcription or syncing embeddings without staying on-screen.

### 4. How does it work internally?
Background URLSession, BGTaskScheduler, WorkManager — respect OS budgets; don’t expect unbounded LLM streams in background (OS may kill long work when the app isn’t open).

### 5. Limitations
OS kills aggressively; energy/privacy rules; not for infinite agent loops.

### 6. When to use it?
Upload-and-process pipelines, not primary token streaming UX (keep streaming foreground).

---

## 7. Core ML

### 1. What is it?
Apple’s on-device ML framework to run optimized models on Apple silicon (CPU/GPU/Neural Engine — Apple’s chip block specialized for ML math).

### 2. Why was it created?
Enable private, offline, low-latency inference on iPhones/Macs without round-tripping to servers.

### 3. What problem does it solve?
Cloud dependency for every inference; latency and privacy concerns.

### 4. How does it work internally?
Convert model to `.mlmodel` / `.mlpackage` → Xcode compiles → `NLModel`/`MLModel` prediction APIs → hardware acceleration.

### 5. Limitations
Model size limits; conversion friction; fewer frontier LLMs fully on-device; feature gaps vs cloud models.

### 6. When to use it?
Classification, NSFW filters, embeddings, small LLMs/summarizers offline, on-device personalization.

---

## 8. Model Quantization

### 1. What is it?
Reducing model weight precision (e.g. FP16, INT8, 4-bit) to shrink size and speed inference with some quality loss.

### 2. Why was it created?
Mobile storage/RAM can’t hold full-precision giant models.

### 3. What problem does it solve?
Fitting models on device and accelerating Neural Engine/GPU paths (hardware that runs ML faster and with less battery drain).

### 4. How does it work internally?
Post-training or quantization-aware training maps weights to fewer bits; runtime dequantizes or uses integer kernels.

### 5. Limitations
Accuracy drop; some ops unsupported; debugging harder.

### 6. When to use it?
Any on-device LLM/embeddings deployment strategy discussion.

---

## 9. On-device Inference

### 1. What is it?
Running models locally on the phone/laptop instead of calling a cloud LLM API.

### 2. Why was it created?
Privacy, offline mode, predictable marginal cost, lower latency for small models.

### 3. What problem does it solve?
No network / sensitive data that shouldn’t leave the device.

### 4. How does it work internally?
Ship quantized model → load into memory → infer → optional hybrid: on-device for easy cases, cloud for hard ones.

### 5. Limitations
Weaker models; battery/heat; update distribution; fragmented device capability.

### 6. When to use it?
Keyboard suggestions, on-device redact, offline notes summarization, privacy-first features.

---

## 10. ML Kit

### 1. What is it?
Google’s mobile SDK for common ML features (barcode, face, text recognition, translation) on Android/iOS.

### 2. Why was it created?
Developers wanted turnkey vision/NLP features without training models.

### 3. What problem does it solve?
Boilerplate computer vision tasks on mobile.

### 4. How does it work internally?
SDK bundles/ downloads models → camera/image in → structured results out; can be on-device or cloud depending on API.

### 5. Limitations
Not a frontier LLM; Google dependency; limited customability vs your own Core ML models.

### 6. When to use it?
Scanning, OCR pre-processing before sending text to an LLM, quick mobile CV features.

---

## Check yourself

1. SSE vs WebSocket for iOS chat streaming — which do you pick and why?
2. Why quantize for Core ML?
3. What should never ship inside the iOS binary?

**Whiteboard:** iOS chat: Optimistic user bubble → SSE stream → view model updates → cancel button closes task.
