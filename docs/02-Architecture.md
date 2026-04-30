# Architecture – GitHub HR AI Assistant

## 1. High-level overview

The system is a service that:
- Ingests candidate-related text (resumes, notes, emails, transcripts).
- Applies LLM-based processing and orchestration.
- Outputs structured summaries, questions, and views.

## 2. Components

- **API Gateway:** Receives requests from internal tools or UI.
- **Orchestration Service:** Routes tasks to appropriate LLM prompts/tools.
- **LLM Provider:** Underlying large language model(s).
- **Storage:** For logs, prompts, and structured outputs.
- **Auth & Audit:** Ensures access control and traceability.

## 3. Data flow

```
Client (UI / ATS / Tool)
    ↓
API Gateway (REST / GraphQL)
    ↓
Orchestration Service
    ├→ Task Router (Task type → Prompt template)
    ├→ Context Builder (Candidate data + role info)
    ├→ LLM Provider (e.g., Claude, GPT-4)
    ├→ Output Parser (Structured JSON response)
    └→ Audit Logger (Persistence & compliance)
    ↓
Response (JSON + metadata)
    ↓
Client (Render summary, questions, feedback)
```

## 4. Sequence diagram

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Orchestrator
    participant LLM
    participant Storage
    Client->>API: Submit candidate data + task (e.g., summarize)
    API->>Orchestrator: Normalized request
    Orchestrator->>LLM: Prompt with context
    LLM-->>Orchestrator: Structured response
    Orchestrator->>Storage: Persist summary + metadata
    Orchestrator-->>API: Response payload
    API-->>Client: Summary + structured fields
```

## 5. Key design decisions

- **Centralized orchestration** – All LLM interactions go through a single service for consistency, logging, and prompt management. See ADR-001.
- **Modular prompts** – Different tasks (summarization, question generation, feedback structuring) have tailored prompt templates.
- **Structured outputs** – LLM responses are validated and normalized to JSON schemas for downstream consumption.
- **Audit trail** – Every interaction is logged with input, output, model version, and user identity for compliance.

## 6. Scalability & reliability

- **Task queue** – Heavy LLM requests are enqueued and processed asynchronously.
- **Caching** – Repeated requests for the same candidate and task are cached.
- **Fallbacks** – If primary LLM provider is unavailable, degrade gracefully or use rule-based templates.
- **Monitoring** – Metrics on latency, error rates, and output quality.
