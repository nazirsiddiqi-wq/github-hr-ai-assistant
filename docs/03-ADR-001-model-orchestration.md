# ADR-001: Centralized model orchestration service

## Status

Accepted

## Context

We need a way to:
- Route different tasks (summarization, question generation, feedback structuring) to tailored prompts.
- Swap or upgrade underlying models without changing clients.
- Log and audit requests centrally.
- Experiment with different LLM providers or model versions.

Without centralized orchestration, each client would need its own LLM integration, leading to:
- Duplicated prompts and logic.
- Inconsistent logging and audit trails.
- Difficulty experimenting with new models or prompt refinements.

## Decision

Introduce a **central Orchestration Service** that:
- Exposes a stable internal API (e.g., `/summarize`, `/generate-questions`, `/structure-feedback`).
- Encapsulates prompt templates and task routing.
- Manages interaction with one or more LLM providers.
- Logs all requests, responses, and outcomes for compliance and debugging.

## Consequences

**Pros:**
- Clear separation of concerns – clients don't know about LLM details.
- Easier experimentation with prompts and models.
- Centralized logging and observability.
- Consistent behavior across all clients.
- Simpler to add new tasks (just add a new prompt template).

**Cons:**
- Additional service to maintain and scale.
- Potential latency overhead if not optimized (mitigated by async queues and caching).
- Single point of failure if not designed for high availability.

## Implementation notes

- Use a simple prompt template registry (YAML or JSON).
- Include version control for prompts to track changes.
- Add metrics for model performance, latency, and cost.
- Implement circuit breakers to gracefully degrade on LLM provider outages.

## Alternatives considered

1. **Client-side orchestration:** Each client manages its own LLM calls.
   - ❌ Leads to duplication, inconsistency, and hard to audit.
   
2. **Rule-based templates only:** No LLM, just structured templates.
   - ❌ Not flexible enough for varied roles and profiles.
   
3. **Direct provider integration:** Clients call LLM providers directly.
   - ❌ Loses central control, auditing, and easy model swaps.
