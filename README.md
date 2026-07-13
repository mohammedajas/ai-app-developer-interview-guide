# AI Application Developer Interview Guide

A dependency-based study curriculum for **AI Application Developer** interviews (building products with LLMs — not ML research).

Learn modules in order: each one builds on the previous.

## How to study each topic

Every topic uses this structure:

1. **What is it?** — Plain-English definition
2. **Why was it created?** — Historical context / motivation
3. **What problem does it solve?** — What was broken or missing before
4. **How does it work internally?** — Core mechanics simply
5. **Limitations** — Flaws, blind spots, trade-offs
6. **When to use it?** — Practical, real-world examples

Technical terms include short plain-English hints in parentheses (e.g. *idempotent — safe to retry*) so you can keep reading without a separate glossary.

## Roadmap

| Phase | Modules | Focus |
|-------|---------|--------|
| Foundation | [1](modules/01-ai-fundamentals.md) → [2](modules/02-llm-apis.md) | How LLMs and APIs work |
| Build | [3](modules/03-backend-development.md) → [4](modules/04-databases.md) → [5](modules/05-rag.md) | Backend, data, RAG |
| Advanced apps | [6](modules/06-ai-agents.md) → [7](modules/07-mobile-ai.md) → [10](modules/10-realtime-communication.md) | Agents, mobile AI, streaming |
| Ship & defend | [8](modules/08-cloud.md) → [9](modules/09-ai-system-design.md) → [11](modules/11-security.md) → [12](modules/12-production-engineering.md) | Cloud, design, security, production |

## Modules

1. [AI Fundamentals](modules/01-ai-fundamentals.md)
2. [LLM APIs](modules/02-llm-apis.md)
3. [Backend Development](modules/03-backend-development.md)
4. [Databases](modules/04-databases.md)
5. [Retrieval-Augmented Generation (RAG)](modules/05-rag.md)
6. [AI Agents](modules/06-ai-agents.md)
7. [Mobile AI](modules/07-mobile-ai.md)
8. [Cloud](modules/08-cloud.md)
9. [AI System Design](modules/09-ai-system-design.md)
10. [Real-time Communication](modules/10-realtime-communication.md)
11. [Security](modules/11-security.md)
12. [Production Engineering](modules/12-production-engineering.md)

## Interview catch phrases to master

- RAG vs fine-tuning
- Embeddings + vector search
- SSE vs WebSockets for streaming tokens
- Prompt injection defenses
- Cost / token / rate-limit controls
- Agent loops: plan → tool call → observe → repeat

## Suggested study order tip

Do Modules 1–5 thoroughly first. Most AI app interview questions land there. Then 6 and 9 for “design an agent / chat system.” Use 7 if the role is mobile-heavy; use 8, 11, 12 for senior / production rounds.
