# Module 6: AI Agents

**Why this module matters:** Agents are a hot interview area — tool use, loops, memory, and multi-agent designs.

---

## 1. AI Agents

### 1. What is it?
An LLM-powered system that can plan and take actions (usually via tools) toward a goal, not just answer one shot.

### 2. Why was it created?
Chatbots that only talk can’t complete workflows like “refund this order” or “debug this repo.”

### 3. What problem does it solve?
Bridging language understanding with real-world side effects and multi-step work.

### 4. How does it work internally?
Goal/prompt → model decides next step → maybe call tool → observe result → repeat until done or max steps.

### 5. Limitations
Unreliable long horizons; cost/latency; safety risks; hard to test; can loop forever without guards.

### 6. When to use it?
Workflows needing tools and branching decisions; avoid for simple single-prompt tasks.

---

## 2. Agent Architecture

### 1. What is it?
The structural design: LLM brain, tool layer, memory/state store, orchestrator loop (the controller that runs each step), policy/guardrails, and UI/API entrypoint.

### 2. Why was it created?
Ad-hoc scripts didn’t scale; teams needed separable components for reliability.

### 3. What problem does it solve?
Clear places to put auth, logging, retries, and human approvals.

### 4. How does it work internally?
Orchestrator manages turns; LLM proposes actions; executor runs tools in sandbox (a restricted environment so tools can’t freely damage the system); state persists; policies block dangerous calls.

### 5. Limitations
Over-architecting early; frameworks can hide failure modes.

### 6. When to use it?
Describe this in system design interviews for “build an AI agent product.”

---

## 3. Tool Calling

### 1. What is it?
Giving the agent access to external capabilities: HTTP APIs, DB queries, browsers, code runners, retrievers.

### 2. Why was it created?
Pure text generation can’t fetch live data or mutate systems safely/reliably.

### 3. What problem does it solve?
Grounding and actionability beyond the model’s weights.

### 4. How does it work internally?
Tools registered with schemas/descriptions → model selects → args validated → executed → result returned as observation.

### 5. Limitations
Too many tools confuse the model; vague descriptions cause misuse.

### 6. When to use it?
Any agent that must read/write real systems or search.

---

## 4. Function Calling

### 1. What is it?
The API-level mechanism (structured tool calls) that implements tool use reliably — see Module 2; in agents it’s the control surface.

### 2. Why was it created?
Parsing free-text “API calls” from models was brittle.

### 3. What problem does it solve?
Machine-readable actions with typed arguments.

### 4. How does it work internally?
Same as Module 2 function calling, nested inside an agent loop across multiple turns.

### 5. Limitations
Still needs server-side authz (authorization — “can this user refund?”), not only schema validity.

### 6. When to use it?
Prefer provider function/tool calling over regex parsing in production agents.

---

## 5. Multi-step Reasoning

### 1. What is it?
Breaking a goal into intermediate thoughts/steps before or while acting.

### 2. Why was it created?
Single-shot answers fail on composite tasks (“compare vendors, then draft email”).

### 3. What problem does it solve?
Complex tasks needing decomposition.

### 4. How does it work internally?
Model produces a plan or chain of intermediate results; each step may call tools; final synthesis at the end.

### 5. Limitations
Verbose reasoning leaks; can invent fake steps; longer = costlier; not true guarantees of logic.

### 6. When to use it?
Research assistants, coding agents, troubleshooting flows.

---

## 6. Planning

### 1. What is it?
Explicitly deciding a sequence of steps (or a strategy) before heavy execution.

### 2. Why was it created?
Reactive tool spam is inefficient; planning improves coherence on long tasks.

### 3. What problem does it solve?
Aimless tool calls and missed dependencies between steps.

### 4. How does it work internally?
Planner prompt/agent outputs a plan → executor follows/adapts → replans on failure.

### 5. Limitations
Plans go stale; over-planning wastes tokens; brittle plans vs flexible react loops.

### 6. When to use it?
Long workflows with known structure (onboarding checklists, migration scripts).

---

## 7. Reflection

### 1. What is it?
A critique step where the agent reviews its own output/actions and improves or retries.

### 2. Why was it created?
First drafts and first tool attempts are often wrong; self-check improves quality.

### 3. What problem does it solve?
Silent errors propagating to the user.

### 4. How does it work internally?
Generate → critique (same or second model) → revise; or verify against tests/tools (run unit tests).

### 5. Limitations
Reflection can hallucinate confidence; doubles cost; infinite revise loops without caps.

### 6. When to use it?
Code generation with tests; writing with style guides; high-stakes summaries.

---

## 8. Memory

### 1. What is it?
Stored information across turns/sessions: short-term (context), long-term (vector/SQL profiles), and working scratchpads.

### 2. Why was it created?
Context windows are finite; users expect continuity (“remember my stack”).

### 3. What problem does it solve?
Stateless chat APIs forget everything not resent.

### 4. How does it work internally?
Write summaries/facts to DB; retrieve relevant memories into the prompt; respect user deletion/privacy.

### 5. Limitations
Wrong memories poison future answers; PII retention risk; retrieval noise.

### 6. When to use it?
Personal assistants, multi-session support agents, preference learning (with consent).

---

## 9. State Management

### 1. What is it?
Tracking where the agent is in a workflow: current plan step, tool results, locks, approvals pending.

### 2. Why was it created?
Multi-step agents crash mid-flight; you must resume safely.

### 3. What problem does it solve?
Lost progress and duplicate side effects (double charges).

### 4. How does it work internally?
Persist state machine / event log; idempotent tool execution keys (safe to retry: doing the same action twice has the same effect as once — e.g. don’t charge twice); explicit statuses (`planning`, `awaiting_user`, `done`).

### 5. Limitations
Complex; easy to desync UI and backend state.

### 6. When to use it?
Any agent with side effects or human approval gates.

---

## 10. Agent Loops

### 1. What is it?
The core cycle: think/act/observe until termination conditions.

### 2. Why was it created?
One model call isn’t enough for tool-using workflows.

### 3. What problem does it solve?
Automating iterative problem solving.

### 4. How does it work internally?
`while steps < max: decision = llm(state); if tool: state += exec(tool); elif finish: break`.

### 5. Limitations
Runaway loops; cost explosions; need hard caps, timeouts, and kill switches.

### 6. When to use it?
Implement this explicitly — interviewers love hearing about max-iterations and stop criteria.

---

## 11. Multi-Agent Systems

### 1. What is it?
Multiple specialized agents collaborating (researcher, coder, reviewer) via messages or a supervisor.

### 2. Why was it created?
One prompt/persona struggles at everything; specialization can improve quality.

### 3. What problem does it solve?
Separation of concerns for complex projects.

### 4. How does it work internally?
Orchestrator routes tasks; agents share a blackboard/message bus (a shared place where agents post and read updates); merge results; resolve conflicts.

### 5. Limitations
Coordination overhead, higher cost, harder debugging, emergent failure modes.

### 6. When to use it?
Large tasks with clear roles; avoid for simple Q&A — multi-agent is not a default flex.

---

## Check yourself

1. What stops an agent loop from running forever?
2. Why isn’t valid JSON tool args enough for safety?
3. When is a single chat completion better than an agent?

**Whiteboard:** Agent loop with tools, memory DB, max-steps, and human approval for `refund`.
